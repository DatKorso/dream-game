## World Generation System

### Философия: Туман войны + Процедурная материализация

**Концепция:**
- **Базовый слой** — абстрактный каркас мира (статичен, лёгкий)
- **Динамический слой** — детали генерируются по мере исследования игроком
- **Knowledge Graph** — растёт органически, хранит только открытое

**Преимущества:**
- ✅ Не требует хранения всего мира сразу (легковесность)
- ✅ Консистентность (seed-based generation)
- ✅ Уникальность (каждый игрок открывает детали по-своему)
- ✅ Масштабируемость (можно генерировать бесконечно)
- ✅ Living world (события меняют мир)

---

### Трёхслойная архитектура мира

```
┌─────────────────────────────────────────────┐
│   БАЗОВЫЙ СЛОЙ (Base Layer)                │
│   Статичный каркас, архетипы, правила       │
│   Хранится: JSON config, ~10KB              │
└─────────────────────────────────────────────┘
              ↓ материализация ↓
┌─────────────────────────────────────────────┐
│   ДИНАМИЧЕСКИЙ СЛОЙ (Dynamic Layer)         │
│   Процедурная генерация при исследовании    │
│   Хранится: Graph DB, растёт органически    │
└─────────────────────────────────────────────┘
              ↓ изменения ↓
┌─────────────────────────────────────────────┐
│   СЛОЙ СОБЫТИЙ (Event Layer)                │
│   Живые изменения от действий игрока/AI     │
│   Хранится: Event log + Graph updates       │
└─────────────────────────────────────────────┘
```

---

### Layer 1: Базовый слой (Абстрактный каркас)

**Что хранится:**

#### 1.1. Географические архетипы

```json
{
  "regions": [
    {
      "id": "region_northern_kingdom",
      "archetype": "feudal_kingdom",
      "name_template": "[Adjective] Kingdom",
      "biome": "temperate_plains",
      "size": "large",
      "dominant_race": "human",
      "tech_level": "late_medieval",
      "government": "feudal_monarchy",
      "religions": ["pantheon_main"],
      "neighbors": ["region_elven_forest", "region_mountain_dwarves"],
      "relations": {
        "region_elven_forest": "neutral",
        "region_mountain_dwarves": "allied"
      },
      "special_features": ["capital_city", "major_trade_routes"]
    },
    {
      "id": "region_elven_forest",
      "archetype": "ancient_forest_realm",
      "name_template": "[Tree/Nature] + [Suffix]",
      "biome": "ancient_forest",
      "size": "medium",
      "dominant_race": "elf",
      "tech_level": "low_tech_high_magic",
      "government": "council_of_elders",
      "religions": ["old_gods", "nature_spirits"],
      "neighbors": ["region_northern_kingdom", "region_wild_lands"],
      "relations": {
        "region_northern_kingdom": "neutral",
        "region_wild_lands": "hostile"
      },
      "special_features": ["world_tree", "ancient_ruins"]
    },
    {
      "id": "region_mountain_dwarves",
      "archetype": "mountain_stronghold",
      "name_template": "[Metal/Stone] + [Mountain/Hold]",
      "biome": "mountains",
      "size": "small",
      "dominant_race": "dwarf",
      "tech_level": "advanced_metallurgy",
      "government": "clan_confederation",
      "religions": ["pantheon_main", "ancestor_worship"],
      "neighbors": ["region_northern_kingdom", "region_orcish_steppes"],
      "relations": {
        "region_northern_kingdom": "allied",
        "region_orcish_steppes": "hostile"
      },
      "special_features": ["deep_mines", "underground_city"]
    }
    // ... ещё 5-10 регионов
  ]
}
```

**Ключевые моменты:**
- **Архетипы** вместо конкретики ("feudal kingdom" vs "Kingdom of Valencia")
- **Templates** для названий (генерируются при первом упоминании)
- **Отношения** между регионами (базовые, могут меняться)
- **Фичи** (что особенного есть в регионе)

---

#### 1.2. Фракции-архетипы

