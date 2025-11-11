## Quest System: AI-Driven Dynamic Quests

### Проблема традиционных квест-систем

**Scripted подход (традиционные RPG):**
```
Quest: "Убей 10 крыс"
Tracking: rat_kill_count >= 10
Completion: Boolean flag
Reward: Fixed (100 gold, 50 XP)
```

**Почему не работает в AI-driven игре:**
- ❌ Жёсткие сценарии (нет гибкости)
- ❌ Механические цели (gamey, не immersive)
- ❌ Один способ решения (linear)
- ❌ Забывается контекст (AI не помнит, зачем убивать крыс)
- ❌ Скучное повторение (каждый игрок видит одно и то же)

---

### Философия: Goal-Based Quests

**Вместо задач (tasks) → Цели (goals):**

```
ПЛОХО (task-based):
"Принеси мне 5 яблок из сада"

ХОРОШО (goal-based):
NPC Goal: "Мне нечем кормить детей"
Solution space: 
  - Принести яблоки из сада
  - Купить яблоки на рынке
  - Украсть яблоки
  - Дать денег NPC
  - Найти работу для NPC
  - Научить NPC рыбачить
  - Привести NPC в приют
  - ... (бесконечно способов)
```

**AI оценивает:** "Решена ли проблема NPC?" (не checklist, а состояние мира)

---

### Трёхслойная структура квеста

#### Layer 1: Surface (Нарратив)

**Что видит игрок:**
```
AI GM: "Женщина хватает тебя за рукав. Её глаза полны отчаяния.

— Пожалуйста, помогите... Моя дочь пропала три дня назад. 
Она пошла в лес за ягодами и не вернулась. Стража говорит, 
что слишком опасно искать... но она всё, что у меня есть.

Женщина всхлипывает."
```

**Нет UI элемента "QUEST RECEIVED: Find daughter"**
**Нет quest markers**
**Только естественный диалог**

---

#### Layer 2: Simulation (Объективные условия)

**Что хранится в системе:**
```json
{
  "quest_id": "quest_missing_daughter_001",
  "type": "rescue",
  "archetype": "missing_person",
  "generated_from": "npc_goal",
  
  "npc_questgiver": {
    "id": "npc_mother_helena",
    "emotional_state": "desperate",
    "relationship_to_target": "mother"
  },
  
  "target": {
    "id": "npc_daughter_elise",
    "status": "missing",
    "location": "forest_clearing_hidden",
    "condition": "trapped_by_bandits",
    "time_missing": "3_days",
    "urgency": "high"
  },
  
  "goal_conditions": {
    "primary": "daughter_status == 'safe' AND mother_knows_daughter_safe",
    "acceptable_states": [
      "daughter_returned_to_mother",
      "daughter_safe_and_mother_informed",
      "daughter_found_alive"
    ],
    "failure_states": [
      "daughter_dead",
      "mother_dead",
      "quest_timeout_exceeded"
    ]
  },
  
  "context": {
    "world_state_snapshot": {
      "mother_location": "city_valencia_slums",
      "mother_wealth": "poor",
      "guards_unwilling_to_help": true,
      "forest_danger_level": "medium",
      "bandit_activity": "high"
    },
    "clues": [
      "daughter_went_to_forest",
      "berries_location_north_forest",
      "recent_bandit_sightings",
      "guards_mention_screams_heard_3_days_ago"
    ]
  },
  
  "time_constraints": {
    "urgent": true,
    "soft_deadline": "7_days",
    "hard_deadline": "14_days",
    "consequence_of_delay": "daughter_health_deteriorates"
  }
}
```

**Ключевые моменты:**
- **Goal conditions** — абстрактные, не boolean flags
- **Multiple acceptable states** — не один способ решения
- **Failure states** — квест может провалиться
- **World state snapshot** — чтобы AI понимал контекст
- **Clues** — зацепки для расследования

---

#### Layer 3: Tracking (AI Context)

**Что AI отслеживает:**

```json
{
  "quest_id": "quest_missing_daughter_001",
  "state": "in_progress",
  "stage": "investigating",
  
  "player_knowledge": [
    "knows_daughter_missing",
    "knows_daughter_name_elise",
    "knows_went_to_forest_for_berries",
    "heard_rumor_bandits_active"
  ],
  
  "player_actions_relevant": [
    {
      "action": "talked_to_guards",
      "result": "guards_refused_to_help",
      "timestamp": "day_1"
    },
    {
      "action": "went_to_forest",
      "result": "found_torn_cloth_near_clearing",
      "timestamp": "day_2"
    },
    {
      "action": "talked_to_hunter_npc",
      "result": "learned_bandit_camp_location",
      "timestamp": "day_2"
    }
  ],
  
  "progress_indicators": {
    "investigation_progress": 60,  // 0-100
    "urgency_level": "high",
    "player_engagement": "active",
    "estimated_completion_proximity": "near"
  },
  
  "ai_notes": [
    "Player is actively investigating",
    "Player knows general location (forest)",
    "Player has not yet found exact location (bandit camp)",
    "NPC hunter provided crucial clue",
    "Player seems committed to helping"
  ]
}
```

