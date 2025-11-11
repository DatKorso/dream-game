# Dream Game — AI-Driven Isekai RPG

> Текстовая ролевая игра нового поколения с AI Game Master, глубокими механиками и живым миром

## 🎮 О проекте

**Dream Game** — это амбициозная попытка создать текстовую RPG, которая превосходит AI Dungeon и character.ai за счёт:

- 🤖 **AI GM с памятью** — использует Vector DB и Graph DB для запоминания всех действий и их последствий
- 🌍 **Живой мир** — NPC действуют автономно, фракции конфликтуют, события развиваются без участия игрока
- 🎯 **Meaningful choices** — каждое решение имеет реальные последствия, квесты можно проваливать
- 📊 **Goal-based quests** — AI оценивает выполнение целей, а не проверяет чеклисты
- 🗺️ **Процедурная генерация** — мир материализуется по мере исследования (LOD система)
- 💭 **Belief-driven design** — персонаж определяется убеждениями, а не характеристиками

## 📚 Документация

Вся проектная документация находится в директории **[`docs/`](./docs/)**

### Быстрый старт

- **[Главная концепция](./docs/main-concept.md)** — начните отсюда для понимания видения проекта
- **[Архитектурный обзор](./docs/ARCHITECTURE_OVERVIEW.md)** — высокоуровневая архитектура системы с диаграммами
- **[Навигация по документации](./docs/README.md)** — полный список всех документов

### Основные документы

#### Геймплей
- [Создание персонажа](./docs/gameplay/character-creation.md) — интерактивная система через сцены
- [Открывающая сцена](./docs/gameplay/opening-scene.md) — процедурная генерация на основе Beliefs
- [Система квестов](./docs/gameplay/quest-system.md) — goal-based квесты с AI-оценкой

#### Мир и сеттинг
- [Мировоззрение](./docs/world/world-setting.md) — космология Эльтерии, магия, технологии
- [Расы](./docs/world/races.md) — игровые расы и социальная динамика
- [Генерация мира](./docs/world/world-gen.md) — LOD система и "туман войны"
- [Бестиарий](./docs/world/bestiary.md) — существа и экологическая система

#### AI и системы
- [Движок последствий](./docs/systems/consequence-engine.md) — living world simulation
- [Создание NPC](./docs/systems/npc-creation.md) — процедурная генерация персонажей с памятью

## 🏗️ Архитектура

### Ключевые компоненты

```
┌─────────────┐
│   Player    │
└──────┬──────┘
       │
   ┌───▼────┐
   │ AI GM  │ ◄─── LLM API (Grok/Mistral)
   └───┬────┘
       │
   ┌───┴────────────────────┐
   │                        │
┌──▼─────────┐      ┌──────▼──────┐
│ Vector DB  │      │  Graph DB   │
│  (Memory)  │      │(World State)│
└────────────┘      └─────────────┘
```

**Технологический стек:**
- **LLM**: Grok-4-fast (quality) + Mistral-Nemo (simple)
- **Vector DB**: PostgreSQL + pgvector (semantic memory)
- **Graph DB**: Neo4j Community Edition (world state)
- **Backend**: FastAPI (Python) / NestJS (TypeScript)
- **Frontend**: React/Next.js
- **Queue**: Redis + Bull

См. [ARCHITECTURE_OVERVIEW.md](./docs/ARCHITECTURE_OVERVIEW.md) для полной архитектуры.

## ✨ Уникальные фичи

### 1. Consequence Engine
Каждое действие игрока запускает цепочку последствий:
- Убил торговца → семья мстит → экономика региона меняется
- Провалил квест спасения → NPC умирает → город помнит твою неудачу

### 2. Living NPCs
- **Tier система** (Major/Minor/Background) с автоматическим апгрейдом
- **Память** через Vector DB — NPC помнят все взаимодействия
- **Автономные цели** — NPC действуют независимо от игрока
- **Relationship graph** — сложные связи между персонажами

### 3. Procedural World
- **LOD материализация** — детали генерируются по мере исследования
- **Seed-based consistency** — одно и то же место всегда одинаково
- **Dynamic updates** — мир меняется от действий игрока и событий

### 4. Goal-Based Quests
- AI оценивает: "Решена ли проблема NPC?"
- Множество путей решения каждого квеста
- Квесты могут проваливаться с реальными последствиями

## 🎯 Текущий статус

### ✅ Завершено
- [x] Полная документация концепции (12 документов)
- [x] Архитектурный дизайн с диаграммами (11 Mermaid diagrams)
- [x] Технические решения (выбор стека)
- [x] Дизайн всех основных систем

### 🚧 В разработке
- [ ] MVP Phase 1 (proof of concept)
  - [ ] Basic AI GM с LLM integration
  - [ ] Simple Graph DB schema
  - [ ] Character creation flow
  - [ ] One sample location

### 📋 Запланировано
- Phase 2: Core Systems (Consequence Engine, Quest Evaluator, NPC Generator)
- Phase 3: Polish & Scale (все 10 архетипов квестов, multi-region world)
- Phase 4: Advanced Features (async multiplayer, territory management)

## 🤝 Философия проекта

Вдохновлено лучшими практиками настольных RPG:

- **Burning Wheel** — Beliefs, Instincts, Bonds вместо просто характеристик
- **Powered by the Apocalypse** — meaningful choices с последствиями
- **Shadowrun/Call of Cthulhu** — asymmetric progression (сила имеет цену)
- **Old-school D&D** — живой мир, который не ждёт игрока

## 📖 Как читать документацию

**Для быстрого понимания:**
1. [main-concept.md](./docs/main-concept.md) — общее видение (30 мин чтения)
2. [ARCHITECTURE_OVERVIEW.md](./docs/ARCHITECTURE_OVERVIEW.md) — как это работает (20 мин)

**Для глубокого погружения:**
- Читайте документы по категориям из [docs/README.md](./docs/README.md)
- Изучайте диаграммы в [docs/diagrams/](./docs/diagrams/)

**Для разработчиков:**
- Начните с [ARCHITECTURE_OVERVIEW.md](./docs/ARCHITECTURE_OVERVIEW.md)
- Изучите API contracts и data flows
- См. Development Phases для плана реализации

## 📜 Лицензия

TBD (пока в разработке концепции)

## 👤 Автор

Korso — концепция и дизайн
