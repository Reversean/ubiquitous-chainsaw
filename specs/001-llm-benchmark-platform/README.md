# Спецификации модулей платформы LLM

Данная директория содержит детальные функциональные спецификации для каждого микросервисного узла платформы.

## Структура спецификаций

Каждая спецификация модуля включает:
- **Назначение** - описание роли модуля в системе
- **Пользовательские истории** - сценарии использования с критериями приемки
- **Функциональные требования** - детальное описание функций (FR-XXX-NNN)
- **Нефункциональные требования** - производительность, надежность, масштабируемость
- **Зависимости** - связи с другими модулями
- **Критерии приемки** - чеклист для валидации готовности

## Список модулей

### P1 (Приоритет 1 - MVP)

1. **[Шлюз (Gateway)](specs/gateway.md)** - Точка входа, валидация, маршрутизация запросов
2. **[Интерфейс LLM (LLM Interface)](specs/llm-interface.md)** - Генерация текста через языковые модели
3. **[Менеджер сессий (Session Manager)](specs/session-manager.md)** - Управление контекстом и историей

### P2 (Приоритет 2 - RAG)

4. **[Индексатор документов (Document Indexer)](./document-indexer.md)** - Загрузка, разбиение, индексация
5. **[Сервис поиска (Retrieval Service)](./retrieval.md)** - Семантический поиск по векторам
6. **[Маршрутизатор (Router)](./router.md)** - Координация RAG процесса

### P3 (Приоритет 3 - Workflows)

7. **[Оркестратор workflow (Workflow Orchestrator)](./workflow-orchestrator.md)** - Управление многошаговыми процессами
8. **[Интеграция с внешними сервисами (External Integration)](./external-integration.md)** - Вызовы внешних API

### P4 (Приоритет 4 - Оптимизация)

9. **[Анализатор намерений (Intent Analyzer)](./intent-analyzer.md)** - Определение типа запроса
10. **[Сервис кэша (Cache Service)](./cache.md)** - Кэширование частых ответов

## Инкрементальная реализация

Модули должны реализовываться в порядке приоритетов:

**Этап 1 (P1)**: Gateway → LLM Interface → Session Manager
- Цель: Простые запросы к LLM с сохранением истории

**Этап 2 (P2)**: Document Indexer → Retrieval Service → Router
- Цель: RAG - ответы на основе документов

**Этап 3 (P3)**: Workflow Orchestrator → External Integration
- Цель: Многошаговые процессы с внешними вызовами

**Этап 4 (P4)**: Intent Analyzer → Cache Service
- Цель: Оптимизация производительности

## Соглашения об именовании

### Функциональные требования
- Формат: `FR-{MODULE}-{NUMBER}`
- Пример: `FR-GW-001`, `FR-LLM-015`
- MODULE: GW (Gateway), LLM (LLM Interface), SM (Session Manager), DI (Document Indexer), RS (Retrieval Service), RT (Router), WO (Workflow Orchestrator), EI (External Integration), IA (Intent Analyzer), CS (Cache Service)

### Нефункциональные требования
- Формат: `NFR-{MODULE}-{NUMBER}`
- Пример: `NFR-GW-001`

### Пользовательские истории
- Формат: История N: {Название} (Приоритет: PN)

## Зависимости между модулями

```
Клиенты
    ↓
[Gateway] ← координирует все запросы
    ↓
    ├─→ [Intent Analyzer] - анализ типа запроса (P4)
    ↓
    ├─→ [LLM Interface] - прямые запросы (P1)
    ├─→ [Router] - RAG запросы (P2)
    ├─→ [Workflow Orchestrator] - workflow (P3)
    ↓
    └─→ [Session Manager] - сохранение истории (P1)

[Router] (P2)
    ├─→ [Retrieval Service] - поиск фрагментов
    └─→ [LLM Interface] - генерация с контекстом

[Retrieval Service] (P2)
    └─→ [Document Indexer] - получение метаданных

[Workflow Orchestrator] (P3)
    ├─→ [LLM Interface] - генерация на шагах
    ├─→ [Retrieval Service] - поиск документов
    └─→ [External Integration] - внешние API

Все модули могут использовать:
    ├─→ [Cache Service] - кэширование (P4)
    └─→ [Session Manager] - логирование (P1)
```

## Внешние зависимости

### Инфраструктурные сервисы

- **PostgreSQL** - основная БД (documents, sessions, workflows)
- **Qdrant** - векторная БД (embeddings)
- **Ollama** - генерация текста и embeddings

### Протоколы взаимодействия

- HTTP/REST API с OpenAPI контрактами
- Server-Sent Events для streaming
- gRPC (опционально, для performance-critical paths)

## Сквозные требования

Все модули ДОЛЖНЫ:

1. **Логирование**:
   - Структурированные логи (JSON)
   - Correlation ID в каждой записи
   - Уровни: info, warn, error

2. **Метрики**:
   - Счетчики операций
   - Гистограммы времени выполнения
   - Gauge для текущего состояния

3. **Health Check**:
   - Эндпоинт `/health`
   - Статус зависимостей
   - Graceful shutdown

4. **Обработка ошибок**:
   - Структурированные ошибки (error, message)
   - Correlation ID в ошибках
   - Retry для временных сбоев

5. **Безопасность**:
   - Валидация входных данных
   - Rate limiting (где применимо)
   - Сокрытие internal details

6. **Тестирование**:
   - Покрытие >= 80%
   - Unit tests для логики
   - Contract tests для API

## Справочная информация

- [Общая спецификация платформы](spec.md)
- [План реализации](plan.md)
- [Исследование технологий](research.md)
- [Модель данных](data-model.md)
- [OpenAPI контракты](../contracts/)
- [Руководство по быстрому старту](quickstart.md)

---

**Статус документа**: Проектирование
**Последнее обновление**: 2025-11-28
