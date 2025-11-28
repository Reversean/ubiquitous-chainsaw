# Data Model: LLM Platform Database Schemas

**Date**: 2025-11-28
**Feature**: 001-llm-benchmark-platform
**Purpose**: Define database schemas for PostgreSQL and Qdrant vector store

## Overview

Система использует две базы данных:

- **PostgreSQL**: Основное хранилище для документов, сессий, workflows, batch jobs
- **Qdrant**: Векторное хранилище для embeddings фрагментов документов

## 1. PostgreSQL Schema

### 1.1 Documents Table

Хранит загруженные пользователем документы и их метаданные.

```sql
CREATE TABLE documents
(
    id              UUID PRIMARY KEY      DEFAULT gen_random_uuid(),
    user_id         VARCHAR(255) NOT NULL,
    title           VARCHAR(500) NOT NULL,
    content         TEXT         NOT NULL,
    file_name       VARCHAR(255),
    file_size_bytes BIGINT,
    mime_type       VARCHAR(100),
    uploaded_at     TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    deleted_at      TIMESTAMPTZ,                             -- Soft delete
    metadata        JSONB                 DEFAULT '{}'::jsonb,

    -- Indexing status
    indexing_status VARCHAR(50)           DEFAULT 'pending', -- pending, in_progress, completed, failed
    indexing_error  TEXT,
    indexed_at      TIMESTAMPTZ,

    -- Constraints
    CONSTRAINT chk_file_size CHECK (file_size_bytes IS NULL OR file_size_bytes > 0),
    CONSTRAINT chk_indexing_status CHECK (indexing_status IN ('pending', 'in_progress', 'completed', 'failed'))
);

-- Indexes
CREATE INDEX idx_documents_user_id ON documents (user_id) WHERE deleted_at IS NULL;
CREATE INDEX idx_documents_indexing_status ON documents (indexing_status) WHERE deleted_at IS NULL;
CREATE INDEX idx_documents_uploaded_at ON documents (uploaded_at DESC);
CREATE INDEX idx_documents_metadata ON documents USING GIN (metadata);
```

**Validation Rules** (mapping to FR-039):

- `file_size_bytes <= 10MB` (10485760 bytes) - enforced by application (FR-030)
- `mime_type` supported: `text/plain`, `text/markdown`, `application/pdf` - enforced by application
- Soft delete через `deleted_at` для соблюдения периода хранения (FR-045)

---

### 1.2 Document Chunks Table

Хранит метаданные о фрагментах документов (сами embeddings в Qdrant).

```sql
CREATE TABLE document_chunks
(
    id                UUID PRIMARY KEY     DEFAULT gen_random_uuid(),
    document_id       UUID        NOT NULL REFERENCES documents (id) ON DELETE CASCADE,
    chunk_index       INTEGER     NOT NULL, -- Position in document
    chunk_text        TEXT        NOT NULL,
    token_count       INTEGER     NOT NULL,

    -- Position in original document
    start_char_offset INTEGER,
    end_char_offset   INTEGER,

    created_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    -- Qdrant sync
    qdrant_point_id   UUID,                 -- Reference to Qdrant point
    qdrant_synced_at  TIMESTAMPTZ,

    -- Constraints
    CONSTRAINT chk_chunk_index CHECK (chunk_index >= 0),
    CONSTRAINT chk_token_count CHECK (token_count > 0),
    CONSTRAINT chk_char_offsets CHECK (
        (start_char_offset IS NULL AND end_char_offset IS NULL) OR
        (start_char_offset IS NOT NULL AND end_char_offset IS NOT NULL AND end_char_offset > start_char_offset)
        ),
    CONSTRAINT uq_document_chunk_index UNIQUE (document_id, chunk_index)
);

-- Indexes
CREATE INDEX idx_document_chunks_document_id ON document_chunks (document_id);
CREATE INDEX idx_document_chunks_qdrant_point_id ON document_chunks (qdrant_point_id) WHERE qdrant_point_id IS NOT NULL;
```

