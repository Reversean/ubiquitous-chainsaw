# Implementation Plan: Распределённая платформа обработки интеллектуальных запросов

**Branch**: `001-llm-benchmark-platform` | **Date**: 2025-11-28 | **Spec**: [spec.md](./spec.md)
**Input**: Feature specification from `/specs/001-llm-benchmark-platform/spec.md`

**Note**: This template is filled in by the `/speckit.plan` command. See `.specify/templates/commands/plan.md` for the
execution workflow.

## Summary

Микросервисная платформа для обработки пользовательских запросов к языковым моделям с поддержкой RAG (
Retrieval-Augmented Generation), многошаговых workflow и batch обработки. Система построена на микросервисной
архитектуре с 10 функциональными узлами, взаимодействующими через HTTP/gRPC API с OpenAPI контрактами, использующими
векторный поиск по embeddings для семантического поиска в документах и граф состояний для описания сложных workflow.

**Технический подход**:

- Синхронное взаимодействие между узлами через HTTP/gRPC с OpenAPI контрактами
- Векторный поиск с embeddings для RAG
- Граф состояний для multi-step workflow
- Семантическое разбиение документов на фрагменты (chunking)
- Персистентное хранение документов, embeddings, истории сессий, workflow definitions и batch results

## Technical Context

**Language/Version**: Go 1.21+
**Primary Dependencies**: NEEDS CLARIFICATION (HTTP/gRPC framework, vector database, embedding service, API contract
tooling)
**Storage**: NEEDS CLARIFICATION (main database, vector database for embeddings)
**Testing**: Go testing с table-driven tests (TDD подход согласно конституции)
**Target Platform**: Linux server (containerized services)
**Project Type**: Microservices (multiple services communicating via HTTP/gRPC APIs)
**Performance Goals**:

- < 5 сек ответ на простой запрос (P95)
- < 2 сек TTFT для streaming (P95)
- 100+ concurrent requests без деградации
- < 30 сек индексация 10-страничного документа

**Constraints**:

- Technology-agnostic архитектура (может быть реализована на других языках)
- HTTP/gRPC коммуникация с OpenAPI контрактами
- Circuit breaker pattern для предотвращения каскадных сбоев
- Correlation ID для end-to-end трассировки
- Semantic chunking документов по логическим границам
- Векторный поиск по косинусному сходству

**Scale/Scope**:

- 10 микросервисных узлов
- 100+ одновременных пользователей
- Документы до 100 страниц / 10MB
- Batch jobs до 10,000 записей
- История хранится 90 дней

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

### I. Quality-First Development (TDD)

- ✅ **Requirement**: Тесты пишутся ПЕРЕД реализацией
    - **Status**: PASS - План предусматривает TDD цикл для всех компонентов
    - **Evidence**: Testing strategy определена как "Go testing с table-driven tests (TDD подход)"

- ✅ **Requirement**: Явная обработка ошибок (if err != nil)
    - **Status**: PASS - Go принуждает к явной обработке ошибок
    - **Evidence**: Functional requirements FR-024-FR-031 покрывают обработку ошибок

- ✅ **Requirement**: Code comments на английском
    - **Status**: PASS - Будет соблюдаться в реализации
    - **Evidence**: Согласно CLAUDE.md

### II. Simplicity (YAGNI)

- ⚠️ **Requirement**: Делай только то, что нужно СЕЙЧАС
    - **Status**: WARNING - 10 микросервисов для MVP может быть избыточно
    - **Justification**: Требуется уточнить минимальный набор узлов для P1 (простой запрос к LLM)
    - **Action**: Phase 0 research должен определить инкрементальный plan

- ✅ **Requirement**: Не создавай абстракции до паттерна дублирования
    - **Status**: PASS - Спецификация описывает функциональность, не излишние абстракции
    - **Evidence**: Узлы имеют четкие обязанности без преждевременной абстракции

- ✅ **Requirement**: Правило трех (3 раза дублирование → 1 раз абстракция)
    - **Status**: PASS - Будет соблюдаться в реализации

### III. Observability

- ✅ **Requirement**: Структурированное логирование
    - **Status**: PASS
    - **Evidence**: FR-025 требует структурированное логирование, SC-011 требует структурированные логи

- ✅ **Requirement**: Понятные сообщения об ошибках
    - **Status**: PASS
    - **Evidence**: FR-024, FR-028 требуют понятные сообщения об ошибках

- ✅ **Requirement**: Метрики для экспериментов
    - **Status**: PASS
    - **Evidence**: FR-024 требует метрики в реальном времени, SC-010 требует метрики доступны