```json
{
  "faction_archetypes": [
    {
      "id": "royal_court",
      "type": "government",
      "alignment": "lawful_neutral",
      "power_level": "high",
      "goals": ["maintain_order", "expand_territory", "collect_taxes"],
      "values": ["tradition", "hierarchy", "stability"],
      "typical_members": ["nobles", "knights", "bureaucrats"]
    },
    {
      "id": "merchants_guild",
      "type": "economic",
      "alignment": "neutral",
      "power_level": "medium",
      "goals": ["profit", "free_trade", "influence"],
      "values": ["wealth", "pragmatism", "connections"],
      "typical_members": ["traders", "craftsmen", "bankers"]
    },
    {
      "id": "mages_tower",
      "type": "magical",
      "alignment": "true_neutral",
      "power_level": "medium-high",
      "goals": ["knowledge", "magical_research", "isolation"],
      "values": ["wisdom", "secrecy", "power"],
      "typical_members": ["mages", "scholars", "apprentices"]
    },
    {
      "id": "thieves_guild",
      "type": "criminal",
      "alignment": "chaotic_neutral",
      "power_level": "medium",
      "goals": ["profit", "freedom", "survival"],
      "values": ["cunning", "loyalty_to_guild", "secrecy"],
      "typical_members": ["thieves", "spies", "smugglers"]
    },
    {
      "id": "silver_compass",
      "type": "special",
      "alignment": "neutral_good",
      "power_level": "medium",
      "goals": ["help_strangers", "maintain_balance", "prevent_catastrophes"],
      "values": ["compassion", "duty", "knowledge"],
      "typical_members": ["stranger_helpers", "scholars", "peacekeepers"],
      "unique": true
    }
    // ... ещё архетипы
  ]
}
```

**Детализация при генерации:**
```
Архетип "royal_court" в регионе "northern_kingdom"
→ Генерируется как "Royal Court of Valencia"
→ Создаётся King NPC (процедурно)
→ Создаются придворные (по мере встречи)
```

---

#### 1.3. Location Templates (Шаблоны локаций)

```json
{
  "location_templates": {
    "capital_city": {
      "size": "large",
      "population_range": [30000, 100000],
      "districts": ["noble_quarter", "merchant_district", "slums", "temple_district", "docks_or_gates"],
      "key_buildings": ["palace", "cathedral", "market", "guild_halls", "taverns"],
      "typical_npcs": ["king", "nobles", "merchants", "guards", "beggars", "craftsmen"],
      "available_services": ["shops", "inns", "temples", "banks", "libraries"],
      "security_level": "high"
    },
    "town": {
      "size": "medium",
      "population_range": [1000, 10000],
      "districts": ["market_square", "residential", "outskirts"],
      "key_buildings": ["town_hall", "temple", "tavern", "blacksmith"],
      "typical_npcs": ["mayor", "guards", "shopkeepers", "locals"],
      "available_services": ["basic_shops", "inn", "temple"],
      "security_level": "medium"
    },
    "village": {
      "size": "small",
      "population_range": [50, 1000],
      "districts": ["center", "farms"],
      "key_buildings": ["elder_house", "shrine", "tavern_or_inn"],
      "typical_npcs": ["elder", "farmers", "blacksmith", "healer"],
      "available_services": ["basic_goods", "rest"],
      "security_level": "low"
    },
    "dungeon": {
      "type": "adventuring_site",
      "danger_level_range": [1, 10],
      "themes": ["ancient_ruins", "monster_lair", "bandit_hideout", "cursed_temple", "underground_cavern"],
      "typical_inhabitants": ["monsters", "undead", "bandits", "beasts"],
      "loot_potential": "high",
      "respawn": false
    }
  }
}
```

---

### Layer 2: Динамический слой (Процедурная материализация)

#### Система LOD (Level of Detail)

**3 уровня детализации:**

```
DISTANT (не посещено, только слухи)
  ↓
MEDIUM (в пути, базовая информация)
  ↓
CLOSE (на месте, полная детализация)
```

---