**Validation Rules** (mapping to FR-007, FR-008):

- `chunk_text` разбит по семантическим границам (enforced by prose v3 in application)
- `token_count` не должен превышать max chunk size (configurable, typically 512 tokens)

---

### 1.3 Sessions Table

Хранит контексты взаимодействия пользователей с системой.

```sql
CREATE TABLE sessions
(
    id                  UUID PRIMARY KEY      DEFAULT gen_random_uuid(),
    user_id             VARCHAR(255) NOT NULL,
    created_at          TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    updated_at          TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    expires_at          TIMESTAMPTZ, -- Optional session expiration

    -- Active documents для этой сессии
    active_document_ids UUID[] DEFAULT ARRAY[]::UUID[],

    -- Session metadata
    metadata            JSONB                 DEFAULT '{}'::jsonb,

    -- Constraints
    CONSTRAINT chk_expires_at CHECK (expires_at IS NULL OR expires_at > created_at)
);

-- Indexes
CREATE INDEX idx_sessions_user_id ON sessions (user_id);
CREATE INDEX idx_sessions_updated_at ON sessions (updated_at DESC);
CREATE INDEX idx_sessions_expires_at ON sessions (expires_at) WHERE expires_at IS NOT NULL;
```

**Validation Rules** (mapping to FR-005, FR-028):

- История сессий старше 90 дней может быть удалена (FR-045)

---

### 1.4 Session History Table

Хранит историю запросов и ответов в рамках сессий.

```sql
CREATE TABLE session_history
(
    id                  UUID PRIMARY KEY     DEFAULT gen_random_uuid(),
    session_id          UUID        NOT NULL REFERENCES sessions (id) ON DELETE CASCADE,
    correlation_id      UUID        NOT NULL UNIQUE,            -- End-to-end tracing

    -- Request
    request_text        TEXT        NOT NULL,
    request_timestamp   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    request_metadata    JSONB                DEFAULT '{}'::jsonb,

    -- Response
    response_text       TEXT,
    response_timestamp  TIMESTAMPTZ,
    response_status     VARCHAR(50)          DEFAULT 'pending', -- pending, completed, failed, timeout
    response_metadata   JSONB                DEFAULT '{}'::jsonb,

    -- Source documents для RAG (если использовались)
    source_document_ids UUID[],
    source_chunk_ids    UUID[],

    -- Constraints
    CONSTRAINT chk_response_status CHECK (response_status IN ('pending', 'completed', 'failed', 'timeout')),
    CONSTRAINT chk_response_timestamp CHECK (
        response_timestamp IS NULL OR response_timestamp >= request_timestamp
        )
);

-- Indexes
CREATE INDEX idx_session_history_session_id ON session_history (session_id);
CREATE INDEX idx_session_history_correlation_id ON session_history (correlation_id);
CREATE INDEX idx_session_history_request_timestamp ON session_history (request_timestamp DESC);
CREATE INDEX idx_session_history_response_status ON session_history (response_status);
CREATE INDEX idx_session_history_source_document_ids ON session_history USING GIN (source_document_ids);
```

**Validation Rules** (mapping to FR-036, FR-041):

- `correlation_id` уникален для end-to-end трассировки (FR-036)
- История старше 90 дней удаляется (FR-045)

---

### 1.5 Workflows Table

Хранит определения многошаговых workflow в виде графов состояний.