**AI использует это для:**
- Генерации релевантных NPC реакций
- Подсказок (если игрок застрял)
- Оценки прогресса
- Определения completion

---

### Генерация квестов: 4 источника

#### 1. NPC Goals (основной источник)

**Из NPC Generation системы:**
```json
{
  "npc_id": "npc_mother_helena",
  "goals": [
    {
      "type": "emotional",
      "description": "Find my missing daughter",
      "urgency": "critical",
      "can_become_quest": true,
      "quest_archetype": "rescue"
    }
  ]
}
```

**Когда NPC goal → Quest:**
```python
def generate_quest_from_npc_goal(npc, goal, player_context):
    if goal.urgency == "critical" and npc.trust(player) > threshold:
        quest = {
            "type": goal.quest_archetype,
            "questgiver": npc.id,
            "goal_description": goal.description,
            "world_state": snapshot_current_world(),
            "time_constraint": calculate_urgency(goal.urgency),
            "clues": generate_investigation_clues(goal),
            "success_conditions": define_success(goal.type),
        }
        return quest
```

**Примеры NPC Goals → Quests:**
```
NPC: Blacksmith
Goal: "Get revenge on bandits who killed my son"
→ Quest: Track down bandit group, multiple solutions (kill, justice, negotiate)

NPC: Merchant
Goal: "Recover stolen caravan"
→ Quest: Find thieves, retrieve goods (or compensate merchant)

NPC: Mage
Goal: "Find rare magical component for research"
→ Quest: Locate herb/crystal in dangerous area
```

---

#### 2. World Events (динамические)

**От Consequence Engine:**
```json
{
  "event_id": "event_plague_outbreak",
  "type": "crisis",
  "location": "city_valencia",
  "severity": "high",
  "generates_quests": [
    {
      "type": "investigate_source",
      "description": "Find the source of mysterious illness",
      "urgency": "critical",
      "multiple_questgivers": ["priest", "healer", "city_guard_captain"]
    },
    {
      "type": "gather_resources",
      "description": "Bring medicine/herbs to healers",
      "urgency": "high"
    },
    {
      "type": "protect_healthy",
      "description": "Help evacuate uninfected citizens",
      "urgency": "medium"
    }
  ]
}
```

**Один event → множество квестов (emergent)**

---

#### 3. Player Actions (обратная связь)

**Игрок случайно создаёт проблему:**
```
Игрок: "Я поджигаю таверну"

AI GM:
1. Таверна горит
2. NPC tavern keeper теперь homeless
3. NPC создаёт goal: "Find new shelter"
4. Другие NPC создают goal: "Punish arsonist"
5. Guards создают quest: "Investigate fire"

→ Emergent quests из действий игрока
```

**Пример цепочки:**
```
Player убивает бандита
→ Бандит имел семью (процедурно генерируется)
→ Семья создаёт quest: "Find who killed father"
→ Bandit guild создаёт quest: "Revenge for fallen member"
→ City guards: "Investigate murder" (даже если игрок был прав)
```

---

#### 4. Faction Conflicts (политические)

**Из межфракционных отношений:**
```json
{
  "conflict_id": "merchants_vs_thieves",
  "factions": ["merchants_guild", "thieves_guild"],
  "tension_level": 80,
  "generates_quests": [
    {
      "from_faction": "merchants_guild",
      "quest_type": "eliminate_threat",
      "description": "Sabotage thieves guild operations",
      "offered_to": "players_with_merchant_reputation > 30"
    },
    {
      "from_faction": "thieves_guild",
      "quest_type": "heist",
      "description": "Steal from merchant vault",
      "offered_to": "players_with_underworld_contacts"
    },
    {
      "from_faction": "city_council",
      "quest_type": "mediate",
      "description": "Negotiate peace between factions",
      "offered_to": "players_with_neutral_reputation"
    }
  ]
}
```

**Игрок может выбрать сторону OR посредничать**

---

### Quest Archetypes (шаблоны)

**10 основных архетипов:**