#### 2.1. DISTANT Level (Абстрактное знание)

**Что знает игрок:**
- Название региона (если слышал)
- Общее описание (архетип)
- Слухи (процедурно сгенерированные)

**Пример:**
```
AI GM: "Старик в таверне упоминает Северное Королевство — 
богатые земли, управляемые справедливым королём. Говорят, 
столица Валенсия — жемчужина севера."

Graph DB хранит:
{
  "id": "region_001",
  "name": "Северное Королевство",
  "capital": "Валенсия",
  "archetype": "feudal_kingdom",
  "lod": "distant",
  "known_by_player": true,
  "rumors": ["rich_lands", "just_king", "beautiful_capital"]
}
```

**Детали НЕ генерируются** (экономия ресурсов).

---

#### 2.2. MEDIUM Level (Базовая детализация)

**Триггер:** Игрок направляется в регион OR активно расспрашивает.

**Что генерируется:**
- Название столицы (из template)
- Король/правитель (имя, базовые traits)
- Основные фракции региона
- Географические особенности

**Пример:**
```
Игрок: "Я хочу отправиться в Северное Королевство"

AI GM генерирует:
- Name: "Королевство Валенсия" (от template "[Adjective] Kingdom")
- Capital: "Город Валенсия" (50,000 жителей)
- Ruler: King Aldric III (generated NPC, Tier 2, basic traits)
- Factions: Royal Court, Merchants Guild, Mages Tower, Silver Compass chapter
- Geography: Temperate plains, major river (River Silvar), trade routes

Graph DB обновляется:
{
  "id": "region_001",
  "lod": "medium",
  "detailed_name": "Королевство Валенсия",
  "capital_city_id": "city_001",
  "ruler_npc_id": "npc_king_aldric",
  "factions": ["faction_royal_court_001", "faction_merchants_001"],
  "geography": {...}
}
```

**Игрок получает:**
```
AI GM: "Королевство Валенсия раскинулось на плодородных равнинах вдоль реки Сильвар. 
Столица — город Валенсия, крупнейший торговый центр региона. 
Правит король Альдрик III, известный своей справедливостью.

Путь займёт 5 дней пути на лошади."
```

---

#### 2.3. CLOSE Level (Полная детализация)

**Триггер:** Игрок прибыл в локацию.

**Что генерируется:**
- Детальное описание города (districts)
- Key NPCs (major + minor tier)
- Доступные локации (taverns, shops, palace)
- Текущие события (quests, conflicts)
- Atmosphere (погода, настроение толпы)

**Пример: Прибытие в Валенсию**

```
AI GM prompt (internal):
Generate city: Valencia
- Template: capital_city
- Population: 50,000 (rolled)
- Ruler: King Aldric III (already exists)
- Current situation: [check world events] → Peace, but rumours of bandits
- Generate 5 districts
- Generate 3 Major NPCs (questgivers)
- Generate 10 Minor NPCs (shopkeepers, guards)
- Generate 3 quests (based on NPC goals + world state)

AI генерирует:
{
  "city_id": "city_valencia_001",
  "name": "Валенсия",
  "population": 52341,
  "lod": "close",
  "districts": [
    {
      "id": "district_noble",
      "name": "Благородный квартал",
      "description": "Широкие улицы, особняки, охраняемые ворота",
      "npcs": ["lord_edric", "lady_isolde", "guards"],
      "locations": ["palace", "noble_estates", "royal_gardens"]
    },
    {
      "id": "district_merchant",
      "name": "Торговый район",
      "description": "Шумный рынок, лавки, запахи специй",
      "npcs": ["merchant_oscar", "blacksmith_torin", "shopkeepers"],
      "locations": ["grand_market", "guild_hall", "warehouses"]
    },
    {
      "id": "district_slums",
      "name": "Трущобы",
      "description": "Узкие переулки, ветхие дома, подозрительные личности",
      "npcs": ["beggar_folk", "thieves", "elyra_hiding_here"],
      "locations": ["back_alleys", "abandoned_houses", "thieves_den_hidden"]
    }
    // ... ещё 2 district
  ],
  "major_npcs": [
    "npc_king_aldric",
    "npc_captain_marcus_guard",
    "npc_guildmaster_helena"
  ],
  "active_quests": [
    "quest_bandit_problem",
    "quest_missing_caravan",
    "quest_mysterious_illness"
  ],
  "current_events": [
    "festival_preparation",
    "rumour_of_stranger_arrival"
  ]
}
```