```sql
CREATE TABLE workflows
(
    id               UUID PRIMARY KEY      DEFAULT gen_random_uuid(),
    name             VARCHAR(255) NOT NULL,
    description      TEXT,
    created_at       TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    updated_at       TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    created_by       VARCHAR(255),

    -- Workflow definition (graph)
    initial_state_id UUID         NOT NULL,

    -- Workflow configuration
    max_transitions  INTEGER               DEFAULT 100, -- Prevent infinite loops
    timeout_seconds  INTEGER               DEFAULT 300, -- 5 minutes default

    -- Status
    is_active        BOOLEAN               DEFAULT TRUE,

    metadata         JSONB                 DEFAULT '{}'::jsonb,

    -- Constraints
    CONSTRAINT chk_max_transitions CHECK (max_transitions > 0 AND max_transitions <= 1000),
    CONSTRAINT chk_timeout_seconds CHECK (timeout_seconds > 0)
);

-- Indexes
CREATE INDEX idx_workflows_name ON workflows (name);
CREATE INDEX idx_workflows_is_active ON workflows (is_active) WHERE is_active = TRUE;
CREATE INDEX idx_workflows_created_at ON workflows (created_at DESC);
```

**Validation Rules** (mapping to FR-016, FR-021, FR-022, FR-042):

- `max_transitions` ограничивает количество переходов для предотвращения циклов (FR-022)
- `initial_state_id` должен ссылаться на существующее состояние (enforced by application)

---

### 1.6 Workflow States Table

Хранит узлы графа workflow.

```sql
CREATE TABLE workflow_states
(
    id            UUID PRIMARY KEY      DEFAULT gen_random_uuid(),
    workflow_id   UUID         NOT NULL REFERENCES workflows (id) ON DELETE CASCADE,

    name          VARCHAR(255) NOT NULL,
    state_type    VARCHAR(50)  NOT NULL, -- llm_query, document_retrieval, external_api, conditional_branch, final

    -- State configuration
    action_config JSONB        NOT NULL, -- Type-specific configuration

    is_final      BOOLEAN               DEFAULT FALSE,

    created_at    TIMESTAMPTZ  NOT NULL DEFAULT NOW(),

    -- Constraints
    CONSTRAINT chk_state_type CHECK (state_type IN (
                                                    'llm_query',
                                                    'document_retrieval',
                                                    'external_api',
                                                    'conditional_branch',
                                                    'final'
        )),
    CONSTRAINT uq_workflow_state_name UNIQUE (workflow_id, name)
);

-- Indexes
CREATE INDEX idx_workflow_states_workflow_id ON workflow_states (workflow_id);
CREATE INDEX idx_workflow_states_state_type ON workflow_states (state_type);
CREATE INDEX idx_workflow_states_is_final ON workflow_states (is_final) WHERE is_final = TRUE;

-- Add foreign key constraint to workflows.initial_state_id
ALTER TABLE workflows
    ADD CONSTRAINT fk_workflows_initial_state
        FOREIGN KEY (initial_state_id)
            REFERENCES workflow_states (id)
            DEFERRABLE INITIALLY DEFERRED;
```

**Validation Rules** (mapping to FR-016, FR-017, FR-020):

- `state_type` определяет тип действия (FR-016)
- `action_config` содержит специфичную конфигурацию для каждого типа
- Каждый workflow должен иметь хотя бы одно final state (enforced by application)

---

### 1.7 Workflow Transitions Table

Хранит рёбра графа workflow с условиями переходов.

```sql
CREATE TABLE workflow_transitions
(
    id             UUID PRIMARY KEY     DEFAULT gen_random_uuid(),
    workflow_id    UUID        NOT NULL REFERENCES workflows (id) ON DELETE CASCADE,

    from_state_id  UUID        NOT NULL REFERENCES workflow_states (id) ON DELETE CASCADE,
    to_state_id    UUID        NOT NULL REFERENCES workflow_states (id) ON DELETE CASCADE,

    -- Transition condition (evaluated against state execution result)
    condition_expr TEXT,                                  -- JSON path or simple expression
    condition_type VARCHAR(50)          DEFAULT 'always', -- always, json_path, custom

    priority       INTEGER              DEFAULT 0,        -- Higher priority evaluated first when multiple transitions match

    created_at     TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    -- Constraints
    CONSTRAINT chk_condition_type CHECK (condition_type IN ('always', 'json_path', 'custom')),
    CONSTRAINT chk_no_self_loop CHECK (from_state_id != to_state_id
) ,
    CONSTRAINT uq_workflow_transition UNIQUE (workflow_id, from_state_id, to_state_id, condition_expr)
);

-- Indexes
CREATE INDEX idx_workflow_transitions_workflow_id ON workflow_transitions (workflow_id);
CREATE INDEX idx_workflow_transitions_from_state_id ON workflow_transitions (from_state_id);
CREATE INDEX idx_workflow_transitions_priority ON workflow_transitions (priority DESC);
```