#### 1. RESCUE
```json
{
  "archetype": "rescue",
  "goal": "Save someone/something",
  "success_conditions": [
    "target_status == 'safe'",
    "target_returned_to_safety",
    "threat_eliminated"
  ],
  "failure_conditions": [
    "target_dead",
    "timeout_exceeded"
  ],
  "complexity_variants": {
    "simple": "rescue from bandits",
    "medium": "rescue from collapsing dungeon (time limit)",
    "complex": "rescue hostage without alerting captors (stealth)"
  }
}
```

#### 2. INVESTIGATE / MYSTERY
```json
{
  "archetype": "investigate",
  "goal": "Uncover truth about event/person/place",
  "success_conditions": [
    "player_learned_key_information",
    "mystery_solved",
    "culprit_identified"
  ],
  "tracking": {
    "clues_found": 0,
    "clues_total": "dynamic",  // AI generates as player investigates
    "key_npcs_interviewed": [],
    "theories_formed": []  // player can propose theories
  },
  "completion_check": "AI evaluates if player has enough info to solve mystery"
}
```

#### 3. FETCH / RETRIEVAL
```json
{
  "archetype": "fetch",
  "goal": "Obtain specific item/information",
  "success_conditions": [
    "player_has_item AND delivered_to_questgiver",
    "OR questgiver_goal_satisfied_alternative_way"
  ],
  "flexibility": {
    "steal_item": true,
    "buy_item": true,
    "craft_similar_item": true,
    "find_alternative": true
  }
}
```

#### 4. ESCORT / PROTECTION
```json
{
  "archetype": "escort",
  "goal": "Protect NPC/object from point A to B",
  "success_conditions": [
    "target_arrived_at_destination",
    "target_health > 0",
    "no_critical_damage"
  ],
  "failure_conditions": [
    "target_dead",
    "target_captured",
    "player_abandoned_target"
  ],
  "dynamic_threats": "AI generates encounters based on route/world state"
}
```

#### 5. ELIMINATE / COMBAT
```json
{
  "archetype": "eliminate",
  "goal": "Defeat enemy/threat",
  "success_conditions": [
    "threat_neutralized"  // killed OR captured OR negotiated surrender
  ],
  "alternatives": {
    "combat": "fight directly",
    "stealth": "assassinate quietly",
    "trap": "lure into trap",
    "poison": "non-combat kill",
    "negotiate": "convince to leave",
    "intimidate": "scare away"
  }
}
```

#### 6. CRAFTING / CREATION
```json
{
  "archetype": "crafting",
  "goal": "Create specific item/structure",
  "success_conditions": [
    "item_created AND quality_acceptable",
    "structure_built AND functional"
  ],
  "requires": {
    "materials": ["list_of_materials"],
    "skills": ["crafting_knowledge"],
    "tools": ["workshop_access"]
  },
  "sub_quests": "gathering materials can spawn sub-quests"
}
```

#### 7. POLITICAL / INFLUENCE
```json
{
  "archetype": "political",
  "goal": "Change faction relationship / power balance",
  "success_conditions": [
    "faction_A_relationship_with_B > target_value",
    "faction_A_power_level increased",
    "council_vote_outcome == desired"
  ],
  "methods": {
    "persuasion": "talk to key NPCs",
    "blackmail": "gather dirt on opponents",
    "assassination": "remove opposition",
    "economic": "bribe/fund faction",
    "demonstration": "public show of power"
  }
}
```

#### 8. EXPLORE / DISCOVER
```json
{
  "archetype": "explore",
  "goal": "Find hidden location/knowledge",
  "success_conditions": [
    "location_discovered",
    "knowledge_obtained",
    "map_completed"
  ],
  "tracking": {
    "exploration_progress": "percentage_of_area_covered",
    "landmarks_found": [],
    "secrets_uncovered": []
  }
}
```

#### 9. TIMED CRISIS
```json
{
  "archetype": "timed_crisis",
  "goal": "Prevent disaster before deadline",
  "success_conditions": [
    "disaster_prevented",
    "casualties_minimized"
  ],
  "time_pressure": {
    "real_time": false,  // in-game time
    "deadline": "X in-game days",
    "escalation": "situation worsens over time"
  },
  "example": "Stop ritual before moon rises, prevent dam collapse, cure plague"
}
```

#### 10. MORAL DILEMMA
```json
{
  "archetype": "moral_dilemma",
  "goal": "Make choice between conflicting values",
  "success_conditions": "player_made_choice",  // no "right" answer
  "outcomes": {
    "choice_A": {
      "consequences": ["NPC_A_saved", "NPC_B_dies", "faction_X_angry"],
      "moral_weight": "utilitarian"
    },
    "choice_B": {
      "consequences": ["NPC_B_saved", "NPC_A_dies", "faction_Y_grateful"],
      "moral_weight": "deontological"
    },
    "choice_C_creative": "player finds third option (AI evaluates)"
  }
}
```

