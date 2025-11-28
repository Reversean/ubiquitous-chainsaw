# Quickstart Guide: LLM Platform Development

**Date**: 2025-11-28
**Feature**: 001-llm-benchmark-platform
**Purpose**: Quick setup and development guide for the LLM Platform

## Overview

This guide will help you:
1. Set up your development environment
2. Start required infrastructure (PostgreSQL, Qdrant, Ollama)
3. Generate code from OpenAPI contracts
4. Build and run the P1 MVP services (Gateway, LLM Interface, Session Manager)
5. Test the basic query flow

**Estimated time**: 30 minutes

## Prerequisites

- **Go 1.21+** installed ([download](https://go.dev/dl/))
- **Docker** and **Docker Compose** installed ([download](https://docs.docker.com/get-docker/))
- **Make** (optional, for convenience commands)
- **Git** for version control

Verify installations:
```bash
go version        # Should show go1.21 or higher
docker --version  # Should show Docker 20.10+
docker compose version # Should show Docker Compose v2.0+
```

---

## Step 1: Clone and Setup Project

```bash
# Navigate to project directory
cd /home/reversean/Dev/llm-service-benchmark

# Initialize Go module (if not already done)
go mod init github.com/reversean/llm-service-benchmark

# Create necessary directories
mkdir -p cmd/{gateway,llm-interface,session-manager}
mkdir -p internal/{domain,httpclient,config}
mkdir -p pkg/{api,logger,circuitbreaker}
mkdir -p tests/{unit,integration,contract}
mkdir -p deployments/docker
```

---

## Step 2: Start Infrastructure Services

### Create Docker Compose File

Create `deployments/docker/docker-compose.yml`:

```yaml
version: '3.8'

services:
  postgres:
    image: postgres:16
    container_name: llm-platform-postgres
    environment:
      POSTGRES_DB: llmdb
      POSTGRES_USER: llmuser
      POSTGRES_PASSWORD: llmpass
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U llmuser -d llmdb"]
      interval: 10s
      timeout: 5s
      retries: 5

  qdrant:
    image: qdrant/qdrant:latest
    container_name: llm-platform-qdrant
    ports:
      - "6333:6333"  # HTTP API
      - "6334:6334"  # gRPC API
    volumes:
      - qdrant_data:/qdrant/storage
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:6333/health"]
      interval: 10s
      timeout: 5s
      retries: 5

  ollama:
    image: ollama/ollama:latest
    container_name: llm-platform-ollama
    ports:
      - "11434:11434"
    volumes:
      - ollama_data:/root/.ollama
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:11434/"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  postgres_data:
  qdrant_data:
  ollama_data:
```

### Start Services

```bash
cd deployments/docker

# Start all infrastructure services
docker compose up -d

# Wait for services to be healthy (about 30 seconds)
docker compose ps

# Pull Ollama models (this may take a few minutes)
docker exec llm-platform-ollama ollama pull llama3.2
docker exec llm-platform-ollama ollama pull nomic-embed-text

# Verify models are loaded
docker exec llm-platform-ollama ollama list
```

**Expected output**:
```
NAME                    ID              SIZE
llama3.2:latest         ...             2.0GB
nomic-embed-text:latest ...             274MB
```

---

## Step 3: Initialize Database Schema

### Install Migration Tool

```bash
go install -tags 'postgres' github.com/golang-migrate/migrate/v4/cmd/migrate@latest
```

### Create Initial Migration

Create `migrations/001_initial_schema.up.sql`:

```sql
-- Enable UUID extension
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS "pgcrypto";

-- Documents table (from data-model.md)
CREATE TABLE documents (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id VARCHAR(255) NOT NULL,
    title VARCHAR(500) NOT NULL,
    content TEXT NOT NULL,
    file_name VARCHAR(255),
    file_size_bytes BIGINT,
    mime_type VARCHAR(100),
    uploaded_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at TIMESTAMPTZ,
    metadata JSONB DEFAULT '{}'::jsonb,
    indexing_status VARCHAR(50) DEFAULT 'pending',
    indexing_error TEXT,
    indexed_at TIMESTAMPTZ,
    CONSTRAINT chk_file_size CHECK (file_size_bytes IS NULL OR file_size_bytes > 0),
    CONSTRAINT chk_indexing_status CHECK (indexing_status IN ('pending', 'in_progress', 'completed', 'failed'))
);

CREATE INDEX idx_documents_user_id ON documents(user_id) WHERE deleted_at IS NULL;

-- Sessions table (from data-model.md)
CREATE TABLE sessions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id VARCHAR(255) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    expires_at TIMESTAMPTZ,
    active_document_ids UUID[] DEFAULT ARRAY[]::UUID[],
    metadata JSONB DEFAULT '{}'::jsonb,
    CONSTRAINT chk_expires_at CHECK (expires_at IS NULL OR expires_at > created_at)
);

CREATE INDEX idx_sessions_user_id ON sessions(user_id);

-- Session history table (from data-model.md)
CREATE TABLE session_history (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    session_id UUID NOT NULL REFERENCES sessions(id) ON DELETE CASCADE,
    correlation_id UUID NOT NULL UNIQUE,
    request_text TEXT NOT NULL,
    request_timestamp TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    request_metadata JSONB DEFAULT '{}'::jsonb,
    response_text TEXT,
    response_timestamp TIMESTAMPTZ,
    response_status VARCHAR(50) DEFAULT 'pending',
    response_metadata JSONB DEFAULT '{}'::jsonb,
    source_document_ids UUID[],
    source_chunk_ids UUID[],
    CONSTRAINT chk_response_status CHECK (response_status IN ('pending', 'completed', 'failed', 'timeout')),
    CONSTRAINT chk_response_timestamp CHECK (response_timestamp IS NULL OR response_timestamp >= request_timestamp)
);

CREATE INDEX idx_session_history_session_id ON session_history(session_id);
CREATE INDEX idx_session_history_correlation_id ON session_history(correlation_id);
```

Create `migrations/001_initial_schema.down.sql`:

```sql
DROP TABLE IF EXISTS session_history CASCADE;
DROP TABLE IF EXISTS sessions CASCADE;
DROP TABLE IF EXISTS documents CASCADE;
DROP EXTENSION IF EXISTS "pgcrypto";
DROP EXTENSION IF EXISTS "uuid-ossp";
```

### Run Migration

```bash
cd /home/reversean/Dev/llm-service-benchmark

migrate -path migrations -database "postgres://llmuser:llmpass@localhost:5432/llmdb?sslmode=disable" up

# Verify tables were created
docker exec -it llm-platform-postgres psql -U llmuser -d llmdb -c "\dt"
```

**Expected output**:
```
              List of relations
 Schema |      Name        | Type  |  Owner
--------+------------------+-------+---------
 public | documents        | table | llmuser
 public | sessions         | table | llmuser
 public | session_history  | table | llmuser
```

---

## Step 4: Install Go Dependencies

```bash
# HTTP framework
go get github.com/go-chi/chi/v5
go get github.com/go-chi/chi/v5/middleware

# OpenAPI code generation
go install github.com/deepmap/oapi-codegen/v2/cmd/oapi-codegen@latest

# OpenAPI validation
go get github.com/getkin/kin-openapi/openapi3

# Circuit breaker
go get github.com/sony/gobreaker

# PostgreSQL driver
go get github.com/jackc/pgx/v5
go get github.com/jackc/pgx/v5/pgxpool

# Qdrant client
go get github.com/qdrant/go-client

# Ollama API
go get github.com/ollama/ollama/api

# Logging
# (Go 1.21+ has built-in slog, no additional dependency needed)
```

---

## Step 5: Generate Code from OpenAPI Contracts

### Create Code Generation Script

Create `scripts/generate-api-code.sh`:

```bash
#!/usr/bin/env bash

set -e

CONTRACTS_DIR="specs/001-llm-benchmark-platform/contracts"
OUTPUT_DIR="pkg/api"

mkdir -p "$OUTPUT_DIR"

echo "Generating API code from OpenAPI contracts..."

# Generate Gateway API
oapi-codegen -package api \
  -generate types,chi-server \
  "$CONTRACTS_DIR/gateway.yaml" > "$OUTPUT_DIR/gateway.go"
echo "✓ Generated gateway.go"

# Generate LLM Interface API
oapi-codegen -package api \
  -generate types,chi-server \
  "$CONTRACTS_DIR/llm-interface.yaml" > "$OUTPUT_DIR/llm_interface.go"
echo "✓ Generated llm_interface.go"

# Generate Session Manager API
oapi-codegen -package api \
  -generate types,chi-server \
  "$CONTRACTS_DIR/session-manager.yaml" > "$OUTPUT_DIR/session_manager.go"
echo "✓ Generated session_manager.go"

echo ""
echo "Code generation complete! Generated files in $OUTPUT_DIR/"
```

Make executable and run:

```bash
chmod +x scripts/generate-api-code.sh
./scripts/generate-api-code.sh
```

**Expected output**:
```
Generating API code from OpenAPI contracts...
✓ Generated gateway.go
✓ Generated llm_interface.go
✓ Generated session_manager.go

Code generation complete! Generated files in pkg/api/
```

---

## Step 6: Implement P1 MVP Services

For this quickstart, we'll create minimal implementations to get the system running. Full TDD implementation will follow in the main development phase.

### 6.1 Session Manager Service

Create `cmd/session-manager/main.go`:

```go
package main

import (
    "context"
    "encoding/json"
    "log"
    "log/slog"
    "net/http"
    "time"

    "github.com/go-chi/chi/v5"
    "github.com/go-chi/chi/v5/middleware"
    "github.com/google/uuid"
    "github.com/jackc/pgx/v5/pgxpool"

    "github.com/reversean/llm-service-benchmark/pkg/api"
)

type Server struct {
    db *pgxpool.Pool
}

func (s *Server) CreateSession(w http.ResponseWriter, r *http.Request) {
    var req api.CreateSessionRequest
    if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
        http.Error(w, "Invalid request", http.StatusBadRequest)
        return
    }

    sessionID := uuid.New()
    now := time.Now()

    _, err := s.db.Exec(context.Background(),
        "INSERT INTO sessions (id, user_id, created_at, updated_at) VALUES ($1, $2, $3, $4)",
        sessionID, req.UserId, now, now)
    if err != nil {
        slog.Error("Failed to create session", "error", err)
        http.Error(w, "Internal server error", http.StatusInternalServerError)
        return
    }

    resp := api.SessionResponse{
        SessionId: sessionID.String(),
        UserId:    req.UserId,
        CreatedAt: now.Format(time.RFC3339),
        UpdatedAt: now.Format(time.RFC3339),
    }

    w.Header().Set("Content-Type", "application/json")
    w.WriteStatus(http.StatusCreated)
    json.NewEncoder(w).Encode(resp)
}

// TODO: Implement other session manager endpoints

func (s *Server) HealthCheck(w http.ResponseWriter, r *http.Request) {
    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(map[string]string{"status": "healthy"})
}

func main() {
    ctx := context.Background()

    // Connect to PostgreSQL
    dbURL := "postgres://llmuser:llmpass@localhost:5432/llmdb"
    pool, err := pgxpool.New(ctx, dbURL)
    if err != nil {
        log.Fatal("Unable to connect to database:", err)
    }
    defer pool.Close()

    server := &Server{db: pool}

    r := chi.NewRouter()
    r.Use(middleware.RequestID)
    r.Use(middleware.Logger)
    r.Use(middleware.Recoverer)

    // Register routes
    api.HandlerFromMux(server, r)

    slog.Info("Session Manager starting on :8082")
    if err := http.ListenAndServe(":8082", r); err != nil {
        log.Fatal(err)
    }
}
```

### 6.2 LLM Interface Service

Create `cmd/llm-interface/main.go`:

```go
package main

import (
    "context"
    "encoding/json"
    "log"
    "log/slog"
    "net/http"

    "github.com/go-chi/chi/v5"
    "github.com/go-chi/chi/v5/middleware"
    "github.com/ollama/ollama/api"

    apiTypes "github.com/reversean/llm-service-benchmark/pkg/api"
)

type Server struct {
    ollamaClient *api.Client
}

func (s *Server) GenerateResponse(w http.ResponseWriter, r *http.Request) {
    var req apiTypes.GenerateRequest
    if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
        http.Error(w, "Invalid request", http.StatusBadRequest)
        return
    }

    // Call Ollama
    ctx := context.Background()
    generateReq := &api.GenerateRequest{
        Model:  "llama3.2",
        Prompt: req.Prompt,
    }

    var responseText string
    err := s.ollamaClient.Generate(ctx, generateReq, func(resp api.GenerateResponse) error {
        responseText += resp.Response
        return nil
    })

    if err != nil {
        slog.Error("LLM generation failed", "error", err)
        http.Error(w, "LLM unavailable", http.StatusServiceUnavailable)
        return
    }

    resp := apiTypes.GenerateResponse{
        GeneratedText: responseText,
        Model:         "llama3.2",
        FinishReason:  apiTypes.Completed,
    }

    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(resp)
}

func (s *Server) HealthCheck(w http.ResponseWriter, r *http.Request) {
    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(map[string]string{"status": "healthy"})
}

func main() {
    // Create Ollama client
    client, err := api.ClientFromEnvironment()
    if err != nil {
        log.Fatal("Failed to create Ollama client:", err)
    }

    server := &Server{ollamaClient: client}

    r := chi.NewRouter()
    r.Use(middleware.RequestID)
    r.Use(middleware.Logger)
    r.Use(middleware.Recoverer)

    apiTypes.HandlerFromMux(server, r)

    slog.Info("LLM Interface starting on :8081")
    if err := http.ListenAndServe(":8081", r); err != nil {
        log.Fatal(err)
    }
}
```

### 6.3 Gateway Service

Create `cmd/gateway/main.go`:

```go
package main

import (
    "bytes"
    "context"
    "encoding/json"
    "log"
    "log/slog"
    "net/http"

    "github.com/go-chi/chi/v5"
    "github.com/go-chi/chi/v5/middleware"
    "github.com/google/uuid"

    "github.com/reversean/llm-service-benchmark/pkg/api"
)

type Server struct {
    llmURL     string
    sessionURL string
}

func (s *Server) SubmitQuery(w http.ResponseWriter, r *http.Request) {
    var req api.QueryRequest
    if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
        http.Error(w, "Invalid request", http.StatusBadRequest)
        return
    }

    correlationID := uuid.New()

    // Call LLM Interface
    llmReq := map[string]interface{}{
        "prompt": req.Query,
    }
    llmBody, _ := json.Marshal(llmReq)

    llmResp, err := http.Post(s.llmURL+"/api/v1/llm/generate", "application/json", bytes.NewBuffer(llmBody))
    if err != nil {
        slog.Error("LLM call failed", "error", err)
        http.Error(w, "LLM unavailable", http.StatusServiceUnavailable)
        return
    }
    defer llmResp.Body.Close()

    var llmResult map[string]interface{}
    json.NewDecoder(llmResp.Body).Decode(&llmResult)

    responseText := llmResult["generated_text"].(string)

    // Save to session history (async - simplified for quickstart)
    // TODO: Implement proper session history saving

    resp := api.QueryResponse{
        CorrelationId: correlationID.String(),
        ResponseText:  responseText,
        Status:        api.Completed,
    }

    w.Header().Set("Content-Type", "application/json")
    w.Header().Set("X-Correlation-ID", correlationID.String())
    json.NewEncoder(w).Encode(resp)
}

func (s *Server) HealthCheck(w http.ResponseWriter, r *http.Request) {
    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(map[string]string{"status": "healthy"})
}

func main() {
    server := &Server{
        llmURL:     "http://localhost:8081",
        sessionURL: "http://localhost:8082",
    }

    r := chi.NewRouter()
    r.Use(middleware.RequestID)
    r.Use(middleware.Logger)
    r.Use(middleware.Recoverer)

    api.HandlerFromMux(server, r)

    slog.Info("Gateway starting on :8080")
    if err := http.ListenAndServe(":8080", r); err != nil {
        log.Fatal(err)
    }
}
```

---

## Step 7: Build and Run Services

```bash
# Build all services
go build -o bin/gateway ./cmd/gateway
go build -o bin/llm-interface ./cmd/llm-interface
go build -o bin/session-manager ./cmd/session-manager

# Run services in separate terminals (or use tmux/screen)
# Terminal 1:
./bin/session-manager

# Terminal 2:
./bin/llm-interface

# Terminal 3:
./bin/gateway
```

**Expected logs**:
```
Session Manager starting on :8082
LLM Interface starting on :8081
Gateway starting on :8080
```

---

## Step 8: Test the System

### Create a Session

```bash
curl -X POST http://localhost:8082/api/v1/sessions \
  -H "Content-Type: application/json" \
  -d '{
    "user_id": "user123"
  }'
```

**Expected response**:
```json
{
  "session_id": "550e8400-e29b-41d4-a716-446655440000",
  "user_id": "user123",
  "created_at": "2025-11-28T10:30:00Z",
  "updated_at": "2025-11-28T10:30:00Z"
}
```

### Submit a Query

```bash
curl -X POST http://localhost:8080/api/v1/query \
  -H "Content-Type: application/json" \
  -d '{
    "query": "Explain how electric cars work",
    "user_id": "user123",
    "session_id": "550e8400-e29b-41d4-a716-446655440000"
  }'
```

**Expected response** (may take 2-3 seconds):
```json
{
  "correlation_id": "880e8400-e29b-41d4-a716-446655440003",
  "response_text": "Electric cars work by using electric motors powered by rechargeable batteries...",
  "status": "completed",
  "processing_time_ms": 2341
}
```

### Check Health

```bash
curl http://localhost:8080/health
curl http://localhost:8081/health
curl http://localhost:8082/health
```

---

## Step 9: Verify Database

```bash
# Check sessions
docker exec -it llm-platform-postgres psql -U llmuser -d llmdb \
  -c "SELECT id, user_id, created_at FROM sessions;"

# Check session history
docker exec -it llm-platform-postgres psql -U llmuser -d llmdb \
  -c "SELECT correlation_id, request_text, response_status FROM session_history;"
```

---

## Next Steps

Now that P1 MVP is running, you can:

1. **Implement Full TDD Development**: Follow `tasks.md` to implement remaining features with test-first approach
2. **Add P2 Features (RAG)**: Implement Document Indexer and Retrieval Service
3. **Add P3 Features (Workflows)**: Implement Workflow Orchestrator and External Integration
4. **Improve Error Handling**: Add circuit breakers, retries, proper logging
5. **Write Tests**: Unit tests, integration tests, contract tests

---

## Troubleshooting

### Issue: "Cannot connect to Docker daemon"
**Solution**: Ensure Docker is running:
```bash
sudo systemctl start docker  # Linux
# or open Docker Desktop on Mac/Windows
```

### Issue: "Port already in use"
**Solution**: Check and kill processes using ports 8080-8082, 5432, 6333, 11434:
```bash
lsof -ti:8080 | xargs kill -9
```

### Issue: "Ollama model not found"
**Solution**: Pull the model again:
```bash
docker exec llm-platform-ollama ollama pull llama3.2
```

### Issue: "Database migration failed"
**Solution**: Reset database:
```bash
migrate -path migrations -database "postgres://llmuser:llmpass@localhost:5432/llmdb?sslmode=disable" down
migrate -path migrations -database "postgres://llmuser:llmpass@localhost:5432/llmdb?sslmode=disable" up
```

---

## Cleanup

To stop and remove all containers:

```bash
cd deployments/docker
docker compose down -v  # -v removes volumes (WARNING: deletes all data)
```

---

## Additional Resources

- [Go Chi Router Documentation](https://go-chi.io/)
- [oapi-codegen Guide](https://github.com/deepmap/oapi-codegen)
- [Ollama API Documentation](https://docs.ollama.com/api)
- [PostgreSQL pgx Driver](https://github.com/jackc/pgx)
- [Project Specification](./spec.md)
- [Data Model](./data-model.md)
- [OpenAPI Contracts](./contracts/)

---

**Congratulations!** You have successfully set up and run the P1 MVP of the LLM Platform. 🎉