**Validation Rules** (mapping to FR-020, FR-021):

- `condition_expr` определяет условие перехода (FR-020)
- `priority` используется для разрешения конфликтов при множественных переходах
- Граф не должен содержать self-loops (enforced by constraint)
- Граф должен быть валидирован на циклы перед выполнением (FR-021, enforced by application)

---

### 1.8 Workflow Executions Table

Хранит состояние выполнения конкретных экземпляров workflow.

```sql
CREATE TABLE workflow_executions
(
    id                UUID PRIMARY KEY     DEFAULT gen_random_uuid(),
    workflow_id       UUID        NOT NULL REFERENCES workflows (id),
    correlation_id    UUID        NOT NULL,                     -- Link to session_history

    current_state_id  UUID REFERENCES workflow_states (id),
    execution_status  VARCHAR(50)          DEFAULT 'running',   -- running, completed, failed, timeout

    started_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    completed_at      TIMESTAMPTZ,

    -- Execution context (accumulated data from all states)
    execution_context JSONB                DEFAULT '{}'::jsonb,

    -- Execution log (state transitions)
    execution_log     JSONB                DEFAULT '[]'::jsonb, -- Array of {state_id, timestamp, result}

    transition_count  INTEGER              DEFAULT 0,
    error_message     TEXT,

    -- Constraints
    CONSTRAINT chk_execution_status CHECK (execution_status IN ('running', 'completed', 'failed', 'timeout')),
    CONSTRAINT chk_transition_count CHECK (transition_count >= 0),
    CONSTRAINT chk_completed_at CHECK (
        completed_at IS NULL OR completed_at >= started_at
        )
);

-- Indexes
CREATE INDEX idx_workflow_executions_workflow_id ON workflow_executions (workflow_id);
CREATE INDEX idx_workflow_executions_correlation_id ON workflow_executions (correlation_id);
CREATE INDEX idx_workflow_executions_status ON workflow_executions (execution_status);
CREATE INDEX idx_workflow_executions_started_at ON workflow_executions (started_at DESC);
```

**Validation Rules** (mapping to FR-017, FR-019, FR-022):

- `transition_count` проверяется против `workflows.max_transitions` (FR-022)
- `execution_log` содержит полный trace выполнения для debugging (FR-017)

---

### 1.9 Batch Jobs Table

Хранит задачи на пакетную обработку множества запросов.

```sql
CREATE TABLE batch_jobs
(
    id                 UUID PRIMARY KEY      DEFAULT gen_random_uuid(),
    user_id            VARCHAR(255) NOT NULL,

    name               VARCHAR(255),
    description        TEXT,

    -- Job configuration
    operation_type     VARCHAR(50)  NOT NULL,                     -- classify, extract, transform, analyze
    operation_config   JSONB        NOT NULL,

    -- Input data
    total_records      INTEGER      NOT NULL,
    input_data         JSONB        NOT NULL,                     -- Array of input records

    -- Execution status
    status             VARCHAR(50)           DEFAULT 'pending',   -- pending, running, completed, failed, cancelled

    created_at         TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    started_at         TIMESTAMPTZ,
    completed_at       TIMESTAMPTZ,

    -- Progress tracking
    processed_records  INTEGER               DEFAULT 0,
    successful_records INTEGER               DEFAULT 0,
    failed_records     INTEGER               DEFAULT 0,

    -- Results
    results            JSONB                 DEFAULT '[]'::jsonb, -- Array of {record_id, status, result}

    error_summary      TEXT,

    -- Constraints
    CONSTRAINT chk_operation_type CHECK (operation_type IN ('classify', 'extract', 'transform', 'analyze')),
    CONSTRAINT chk_status CHECK (status IN ('pending', 'running', 'completed', 'failed', 'cancelled')),
    CONSTRAINT chk_total_records CHECK (total_records > 0 AND total_records <= 10000),
    CONSTRAINT chk_processed_records CHECK (
        processed_records >= 0 AND
        processed_records <= total_records
        ),
    CONSTRAINT chk_record_counts CHECK (
        successful_records + failed_records <= processed_records
        )
);

-- Indexes
CREATE INDEX idx_batch_jobs_user_id ON batch_jobs (user_id);
CREATE INDEX idx_batch_jobs_status ON batch_jobs (status);
CREATE INDEX idx_batch_jobs_created_at ON batch_jobs (created_at DESC);
CREATE INDEX idx_batch_jobs_started_at ON batch_jobs (started_at DESC) WHERE started_at IS NOT NULL;
```