---

### Quest Tracking: AI as Judge

**Проблема:** Как AI понимает, что квест выполнен, если нет жёстких флагов?

**Решение: Multi-layer evaluation**

#### Step 1: Player Action Detection

**Каждое значимое действие игрока логируется:**
```json
{
  "action_id": "action_12345",
  "type": "dialogue",
  "player_said": "Я нашёл твою дочь. Она в безопасности в храме.",
  "target_npc": "npc_mother_helena",
  "location": "city_valencia_slums",
  "timestamp": "day_5",
  "context": {
    "daughter_status": "safe_in_temple",
    "daughter_health": "healthy",
    "mother_emotional_state": "anxious"
  }
}
```

#### Step 2: Relevant Quest Identification

**System ищет активные квесты, релевантные этому action:**
```python
def find_relevant_quests(action):
    # Semantic search in Vector DB
    relevant_quests = vector_db.search(
        query=f"{action.type} {action.target_npc} {action.player_said}",
        filter="quest_status == 'active'",
        top_k=5
    )
    return relevant_quests
```

**Результат:**
```json
{
  "relevant_quests": [
    {
      "quest_id": "quest_missing_daughter_001",
      "similarity_score": 0.95,
      "reason": "mentions daughter, target_npc is questgiver"
    }
  ]
}
```

#### Step 3: AI Evaluation Prompt

**Для каждого релевантного квеста, AI получает:**

```
SYSTEM PROMPT:
You are a Quest Evaluation AI. Determine if player action advances or completes the quest.

QUEST DETAILS:
- Quest ID: quest_missing_daughter_001
- Type: rescue
- Goal: Save Helena's missing daughter Elise
- Success Conditions:
  * Daughter is safe
  * Mother knows daughter is safe
- Failure Conditions:
  * Daughter dead
  * Mother dead
  * Timeout (14 days)

WORLD STATE (when quest started):
- Daughter: missing, last seen in forest
- Mother: desperate, poor, in city slums
- Time passed: 3 days

CURRENT WORLD STATE:
- Daughter: in temple, healthy, safe
- Mother: still in slums, anxious (doesn't know yet)
- Time passed: 5 days

PLAYER ACTION:
- Action: dialogue with mother Helena
- Player said: "Я нашёл твою дочь. Она в безопасности в храме."
- Location: city slums (where mother lives)

PREVIOUS PLAYER ACTIONS (relevant):
1. Talked to guards (refused to help)
2. Went to forest, found torn cloth
3. Talked to hunter, learned bandit camp location
4. Infiltrated bandit camp
5. Rescued daughter from bandits
6. Brought daughter to temple for healing
7. [NOW] Informing mother

EVALUATE:
1. Is the quest goal achieved? (Yes/No/Partial)
2. Which success conditions are met?
3. What is the new quest state? (in_progress/near_completion/completed/failed)
4. Should the quest be marked as completed?
5. Generate narrative response for completion (if applicable)

OUTPUT FORMAT: JSON
```

**AI Response:**
```json
{
  "evaluation": {
    "goal_achieved": true,
    "success_conditions_met": [
      "daughter_is_safe: YES (in temple, healthy)",
      "mother_knows_daughter_safe: YES (player just informed her)"
    ],
    "failure_conditions_met": [],
    "new_quest_state": "completed",
    "completion_method": "rescued_via_combat_and_informed_questgiver",
    "mark_completed": true
  },
  
  "narrative_response": {
    "mother_reaction": "Глаза Хелены наполняются слезами. Она хватает твои руки.",
    "dialogue": "— Элиза... жива? Она... она в безопасности? — Хелена рыдает от облегчения. — Спасибо... спасибо... Я не знаю, как отблагодарить вас...",
    "emotional_state_change": "desperate → relieved, grateful",
    "relationship_change": "+50 trust, +30 gratitude"
  },
  
  "consequences": [
    "mother_helena: emotional_state = 'relieved'",
    "mother_helena: relationship_with_player = 'deeply_grateful'",
    "daughter_elise: safe, will return to mother when healed",
    "reputation_in_slums: +10 (word spreads about hero)"
  ]
}
```

#### Step 4: Graph DB Update