**Игрок видит:**
```
AI GM: "Вы входите в Валенсию через южные ворота. Город полон жизни — 
торговцы зазывают покупателей, дети играют на площади, 
стражники патрулируют улицы.

Вы видите несколько районов:
- На холме — Благородный квартал с королевским дворцом
- В центре — шумный Торговый район
- У восточной стены — Храмовый квартал
- У доков реки Сильвар — Портовый район
- На окраине — Трущобы

Что вы делаете?"
```

---

### Knowledge Graph Structure

#### Узлы (Nodes)

```
LOCATION
  ├── Region
  ├── City
  ├── District
  ├── Building
  └── Dungeon/Wildlands

NPC
  ├── Major NPC
  ├── Minor NPC
  └── Background NPC

FACTION
  ├── Government
  ├── Guild
  ├── Religious
  ├── Criminal
  └── Special

EVENT
  ├── Historical Event
  ├── Current Event
  └── Player Action Event

ITEM
  ├── Artifact
  ├── Quest Item
  └── Notable Item

QUEST
  ├── Active
  ├── Completed
  └── Failed

KNOWLEDGE
  ├── Lore
  ├── Rumor
  └── Secret
```

#### Рёбра (Edges)

```
LOCATED_IN (NPC/Item/Event → Location)
PART_OF (Location → Location) // город часть региона
CONTROLS (Faction → Location)
MEMBER_OF (NPC → Faction)
ALLIED_WITH / AT_WAR_WITH / NEUTRAL_TO (Faction ↔ Faction)
RELATIONSHIP (NPC ↔ NPC/Player) // trust, hatred, etc.
KNOWS (NPC → Knowledge)
HAPPENED_AT (Event → Location)
TRIGGERED_BY (Event → Player/NPC)
RELATED_TO (Quest → NPC/Location/Item)
OWNS (NPC → Item)
DISCOVERED_BY (Location/NPC/Knowledge → Player)
```

---

### Процедурная генерация: Seed-based консистентность

**Проблема:** Как избежать того, чтобы город менял название каждый раз?

**Решение:** Seed-based generation

```python
def generate_location(location_id, archetype, player_context):
    seed = hash(location_id)  # Фиксированный seed для этой локации
    random.seed(seed)
    
    # Генерация всегда одинакова для этого ID
    name = generate_name_from_template(archetype.name_template, seed)
    ruler = generate_npc(archetype.ruler_type, seed + 1)
    factions = generate_factions(archetype.factions, seed + 2)
    
    # НО: текущее состояние может меняться
    current_events = generate_events_based_on_world_state(player_context)
    
    return {
        "name": name,  # Константа
        "ruler": ruler,  # Константа (может умереть позже)
        "factions": factions,  # Константы (могут меняться отношения)
        "events": current_events  # Динамика
    }
```

**Результат:**
- Город "Валенсия" всегда будет "Валенсия" для всех игроков
- Король Альдрик всегда Альдрик (хотя может умереть в ходе игры)
- НО: текущие события уникальны для каждого игрока

---

### "Туман войны": Discovery System

#### Состояния знания

**UNKNOWN (неизвестно):**
```json
{
  "location_id": "city_valencia_001",
  "discovered": false,
  "player_knowledge": null
}
```
Игрок даже не слышал об этом месте.

**RUMORED (слухи):**
```json
{
  "location_id": "city_valencia_001",
  "discovered": "rumored",
  "player_knowledge": {
    "name": "Валенсия",
    "type": "city",
    "region": "Северное Королевство",
    "rumors": [
      "Богатый торговый город",
      "Справедливый король",
      "Проблемы с бандитами"
    ],
    "source": "npc_tavern_keeper"
  }
}
```
Игрок слышал название и слухи, но детали неизвестны.