**Validation Rules** (mapping to FR-023, FR-024, FR-025, FR-026, FR-027, FR-043):

- `total_records <= 10000` согласно assumptions в spec.md
- `processed_records`, `successful_records`, `failed_records` обновляются в реальном времени (FR-025)
- `status = 'cancelled'` позволяет остановку с сохранением прогресса (FR-026)

---

## 2. Qdrant Vector Database

### 2.1 Document Chunks Collection

Хранит векторные представления (embeddings) фрагментов документов.

**Collection Configuration**:

```json
{
  "collection_name": "document_chunks",
  "vectors": {
    "size": 384,
    "distance": "Cosine"
  },
  "optimizers_config": {
    "default_segment_number": 2,
    "indexing_threshold": 20000
  },
  "hnsw_config": {
    "m": 16,
    "ef_construct": 100
  }
}
```

**Explanation**:

- `size: 384`: Размерность embeddings от nomic-embed-text
- `distance: Cosine`: Косинусное сходство для поиска (FR-011)
- `indexing_threshold: 20000`: Индексация после 20k векторов для оптимизации
- `m: 16`, `ef_construct: 100`: HNSW параметры для баланса скорости/точности

**Point Schema**:

```json
{
  "id": "<UUID>",
  "vector": [
    0.1,
    0.2,
    ...,
    0.384
  ],
  "payload": {
    "document_id": "<UUID>",
    "chunk_id": "<UUID>",
    "chunk_index": 0,
    "chunk_text": "...",
    "document_title": "...",
    "user_id": "...",
    "created_at": "2025-11-28T00:00:00Z"
  }
}
```

**Payload Fields**:

- `document_id`: Ссылка на `documents.id` в PostgreSQL
- `chunk_id`: Ссылка на `document_chunks.id` в PostgreSQL
- `chunk_index`: Позиция фрагмента в документе для сортировки результатов
- `chunk_text`: Текст фрагмента для отображения в результатах
- `document_title`: Название документа для формирования ссылок (FR-014)
- `user_id`: Для фильтрации по пользователю
- `created_at`: Временная метка для сортировки

**Filtering**:

Поддержка фильтрации по пользователю:

```json
{
  "filter": {
    "must": [
      {
        "key": "user_id",
        "match": {
          "value": "user123"
        }
      }
    ]
  }
}
```

---

### 2.2 Query Patterns

**Similarity Search** (FR-009, FR-010, FR-011, FR-012):

```go
import "github.com/qdrant/go-client/qdrant"

// Search top-N similar chunks
results, err := client.Query(ctx, &qdrant.QueryPoints{
CollectionName: "document_chunks",
Query: qdrant.NewQuery(queryEmbedding...), // From FR-010
Limit: qdrant.PtrOf(uint64(5)), // Top-N configurable (FR-012)
Filter: &qdrant.Filter{                      // Filter by user
Must: []*qdrant.Condition{
qdrant.NewMatch("user_id", userID),
},
},
WithPayload: qdrant.NewWithPayload(true),   // Return full payload
ScoreThreshold: qdrant.PtrOf(float32(0.7)), // Similarity threshold (FR-015)
})
```