**Квест помечается как завершённый:**
```cypher
MATCH (q:Quest {id: 'quest_missing_daughter_001'})
SET q.status = 'completed',
    q.completion_date = timestamp(),
    q.completion_method = 'player_rescued_and_informed'

// Создаём событие
CREATE (e:Event {
  type: 'quest_completed',
  quest_id: 'quest_missing_daughter_001',
  player_id: 'player_001',
  timestamp: timestamp()
})

// Обновляем отношения
MATCH (p:Player {id: 'player_001'})-[r:RELATIONSHIP]-(n:NPC {id: 'npc_mother_helena'})
SET r.trust = r.trust + 50,
    r.gratitude = 100

// Добавляем событие в историю NPC
MATCH (n:NPC {id: 'npc_mother_helena'})
CREATE (n)-[:REMEMBERS]->(e)
```

#### Step 5: Vector DB Logging

**Добавляем в память игрока:**
```python
vector_db.add_memory({
    "type": "quest_completion",
    "quest_id": "quest_missing_daughter_001",
    "summary": "Rescued Helena's daughter Elise from bandits, brought to temple, informed mother",
    "key_moments": [
        "Found daughter in bandit camp",
        "Fought bandits to free her",
        "Brought to temple for healing",
        "Reunited mother and daughter"
    ],
    "emotional_significance": "high",
    "npcs_involved": ["npc_mother_helena", "npc_daughter_elise", "npc_hunter_informant"],
    "timestamp": "day_5"
})
```

---

### Alternative Completion: Creative Solutions

**Пример: Игрок находит нетрадиционное решение**

**Традиционный путь:**
```
1. Talk to mother → learn daughter missing
2. Investigate forest → find clues
3. Track to bandit camp → fight bandits
4. Rescue daughter → return to mother
```

**Creative player path:**
```
1. Talk to mother → learn daughter missing
2. Go to thieves guild → hire thieves to scout
3. Thieves find bandit camp location
4. Player bribes bandit leader with gold
5. Bandits release daughter peacefully
6. Player escorts daughter back
```

**AI Evaluation:**
```
PROMPT: Did the player achieve the quest goal?

ANALYSIS:
- Daughter safe? YES (released by bandits, escorted by player)
- Mother knows? Will know when player brings daughter
- Violence avoided? YES (bribery instead of combat)
- Creative solution? YES (used faction connections + diplomacy)

VERDICT: Quest completed via alternative method
BONUS: +10 reputation with thieves guild, -100 gold, no casualties

NARRATIVE:
"Вы привели Элизу к дому матери. Хелена выбегает из дома, 
обнимает дочь, рыдая. Она смотрит на вас с благодарностью и изумлением."

AI GM (internal note): Player preferred non-violent solution, 
used resources (gold) and connections (thieves). Remember for future quests.
```

---

### Multi-Stage Quest Example

**Quest: "The Plague Mystery"**

#### Stage 1: RUMOR (player hears about it)

```
AI GM: "В городе шепчутся о странной болезни. Уже пятеро умерли. 
Лекари в растерянности."

Quest State: rumored
Player knows: есть болезнь, люди умирают
Quest not yet formally received
```

#### Stage 2: INVESTIGATION (player decides to investigate)

```
Player: "Я иду к лекарю"

AI GM: "Лекарь встречает вас уставшим взглядом.
— Если вы пришли помочь — я буду благодарен. Эта болезнь... 
я никогда не видел ничего подобного. Жар, галлюцинации, 
затем смерть через три дня. Больные говорят о «тенях в воде».

Он показывает на карту:
— Все заболевшие жили в районе у старого колодца."

Quest State: accepted, investigating
Clues obtained: 
  - symptoms (fever, hallucinations, 3-day death)
  - pattern (all near old well)
  - clue "shadows in water"
```

#### Stage 3: GATHERING EVIDENCE

```
Player actions:
- Осматривает колодец → находит странный мох
- Разговаривает с выжившим → узнаёт, что мох появился недавно
- Идёт в библиотеку → читает о магических грибах
- Консультируется с магом → маг опознаёт "Shadow Spore"

Quest State: evidence_gathered
Player understands: грибок в воде → заражение
```

#### Stage 4: SOLUTION PLANNING

```
AI GM (internal prompt):
Player knows:
- Source: Shadow Spore fungus in well
- Cure: magical purification OR destroy fungus OR new water source

Player can:
A) Ask mage to purify well (costs gold/favor)
B) Destroy well and build new one (costs time/resources)
C) Find natural antidote (requires rare herb)
D) Evacuate district and seal well (fast but cruel)

Quest State: solution_planning
Player has multiple options
```

#### Stage 5: EXECUTION