**VISITED (посещено):**
```json
{
  "location_id": "city_valencia_001",
  "discovered": "visited",
  "player_knowledge": {
    "full_details": true,
    "districts_known": ["merchant", "noble", "slums"],
    "npcs_met": ["king_aldric", "merchant_oscar"],
    "quests_available": ["bandit_problem"],
    "last_visit": "2025-11-15",
    "reputation": 10
  }
}
```
Игрок был там, знает детали.

**WELL_KNOWN (хорошо известно):**
```json
{
  "location_id": "city_valencia_001",
  "discovered": "well_known",
  "player_knowledge": {
    "full_details": true,
    "secrets_known": ["thieves_guild_location", "kings_illegitimate_son"],
    "all_npcs_met": true,
    "reputation": 50,
    "key_events_participated": ["saved_city_from_bandits"]
  }
}
```
Игрок живёт там или провёл много времени, знает секреты.

---

### Shared vs Personal Knowledge

**Концепция:** Базовый мир общий, но детали персональны.

#### Shared Knowledge (между всеми игроками):

```json
{
  "shared_world_state": {
    "regions": [...],  // Базовые регионы
    "major_factions": [...],  // Основные фракции
    "major_npcs": [...],  // Ключевые NPC (короли, боги)
    "world_events": [...]  // Глобальные события (войны, катаклизмы)
  }
}
```

**Примеры:**
- Королевство Валенсия существует для всех
- Король Альдрик — общий NPC
- Война между дварфами и орками — известный факт

#### Personal Knowledge (уникально для игрока):

```json
{
  "player_world_state": {
    "discovered_locations": [...],
    "met_npcs": [...],  // Minor и Background NPC уникальны
    "active_quests": [...],
    "reputation": {...},
    "personal_events": [...]  // События из действий игрока
  }
}
```

**Примеры:**
- Эйра (девочка-беглец) — личный NPC игрока А
- Квест "Спасти Эйру" — личный для игрока А
- Игрок Б может встретить другую девочку с похожей историей (процедурно сгенерированную)

#### Асинхронный мультиплеер (опционально):

**Shared discoveries:**
```
Игрок А открыл тайную пещеру в горах
→ Записывается в shared world state
→ Игрок Б (в другой сессии) может найти ту же пещеру
→ Может найти записку от Игрока А ("Здесь был Героман")
→ OR встретить NPC, который упоминает "другого странника"
```

**Privacy control:**
```
Игрок может выбрать:
- Share all discoveries (другие видят, что ты открыл)
- Share major only (только важные локации/NPC)
- Private mode (твои открытия только для тебя)
```

---

### Динамические изменения мира

#### World State Evolution

**Мир живёт и меняется:**

**Пример 1: Смерть короля**
```
Король Альдрик умирает (от старости OR игрок убил OR событие)
→ Graph DB обновляется:
  - Node "npc_king_aldric": alive = false, death_date = X
  - Создаётся новый узел: "npc_prince_edric" (successor)
  - Edge CONTROLS от Royal Court → City меняется (новый правитель)
  - Event "coronation_of_edric" создаётся
→ Все игроки (если в том же world state) видят изменения
→ AI GM генерирует questlines вокруг этого (succession crisis?)
```

**Пример 2: Война изменяет границы**
```
Дварфы захватывают орочью крепость (событие от Consequence Engine)
→ Region "orcish_steppes" теряет location "fortress_ironpeak"
→ Region "mountain_dwarves" получает контроль
→ Орки бегут → refugee crisis в соседних регионах
→ New quests: помочь беженцам OR помочь дварфам закрепиться
```

**Пример 3: Игрок строит город**
```
Игрок получил землю (Territory Management)
→ Создаёт новый узел: "location_player_settlement"
→ PART_OF region X
→ CONTROLLED_BY player
→ Со временем растёт (population увеличивается)
→ Может стать major city (если игрок инвестирует)
→ Другие игроки могут посетить (shared world state)
```