**Validation Rules** (mapping to FR-015):

- `score_threshold >= 0.7`: Порог релевантности (configurable)
- Если все результаты ниже порога → сообщить "информация не найдена" (FR-015)

---

## 3. Entity Relationships

```
users (external)
  ├─→ documents (1:N)
  │    └─→ document_chunks (1:N)
  │         └─→ qdrant:document_chunks (1:1)
  │
  ├─→ sessions (1:N)
  │    ├─→ session_history (1:N)
  │    └─→ active_document_ids[] → documents (N:N)
  │
  ├─→ workflows (1:N)
  │    ├─→ workflow_states (1:N)
  │    └─→ workflow_transitions (1:N)
  │         ├─→ from_state_id → workflow_states
  │         └─→ to_state_id → workflow_states
  │
  ├─→ workflow_executions (1:N)
  │    ├─→ workflow_id → workflows
  │    └─→ correlation_id → session_history
  │
  └─→ batch_jobs (1:N)

session_history
  ├─→ correlation_id (UNIQUE) - используется для end-to-end tracing
  ├─→ source_document_ids[] → documents (N:N)
  └─→ source_chunk_ids[] → document_chunks (N:N)
```

---

## 4. Data Retention & Cleanup

**Cleanup Policy** (FR-045):

```sql
-- Delete session history older than 90 days
DELETE
FROM session_history
WHERE request_timestamp < NOW() - INTERVAL '90 days';

-- Delete sessions without recent history
DELETE
FROM sessions
WHERE id NOT IN (SELECT DISTINCT session_id
                 FROM session_history
                 WHERE request_timestamp >= NOW() - INTERVAL '90 days'
    );

-- Soft delete documents not accessed in 180 days
UPDATE documents
SET deleted_at = NOW()
WHERE id NOT IN (SELECT DISTINCT document_id
                 FROM document_chunks
                 WHERE created_at >= NOW() -
    INTERVAL '180 days'
    )
  AND deleted_at IS NULL;

-- Clean up Qdrant points for soft-deleted documents
-- (handled by application when document_chunks are deleted via CASCADE)
```

**Scheduled Job**: Запускать cleanup еженедельно через cron или scheduler service.

---

## 5. Performance Considerations

### 5.1 Database Indexes

**Critical Indexes** (already defined above):

- `documents.user_id` - для быстрого поиска документов пользователя
- `session_history.correlation_id` - для end-to-end tracing
- `session_history.session_id` - для получения истории сессии
- `workflow_executions.correlation_id` - для связи с запросом
- `batch_jobs.status`, `batch_jobs.user_id` - для мониторинга jobs

### 5.2 Query Optimization

**Expected Query Performance**:

- Document lookup by user: `<10ms`
- Session history retrieval: `<20ms` (with pagination)
- Workflow execution status: `<5ms`
- Batch job progress: `<10ms`

**Optimization Techniques**:

- JSONB indexes для `metadata`, `execution_context` columns
- Partitioning для `session_history` по дате (если > 10M records)
- Connection pooling через `pgxpool` (already in research.md)

### 5.3 Qdrant Performance

**Expected Performance** (from research.md):

- Vector search (top-5): `<50ms`
- Insertions: `~45k/sec` (batch insert)
- Index build: automatic после `indexing_threshold`

**Optimization**:

- Batch insert chunks (100-500 at a time)
- Pre-filter by `user_id` для уменьшения search space
- Tune `ef_construct` и `m` для accuracy/speed tradeoff

---

## 6. Migration Strategy

### 6.1 Initial Schema Setup

```sql
-- migrations/001_initial_schema.up.sql

-- Enable UUID extension
CREATE
EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE
EXTENSION IF NOT EXISTS "pgcrypto";

-- Create tables in dependency order
-- (tables defined above in sections 1.1-1.9)
```

### 6.2 Migration Tools