```
Player chooses: "Я прошу мага очистить колодец"

AI GM: "Маг соглашается, но предупреждает: ритуал займёт два дня, 
и ему нужна защита — споры могут создать опасные галлюцинации."

Sub-quest generated: Protect mage during ritual

Player: "Я охраняю мага"
[Combat/skill checks during ritual]

AI GM: "Вода в колодце светится, затем очищается. 
Маг падает без сил, но улыбается.
— Готово. Вода снова безопасна."

Quest State: near_completion
```

#### Stage 6: VERIFICATION & CLOSURE

```
AI checks world state:
- Well purified? YES
- New infections stopped? YES (simulation check)
- Sick people recovering? YES (after drinking clean water)

Quest State: completed

AI GM: "Через три дня новые случаи болезни прекращаются. 
Заболевшие начинают выздоравливать. Лекарь находит вас:

— Вы спасли весь район. Не знаю, как благодарить...

Весть о вашем подвиге разносится по городу."

Rewards:
- Reputation +30 (city_valencia)
- Relationship with healer: grateful
- Relationship with mage: friendly (+20)
- Gold: 200 (from grateful citizens)
- Unlocked: Healer offers advanced healing services
- Unlocked: Mage willing to teach basic magic
```

---

### Quest State Graph

**Не линейная прогрессия, а граф состояний:**

```
                    ┌──────────────┐
                    │   RUMORED    │ (heard about, not accepted)
                    └──────┬───────┘
                           │
                    ┌──────▼───────┐
                    │   OFFERED    │ (NPC explicitly asks for help)
                    └──────┬───────┘
                           │
              ┌────────────┼────────────┐
              │                         │
       ┌──────▼───────┐         ┌──────▼───────┐
       │   ACCEPTED   │         │   DECLINED   │
       └──────┬───────┘         └──────────────┘
              │
       ┌──────▼───────┐
       │INVESTIGATING │ (gathering clues, talking to NPCs)
       └──────┬───────┘
              │
       ┌──────▼───────┐
       │  IN PROGRESS │ (actively working on solution)
       └──────┬───────┘
              │
       ┌──────┴────────────────────────────────┐
       │                                       │
┌──────▼───────┐                     ┌────────▼────────┐
│NEAR_COMPLETION│                     │    STUCK        │
│(almost solved)│                     │(player needs help)
└──────┬────────┘                     └────────┬────────┘
       │                                       │
       │                              ┌────────▼────────┐
       │                              │  HINT_PROVIDED  │
       │                              └────────┬────────┘
       │                                       │
       └───────────────┬───────────────────────┘
                       │
       ┌───────────────▼────────────────┐
       │                                │
┌──────▼───────┐              ┌─────────▼──────┐
│  COMPLETED   │              │     FAILED     │
│              │              │                │
└──────┬───────┘              └─────────┬──────┘
       │                                │
       │                                │
┌──────▼───────┐              ┌─────────▼──────┐
│   RESOLVED   │              │   CONSEQUENCE  │
│(rewards given)│              │  (world changed)│
└──────────────┘              └────────────────┘

       ┌─────────────────┐
       │   ABANDONED     │ (player ignored for too long)
       └─────────────────┘
```

---

### Memory-Based Tracking

**Вместо boolean flags → Semantic memory**

**Traditional approach:**
```python
quest.daughter_found = True
quest.daughter_safe = True
quest.mother_informed = True
```

**AI-driven approach:**
```python
# Vector DB хранит events
vector_db.add([
    "Player found daughter in bandit camp",
    "Player fought bandits, rescued daughter",
    "Player brought daughter to temple",
    "Player informed mother about daughter's safety"
])

# При проверке completion:
relevant_memories = vector_db.search(
    query="quest missing daughter rescue mother informed",
    filter=f"quest_id == {quest_id}",
    top_k=10
)

# AI анализирует memories и определяет completion
ai_prompt = f"""
Quest: Find missing daughter
Memories: {relevant_memories}

Did the player complete this quest? Evaluate based on:
1. Is daughter found? (search for "found daughter")
2. Is daughter safe? (search for "rescued" or "safe")
3. Is mother informed? (search for "told mother" or "informed")
"""
```

**Преимущество:** AI понимает контекст, а не только флаги.

**Пример:**
```
Memory: "Player told mother that daughter is safe in temple"

AI understands:
- Mother knows (informed)
- Daughter is safe (in temple)
- Quest likely completed

vs Traditional:
flag "mother_informed" = True (no context)
```

---

### Handling Quest Failure

**Квесты могут провалиться — это нормально.**

#### Failure Type 1: Timeout

```json
{
  "quest_id": "quest_missing_daughter_001",
  "time_constraint": "14_days",
  "current_day": 15,
  "status": "failed_timeout"
}
```