### IV. Pragmatism

- ✅ **Requirement**: Гибкость требований для учебного проекта
    - **Status**: PASS - Можно итеративно реализовывать P1 → P2 → P3 → P4
    - **Evidence**: User stories приоритизированы, можно начать с P1 (простой запрос)

- ✅ **Requirement**: Итеративность > перфекционизм
    - **Status**: PASS - План предусматривает фазы с проверками
    - **Evidence**: Phased approach с research → design → tasks

**Constitution Check Result**: ⚠️ **PASS WITH WARNINGS**

**Warnings to address in Phase 0**:

1. Определить минимальный набор узлов для P1 MVP (может быть < 10 узлов)
2. Уточнить стратегию инкрементального добавления узлов по мере реализации P2, P3, P4

## Project Structure

### Documentation (this feature)

```text
specs/001-llm-benchmark-platform/
├── spec.md              # Feature specification
├── plan.md              # This file (/speckit.plan command output)
├── research.md          # Phase 0 output (/speckit.plan command)
├── data-model.md        # Phase 1 output (/speckit.plan command)
├── quickstart.md        # Phase 1 output (/speckit.plan command)
├── contracts/           # Phase 1 output (/speckit.plan command)
│   ├── gateway.yaml           # Gateway API (OpenAPI)
│   ├── intent-analyzer.yaml   # Intent Analyzer API (OpenAPI)
│   ├── router.yaml            # Router API (OpenAPI)
│   ├── llm-interface.yaml     # LLM Interface API (OpenAPI)
│   ├── document-indexer.yaml  # Document Indexer API (OpenAPI)
│   ├── retrieval.yaml         # Retrieval Service API (OpenAPI)
│   ├── workflow-orchestrator.yaml # Workflow Orchestrator API (OpenAPI)
│   ├── external-integration.yaml  # External Integration API (OpenAPI)
│   ├── cache.yaml             # Cache Service API (OpenAPI)
│   ├── session-manager.yaml   # Session Manager API (OpenAPI)
│   └── workflow-schema.md     # Workflow graph schema (JSON Schema)
└── tasks.md             # Phase 2 output (/speckit.tasks command - NOT created by /speckit.plan)
```

### Source Code (repository root)

```text
# Microservices architecture
cmd/
├── gateway/             # Gateway service entry point
├── intent-analyzer/     # Intent Analyzer service entry point
├── router/              # Router service entry point
├── llm-interface/       # LLM Interface service entry point
├── document-indexer/    # Document Indexer service entry point
├── retrieval/           # Retrieval Service entry point
├── workflow-orchestrator/  # Workflow Orchestrator service entry point
├── external-integration/   # External Integration service entry point
├── cache/               # Cache Service entry point
└── session-manager/     # Session Manager service entry point

internal/
├── domain/              # Domain entities (Request, Response, Document, Workflow, etc.)
├── httpclient/          # HTTP/gRPC client abstractions для межсервисного взаимодействия
├── embedding/           # Embedding generation/storage abstractions
├── vectordb/            # Vector database abstractions
└── config/              # Configuration loading

pkg/
├── api/                 # Shared API models (generated from OpenAPI)
├── circuitbreaker/      # Circuit breaker implementation
├── retry/               # Retry policies
└── logger/              # Structured logging с correlation ID support

tests/
├── contract/            # Contract tests for OpenAPI specifications
├── integration/         # Integration tests between services
└── unit/                # Unit tests for each package

deployments/
├── docker/              # Dockerfiles for each service
└── k8s/                 # Kubernetes manifests (optional)
```

**Structure Decision**: Выбрана микросервисная архитектура с отдельными entry points для каждого узла в `cmd/`. Общая
бизнес-логика в `internal/`, переиспользуемые библиотеки в `pkg/`. Это позволяет каждому узлу быть независимо
развертываемым и масштабируемым. OpenAPI контракты в `specs/001-llm-benchmark-platform/contracts/` генерируют shared API
models в `pkg/api/`.

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

| Violation                | Why Needed                                                                                                    | Simpler Alternative Rejected Because                                                                                                                                                                                   |
|--------------------------|---------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 10 микросервисов для MVP | Спецификация требует микросервисную архитектуру с независимо масштабируемыми узлами и четкими API контрактами | Монолитное приложение не позволит независимое масштабирование узлов (например, Document Indexer может быть медленным, а Gateway должен оставаться быстрым). Но можно начать с 3-4 узлов для P1 и добавлять постепенно. |

**Resolution**: Phase 0 research определит минимальный набор узлов для P1 MVP.