---

### Пример: Полный цикл генерации локации

**Сценарий:** Игрок впервые направляется в Валенсию.

**Шаг 1: DISTANT → MEDIUM (в пути)**
```
Игрок: "Я хочу пойти в Валенсию"

AI запрашивает Graph DB:
- Location "valencia" exists? → No (только архетип region_northern_kingdom)
- Trigger MEDIUM generation

AI генерирует (seed-based):
- City name: "Валенсия" (от template + seed)
- Population: 52,341 (random в диапазоне, но фиксированный seed)
- Ruler: King Aldric III (NPC Tier 2, basic stats)
- Factions: 4 major (Royal Court, Merchants, Mages, Silver Compass)

Graph DB создаёт узлы:
- Node: city_valencia_001
- Node: npc_king_aldric_001
- Nodes: 4 faction instances
- Edges: CONTROLS, PART_OF, etc.

AI GM отвечает:
"Вы направляетесь в Валенсию, столицу Северного Королевства. 
Путь займёт 5 дней. По дороге вы встречаете торговцев, 
которые рассказывают о городе..."
```

**Шаг 2: MEDIUM → CLOSE (прибытие)**
```
Игрок прибыл (5 дней прошло in-game)

AI запрашивает Graph DB:
- Location valencia: lod = medium
- Trigger CLOSE generation

AI генерирует (контекстно):
- 5 districts (процедурно, но seed-based names)
- 10 key buildings per district
- 3 Major NPCs (questgivers) + 20 Minor NPCs (shopkeepers, etc.)
- 5 active quests (based on world state + NPC goals)
- Current atmosphere (peaceful, festival coming)

Graph DB обновляется:
- Nodes: 5 districts, 50 buildings, 23 NPCs, 5 quests
- Edges: LOCATED_IN, MEMBER_OF, RELATED_TO, etc.
- city_valencia_001: lod = close

AI GM описывает:
"Вы входите через южные ворота Валенсии. Город раскинулся перед вами...
[detailed description]

Куда направляетесь?"
```

**Шаг 3: Взаимодействие и органический рост**
```
Игрок: "Иду в таверну"

AI:
- Ищет tavern в merchant_district
- Если нет конкретной → генерирует "The Golden Mug"
- Генерирует NPC tavern keeper (Tier 3 → Minor if interacts много)
- Создаёт atmosphere (игроки играют в карты, бард поёт)

Graph DB:
- Node: building_tavern_golden_mug
- Node: npc_tavern_keeper_oswin (Tier 3)
- Edge: LOCATED_IN (tavern → merchant_district)

Игрок разговаривает с Oswin (NPC):
- Interaction count +1
- Если продолжит → Tier 3 → Tier 2 (upgrade NPC, больше деталей)
- Oswin может упомянуть quest (rumour о пропавшем караване)
```

---

### Технические детали хранения

**Graph DB schema пример (Neo4j-style):**

```cypher
// Создание региона
CREATE (r:Region {
  id: 'region_001',
  name: 'Северное Королевство',
  archetype: 'feudal_kingdom',
  lod: 'medium'
})

// Создание города
CREATE (c:City {
  id: 'city_valencia_001',
  name: 'Валенсия',
  population: 52341,
  lod: 'close'
})

// Связь
CREATE (c)-[:PART_OF]->(r)

// Создание NPC
CREATE (n:NPC {
  id: 'npc_king_aldric',
  name: 'Король Альдрик III',
  tier: 'major',
  alive: true
})

// Связь управления
CREATE (n)-[:RULES]->(c)

// Запрос: Найти всех NPC в Валенсии
MATCH (n:NPC)-[:LOCATED_IN]->(c:City {name: 'Валенсия'})
RETURN n

// Запрос: Найти все локации, которые игрок посетил
MATCH (p:Player {id: 'player_001'})-[:DISCOVERED]->(l:Location)
RETURN l
```