**Consequence:**
```
AI GM: "Вы возвращаетесь в трущобы, чтобы проверить Хелену.

Её дом пуст. Соседка говорит:
— Она ушла три дня назад... сказала, что сама пойдёт в лес. 
Мы пытались остановить, но она не слушала...

Вы находите тело Хелены у края леса. Рядом — тело её дочери. 
Они погибли вместе."

Consequences:
- Both NPCs dead (removed from world)
- Player reputation in slums: -20 (failed to help)
- Event logged: "Player failed to save Helena's family"
- Future NPC reactions: "You're the one who ignored Helena..."
```

**Это не game over — просто consequence.**

#### Failure Type 2: NPC Death

```
Игрок спасает дочь, но мать умирает от болезни (случайный event)

AI checks quest:
- Daughter safe? YES
- Mother knows? NO (dead)

Quest state: partially_completed

AI GM: "Вы приводите Элизу домой, но дверь открывает соседка.
— Её мать... умерла вчера от лихорадки. Я так сожалею...

Элиза рыдает."

Consequences:
- Quest technically failed (mother can't be informed)
- But player saved daughter (partial success)
- New quest generated: "Help orphaned Elise"
- Emotional weight: player feels impact
```

#### Failure Type 3: Wrong Approach

```
Player attacks bandit camp loudly
→ Bandits kill hostages before player reaches them
→ Daughter dies

AI evaluation:
- Goal (save daughter): FAILED
- Method (frontal assault): caused failure

Quest state: failed_by_player_action

AI GM: "Вы врываетесь в лагерь. Бандиты в панике — 
один из них перерезает горло заложнице.

Элиза падает. Вы опоздали на секунду."

Consequences:
- Daughter dead
- Mother will never forgive player
- Bandit camp now hostile forever
- Heavy emotional consequence
```

---

### Quest Rewards: Beyond Gold & XP

**Отказ от traditional rewards:**

#### 1. Reputation & Faction Standing

```json
{
  "quest_completed": "quest_missing_daughter_001",
  "rewards": {
    "reputation": {
      "city_valencia": +30,
      "valencia_slums": +50,
      "guards": +10
    },
    "faction_standing": {
      "common_folk": +20,
      "silver_compass": +15
    }
  }
}
```

**Impact:** Future quests, prices, NPC attitudes.

#### 2. Relationship Deepening

```json
{
  "npc_mother_helena": {
    "relationship_before": "stranger",
    "relationship_after": "deeply_grateful",
    "trust": 100,
    "unlocked_interactions": [
      "can_stay_at_her_house",
      "will_help_player_if_needed",
      "introduces_player_to_other_npcs"
    ]
  }
}
```

#### 3. Knowledge & Secrets

```json
{
  "knowledge_gained": [
    "location_of_bandit_camp",
    "weakness_of_bandit_leader",
    "secret_path_through_forest"
  ],
  "secrets_unlocked": [
    "daughter_saw_something_in_camp (potential new quest hook)",
    "bandits_mentioned_mysterious_employer"
  ]
}
```

#### 4. Items (Contextual, not random loot)

```json
{
  "items": [
    {
      "item": "mothers_heirloom_ring",
      "description": "Helena gives you her only valuable possession",
      "mechanical_value": "low (sells for 50 gold)",
      "emotional_value": "high (symbol of gratitude)",
      "special_property": "can_be_sold_back_to_helena_if_player_needs_money (she'll be sad)"
    }
  ]
}
```

#### 5. Unlocked Content

```json
{
  "unlocked": [
    "healer_npc_now_offers_advanced_services",
    "slums_npcs_more_willing_to_talk",
    "guards_turn_blind_eye_to_minor_crimes",
    "new_quest_chain_available (daughter's trauma → therapy quest)"
  ]
}
```

#### 6. Character Development (Belief Evolution)

```json
{
  "player_character": {
    "belief_challenged": "Power demands sacrifice",
    "new_belief_option": "Compassion creates strength",
    "instinct_reinforced": "Protect the innocent",
    "bond_created": "Helena and Elise (NPCs player cares about)"
  }
}
```

#### 7. World State Changes

```json
{
  "world_changes": [
    "bandit_camp_destroyed (no longer threat)",
    "forest_safer_for_travelers (+10 safety)",
    "guards_patrol_forest_more_often",
    "other_npcs_hear_story → reputation spreads"
  ]
}
```

---

### Technical Implementation

#### Quest Generation Pipeline

