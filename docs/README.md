# Dream Game — AI-Driven Isekai RPG

## Навигация по документации

### 📋 Начало работы

- **[Главная концепция](./main-concept.md)** — общее видение проекта, философия дизайна, архитектура
- **[Архитектурный обзор](./ARCHITECTURE_OVERVIEW.md)** — высокоуровневая архитектура системы, компоненты, data flow

### 🎮 Геймплей и механики

- **[Создание персонажа](./gameplay/character-creation.md)** — система создания персонажа через интерактивные сцены
- **[Открывающая сцена](./gameplay/opening-scene.md)** — процедурная генерация первого опыта на основе Beliefs
- **[Система квестов](./gameplay/quest-system.md)** — goal-based квесты с AI-оценкой выполнения

### 🌍 Мир и сеттинг

- **[Мировоззрение](./world/world-setting.md)** — космология, магия, технологический уровень
- **[Расы и культуры](./world/races.md)** — игровые расы, социальная динамика, божества
- **[Генерация мира](./world/world-gen.md)** — процедурная материализация, "туман войны", knowledge graph
- **[Бестиарий](./world/bestiary.md)** — существа Эльтерии, экологическая система, материалы

### 🤖 AI и системы

- **[Движок последствий](./systems/consequence-engine.md)** — living world simulation, cascading events, consequence tracking
- **[Создание NPC](./systems/npc-creation.md)** — процедурная генерация персонажей, memory system, relationship graph

### 📊 Диаграммы

- **[NPC Generation Pipeline](./diagrams/npc-generation-pipeline.mmd)** — процесс генерации NPC с tier-based детализацией
- **[World LOD Materialization](./diagrams/world-lod-materialization.mmd)** — система уровней детализации мира
- **[NPC Memory System](./diagrams/npc-memory-system.mmd)** — как NPC запоминают взаимодействия с игроком
- **[Character Creation Flow](./diagrams/character-creation-flow.mmd)** — адаптивная система создания персонажа

## Статус документации

| Документ | Полнота | Примечания |
|----------|---------|------------|
| main-concept.md | ✅ Завершён | Основная концепция, архитектура памяти, принципы дизайна |
| character-creation.md | ✅ Завершён | Adaptive depth, hybrid approach, belief-driven |
| opening-scene.md | ✅ Завершён | Процедурная генерация на основе персонажа |
| quest-system.md | ✅ Завершён | Goal-based quests, AI evaluation, 10 архетипов |
| consequence-engine.md | ✅ Завершён | Триггеры, cascading events, NPC autonomy |
| npc-creation.md | ✅ Завершён | Tier system, relationship graph, memory |
| world-gen.md | ✅ Завершён | 3-layer architecture, LOD system, knowledge graph |
| world-setting.md | ✅ Завершён | Космология, магия, социальная структура |
| races.md | ✅ Завершён | Расовая динамика, региональная иерархия, божества |
| bestiary.md | ✅ Завершён | Категории существ, экология, крафтинг |

## Архитектурная документация

- ✅ **[ARCHITECTURE_OVERVIEW.md](./ARCHITECTURE_OVERVIEW.md)** — высокоуровневый обзор системы
  - Компоненты и их взаимодействие (9 core components)
  - Data flow diagrams (7 встроенных Mermaid диаграмм)
  - Integration points и контракты
  - Failure modes & graceful degradation
  - **Ответы на технические вопросы**: LLM (Grok/Mistral), Vector DB (pgvector), Graph DB (Neo4j), Queue (Redis), Deploy (Monolith), Frontend (React)

## Диаграммы

Все диаграммы в формате Mermaid с accessibility tags (accTitle, accDescr, alt).

### Встроенные (в ARCHITECTURE_OVERVIEW.md):
- ✅ System architecture diagram
- ✅ Consequence engine sequence
- ✅ Quest evaluation pipeline
- ✅ Player action data flow
- ✅ Graceful degradation strategy
- ✅ NPC generation pipeline
- ✅ World LOD materialization

### Отдельные файлы (в diagrams/):
- ✅ [npc-generation-pipeline.mmd](./diagrams/npc-generation-pipeline.mmd)
- ✅ [world-lod-materialization.mmd](./diagrams/world-lod-materialization.mmd)
- ✅ [npc-memory-system.mmd](./diagrams/npc-memory-system.mmd)
- ✅ [character-creation-flow.mmd](./diagrams/character-creation-flow.mmd)

## Недостающие элементы

### Технические спецификации
- [ ] **technical/tech-stack.md** — финальная документация выбора технологий
  - Детальное обоснование выбора каждой технологии
  - Cost analysis и performance benchmarks
  - Deployment architecture
  - Development environment setup
- [ ] **technical/api-contracts.md** — API контракты между модулями
  - Request/Response schemas
  - Error handling conventions
  - Versioning strategy

### Дополнительная документация
- [ ] **gameplay/combat-system.md** — боевая система (Tactical vs Narrative)
- [ ] **gameplay/crafting-system.md** — система крафтинга
- [ ] **systems/territory-management.md** — управление территорией
- [ ] **world/magic-system.md** — детальная магическая система

## Следующие шаги

1. **Создать technical/tech-stack.md** с финальной документацией стека
2. **Начать MVP разработку** (Phase 1 из ARCHITECTURE_OVERVIEW.md)