**Recommendation**: [golang-migrate](https://github.com/golang-migrate/migrate)

```bash
migrate create -ext sql -dir migrations -seq initial_schema
migrate -path migrations -database "postgres://user:pass@localhost/llmdb?sslmode=disable" up
```

---

## 7. Validation Summary

**Mapping to Functional Requirements**:

| Requirement | Implementation                                                           |
|-------------|--------------------------------------------------------------------------|
| FR-039      | `documents` table с soft delete                                          |
| FR-040      | `document_chunks` + Qdrant `document_chunks` collection                  |
| FR-041      | `sessions`, `session_history` tables                                     |
| FR-042      | `workflows`, `workflow_states`, `workflow_transitions` tables            |
| FR-043      | `batch_jobs` table с JSONB results                                       |
| FR-044      | Cache не персистентен (in-memory only, handled by Cache Service)         |
| FR-045      | Cleanup policy для устаревших данных (90 дней для истории)               |
| FR-036      | `correlation_id` в `session_history` и `workflow_executions`             |
| FR-021      | Граф validation через application logic (no database cycles enforcement) |
| FR-022      | `workflows.max_transitions` ограничение                                  |

---

## 8. Next Steps

1. **Create OpenAPI Contracts**: Define API schemas для каждого сервиса в `contracts/`
2. **Generate Code**: Use `oapi-codegen` для создания Go types из OpenAPI specs
3. **Write Migrations**: Create SQL migration files для PostgreSQL schema
4. **Implement Repository Layer**: TDD подход для database access layer
5. **Integration Tests**: Contract testing для database schemas

---

## Appendix: Example Data

### Example Document:

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "user_id": "user123",
  "title": "Company Handbook",
  "file_name": "handbook.pdf",
  "file_size_bytes": 2048576,
  "mime_type": "application/pdf",
  "indexing_status": "completed",
  "metadata": {
    "category": "HR",
    "department": "Operations"
  }
}
```

### Example Session History Entry:

```json
{
  "id": "660e8400-e29b-41d4-a716-446655440001",
  "session_id": "770e8400-e29b-41d4-a716-446655440002",
  "correlation_id": "880e8400-e29b-41d4-a716-446655440003",
  "request_text": "What is the dress code policy?",
  "response_text": "According to the handbook, business casual is required...",
  "response_status": "completed",
  "source_document_ids": [
    "550e8400-e29b-41d4-a716-446655440000"
  ],
  "source_chunk_ids": [
    "990e8400-e29b-41d4-a716-446655440004"
  ]
}
```

### Example Workflow Definition:

```json
{z
  "id": "aa0e8400-e29b-41d4-a716-446655440005",
  "name": "customer_analysis_workflow",
  "initial_state_id": "bb0e8400-e29b-41d4-a716-446655440006",
  "max_transitions": 50,
  "states": [
    {
      "id": "bb0e8400-e29b-41d4-a716-446655440006",
      "name": "fetch_customer_data",
      "state_type": "external_api",
      "action_config": {
        "api_endpoint": "/customers/{customer_id}/orders",
        "method": "GET"
      }
    },
    {
      "id": "cc0e8400-e29b-41d4-a716-446655440007",
      "name": "analyze_with_llm",
      "state_type": "llm_query",
      "action_config": {
        "prompt_template": "Analyze customer orders and provide recommendations: {{orders}}"
      }
    },
    {
      "id": "dd0e8400-e29b-41d4-a716-446655440008",
      "name": "final_state",
      "state_type": "final",
      "is_final": true
    }
  ],
  "transitions": [
    {
      "from_state_id": "bb0e8400-e29b-41d4-a716-446655440006",
      "to_state_id": "cc0e8400-e29b-41d4-a716-446655440007",
      "condition_type": "always"
    },
    {
      "from_state_id": "cc0e8400-e29b-41d4-a716-446655440007",
      "to_state_id": "dd0e8400-e29b-41d4-a716-446655440008",
      "condition_type": "always"
    }
  ]
}
```