```python
class QuestGenerator:
    def generate_from_npc_goal(self, npc, goal, player):
        # 1. Determine archetype
        archetype = self.match_archetype(goal.type)
        
        # 2. Snapshot world state
        world_snapshot = self.snapshot_world()
        
        # 3. Generate clues
        clues = self.generate_clues(goal, world_snapshot)
        
        # 4. Define success conditions
        success = self.define_success(archetype, goal)
        
        # 5. Set time constraints
        urgency = self.calculate_urgency(goal.urgency)
        
        # 6. Create quest object
        quest = Quest(
            archetype=archetype,
            questgiver=npc,
            goal=goal.description,
            world_snapshot=world_snapshot,
            clues=clues,
            success_conditions=success,
            time_constraints=urgency
        )
        
        # 7. Store in Graph DB
        self.graph_db.create_quest_node(quest)
        
        # 8. Add to player's quest log (Vector DB)
        self.vector_db.add_quest_to_log(player, quest)
        
        return quest
```

#### Quest Evaluation Service

```python
class QuestEvaluator:
    def __init__(self, llm, vector_db, graph_db):
        self.llm = llm
        self.vector_db = vector_db
        self.graph_db = graph_db
    
    def evaluate_on_action(self, player_action):
        # 1. Find relevant quests
        relevant_quests = self.find_relevant_quests(player_action)
        
        for quest in relevant_quests:
            # 2. Gather context
            context = self.build_evaluation_context(quest, player_action)
            
            # 3. AI evaluation
            result = self.llm.evaluate(
                prompt=self.build_evaluation_prompt(context)
            )
            
            # 4. Update quest state
            if result.goal_achieved:
                self.complete_quest(quest, result)
            elif result.progress_made:
                self.update_quest_state(quest, result.new_state)
            elif result.failure:
                self.fail_quest(quest, result.failure_reason)
    
    def build_evaluation_context(self, quest, player_action):
        return {
            "quest": quest,
            "world_state_initial": quest.world_snapshot,
            "world_state_current": self.graph_db.snapshot(),
            "player_action": player_action,
            "previous_actions": self.vector_db.get_quest_actions(quest.id),
            "relevant_npcs": self.graph_db.get_quest_npcs(quest.id)
        }
    
    def complete_quest(self, quest, evaluation_result):
        # Update Graph DB
        self.graph_db.mark_quest_completed(quest.id)
        
        # Generate rewards
        rewards = self.generate_rewards(quest, evaluation_result)
        
        # Apply consequences
        self.apply_consequences(quest, rewards)
        
        # Log in Vector DB
        self.vector_db.add_memory({
            "type": "quest_completed",
            "quest": quest,
            "method": evaluation_result.completion_method,
            "rewards": rewards
        })
        
        # Generate narrative closure
        narrative = self.llm.generate_closure(quest, evaluation_result)
        
        return narrative
```

#### Quest Tracking Dashboard (for AI context)

```python
class QuestTracker:
    def get_active_quests_summary(self, player):
        """Returns summary for AI context window"""
        active = self.graph_db.get_active_quests(player.id)
        
        summary = []
        for quest in active:
            summary.append({
                "id": quest.id,
                "title": quest.title,
                "questgiver": quest.questgiver.name,
                "stage": quest.current_stage,
                "urgency": quest.urgency_level,
                "days_remaining": quest.calculate_days_remaining(),
                "progress": self.calculate_progress(quest),
                "last_action": self.get_last_relevant_action(quest)
            })
        
        return summary
```

---

### AI GM Context: Quest Awareness

**Каждый turn AI GM получает:**

```python
{
  "active_quests": [
    {
      "id": "quest_missing_daughter_001",
      "stage": "investigating",
      "progress": 60,
      "urgency": "high",
      "days_left": 9,
      "last_action": "talked to hunter, learned bandit location"
    },
    {
      "id": "quest_cure_plague_002",
      "stage": "in_progress",
      "progress": 40,
      "urgency": "critical",
      "days_left": 2,
      "last_action": "found source of plague (fungus in well)"
    }
  ],
  
  "ai_instructions": "Weave these quests into narrative naturally. 
  If player is near relevant location/NPC, mention it subtly. 
  Don't force quest progression, but create opportunities."
}
```

**AI GM использует это для:**
```
Player: "Я иду на рынок"

AI GM (internal): Player has 2 active quests:
- Daughter quest: bandit camp is in forest (not relevant to market)
- Plague quest: needs mage help (mage tower near market)

AI GM: "Вы идёте на рынок. Толпа как обычно шумная, но вы замечаете, 
что многие носят платки на лицах — страх перед болезнью всё ещё силён.

Вдалеке виднеется башня магов. Возможно, стоит навестить их..."

[Subtle hint without forcing]
```