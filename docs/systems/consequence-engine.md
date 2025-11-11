## Consequence Engine: Living World Simulation

### Философия: Мир живёт независимо от игрока

**Традиционные RPG:**
```
Игрок не делает квест → квест ждёт вечно
Игрок покидает город → город "замораживается"
Игрок убивает NPC → мир не реагирует
```

**Living World (наш подход):**
```
Игрок не делает квест → NPC умирает, последствия разворачиваются
Игрок покидает город → город живёт, события происходят
Игрок убивает NPC → цепная реакция (месть, power vacuum, война)
```

**Принцип:** Игрок — не центр вселенной, а участник живого мира.

---

### Архитектура Consequence Engine

```
┌─────────────────────────────────────────────────────┐
│           TRIGGER DETECTION LAYER                   │
│  (что вызывает события?)                            │
│  - Player Actions                                   │
│  - Time Passage                                     │
│  - World Conditions                                 │
│  - NPC Goal States                                  │
│  - Faction Dynamics                                 │
└─────────────────┬───────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────────┐
│           EVENT QUEUE SYSTEM                        │
│  (очередь будущих событий)                          │
│  - Priority Queue (sorted by time)                  │
│  - Dependencies (event A blocks event B)            │
│  - Cancellable Events                               │
└─────────────────┬───────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────────┐
│           CONSEQUENCE PROCESSOR                     │
│  (выполнение события и побочные эффекты)            │
│  - Execute Event                                    │
│  - Calculate Ripple Effects                         │
│  - Schedule Cascading Events                        │
│  - Update World State                               │
└─────────────────┬───────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────────┐
│           WORLD STATE UPDATE                        │
│  (обновление Graph DB + Vector DB)                  │
│  - NPC states change                                │
│  - Faction relationships shift                      │
│  - Location properties update                       │
│  - Quest states evolve                              │
└─────────────────┬───────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────────┐
│           NARRATIVE GENERATION                      │
│  (AI GM описывает последствия игроку)               │
│  - Immediate feedback (if player present)           │
│  - Delayed discovery (if player absent)             │
│  - Rumors & hearsay (distant events)                │
└─────────────────────────────────────────────────────┘
```

---

### Trigger Types: Что запускает события?

#### 1. Time-Based Triggers (временные)

**NPC Aging & Death:**
```json
{
  "trigger_type": "time_based",
  "trigger_id": "npc_aging_king_aldric",
  "schedule": "check_daily",
  "condition": {
    "npc_id": "npc_king_aldric",
    "age": 67,
    "health": "declining",
    "life_expectancy": "70-75 (randomized)"
  },
  "probability_per_day": "calculated_from_age_and_health",
  "consequences_on_trigger": [
    {
      "event": "npc_death",
      "target": "npc_king_aldric",
      "cascading_events": [
        "royal_funeral",
        "succession_crisis_check",
        "mourning_period",
        "coronation_of_heir"
      ]
    }
  ]
}
```

**Пример:**
```
Day 45: King Aldric's health declines (random event)
Day 50: Health critical, bedridden
Day 52: King dies (triggered by health + age + randomness)

→ Cascade:
  - Funeral event scheduled (Day 55)
  - Prince Edric becomes King (Day 56)
  - Coronation ceremony (Day 60)
  - New policies announced (Day 65)
  - Faction reactions to new king (Day 66+)
```

**World Events (seasonal, cyclical):**
```json
{
  "trigger_type": "time_based",
  "trigger_id": "seasonal_harvest",
  "schedule": "autumn_each_year",
  "consequences": [
    {
      "event": "harvest_festival",
      "location": "all_farming_regions",
      "effects": {
        "food_supply": "+50%",
        "prices": "-20%",
        "npc_mood": "+10 (celebration)"
      }
    }
  ]
}
```

---

#### 2. Condition-Based Triggers (пороговые)

**Faction Tension → War:**
```json
{
  "trigger_type": "condition_based",
  "trigger_id": "faction_war_threshold",
  "monitored_property": "faction_relationship",
  "factions": ["merchants_guild", "thieves_guild"],
  "condition": "tension_level >= 80",
  "consequences_on_trigger": [
    {
      "event": "war_declaration",
      "initiator": "faction_with_higher_power",
      "cascading_events": [
        "trade_disruption",
        "increased_guard_patrols",
        "civilians_choose_sides",
        "black_market_boom",
        "player_forced_to_pick_side_if_neutral"
      ]
    }
  ]
}
```

**Quest Timeout:**
```json
{
  "trigger_type": "condition_based",
  "trigger_id": "quest_deadline_exceeded",
  "monitored_property": "quest_time_remaining",
  "quest_id": "quest_missing_daughter_001",
  "condition": "days_since_received > deadline",
  "consequences_on_trigger": [
    {
      "event": "quest_failure",
      "narrative": "Mother went to search for daughter herself, both died",
      "world_changes": [
        "npc_mother_helena: alive = false",
        "npc_daughter_elise: alive = false",
        "player_reputation_slums: -30",
        "new_event: funeral_for_helena_and_daughter"
      ]
    }
  ]
}
```

**Plague Spread:**
```json
{
  "trigger_type": "condition_based",
  "trigger_id": "plague_escalation",
  "monitored_property": "infected_population",
  "location": "city_valencia",
  "thresholds": [
    {
      "condition": "infected > 5%",
      "consequence": "quarantine_district"
    },
    {
      "condition": "infected > 15%",
      "consequence": "city_wide_quarantine"
    },
    {
      "condition": "infected > 40%",
      "consequence": "mass_death_collapse"
    }
  ]
}
```

---

#### 3. Action-Based Triggers (реакции на действия игрока)

**Player Kills Important NPC:**
```json
{
  "trigger_type": "action_based",
  "trigger_id": "player_kills_npc",
  "action": "player_killed",
  "target": "npc_merchant_oscar",
  "immediate_consequences": [
    {
      "event": "witnesses_react",
      "if_public": [
        "guards_attack_player",
        "reputation_city: -100",
        "wanted_status: true"
      ],
      "if_private": [
        "body_discovered_later",
        "investigation_begins"
      ]
    }
  ],
  "delayed_consequences": [
    {
      "event": "family_seeks_revenge",
      "delay": "3-7 days",
      "actors": "npc_merchant_oscar.family (generate if not exists)",
      "actions": ["hire_assassin", "post_bounty", "curse_player"]
    },
    {
      "event": "economic_impact",
      "delay": "1 day",
      "effects": {
        "merchant_district": "shop_closed",
        "rare_goods_availability": "-30%",
        "prices": "+15%"
      }
    },
    {
      "event": "power_vacuum",
      "delay": "5 days",
      "consequence": "rival_merchant_takes_over OR thieves_loot_shop"
    }
  ]
}
```

**Player Helps NPC:**
```json
{
  "trigger_type": "action_based",
  "trigger_id": "player_helps_beggar",
  "action": "player_gave_money",
  "target": "npc_beggar_tom",
  "amount": "100 gold",
  "consequences": [
    {
      "event": "npc_life_improvement",
      "delay": "10 days",
      "narrative": "Beggar used money to start small business",
      "world_changes": [
        "npc_beggar_tom: status = 'small_merchant'",
        "new_shop: 'Tom's Trinkets' (opens in market)",
        "npc_beggar_tom: relationship_with_player = 'grateful'",
        "player_can_get_discounts: true"
      ]
    }
  ]
}
```

**Player Steals from Faction:**
```json
{
  "trigger_type": "action_based",
  "trigger_id": "player_steals_from_guild",
  "action": "player_stole_item",
  "target_faction": "merchants_guild",
  "item_value": 500,
  "detection_chance": "rolled based on stealth skill",
  "if_detected": [
    {
      "event": "faction_reputation_loss",
      "reputation_change": -50
    },
    {
      "event": "bounty_posted",
      "bounty_amount": "item_value * 2"
    },
    {
      "event": "guild_investigation",
      "can_lead_to": "player_identified OR player_escapes"
    }
  ],
  "if_not_detected": [
    {
      "event": "guild_suspects_insider",
      "consequence": "internal_investigation (affects other NPCs)"
    }
  ]
}
```

---

#### 4. NPC Goal-Based Triggers (автономное поведение NPC)

**NPC Pursuing Goal Independently:**
```json
{
  "trigger_type": "npc_goal",
  "npc_id": "npc_blacksmith_torin",
  "goal": {
    "type": "revenge",
    "target": "bandit_leader_who_killed_son",
    "urgency": "high"
  },
  "autonomous_progress": {
    "day_1": "gathers_information",
    "day_5": "hires_mercenaries (if_has_money) OR seeks_help (if_poor)",
    "day_10": "tracks_bandits_to_hideout",
    "day_12": "attacks_bandit_camp (rolls for success)"
  },
  "possible_outcomes": [
    {
      "outcome": "success",
      "probability": 30,
      "consequence": "blacksmith_kills_bandit_leader, returns, becomes_darker_person"
    },
    {
      "outcome": "partial_success",
      "probability": 20,
      "consequence": "blacksmith_wounded, bandit_leader_escapes, vendetta_continues"
    },
    {
      "outcome": "failure",
      "probability": 50,
      "consequence": "blacksmith_dies, shop_closes, son_unavenged, player_finds_out_later"
    }
  ],
  "player_can_intervene": true,
  "intervention_changes_probability": "dramatically"
}
```

**Пример независимого развития:**
```
Player focused on main quest, ignores blacksmith Torin's request for help

Day 1: Torin asks player to help avenge son → Player declines
Day 3: Torin drinks heavily in tavern, muttering about revenge
Day 7: Torin sells valuable items to hire mercenaries
Day 10: Torin and mercenaries leave city (player might notice if in area)
Day 12: [Simulation roll: 45/100 → Failure]
Day 13: Rumor spreads: "Blacksmith found dead near bandit camp"
Day 14: Player returns to city → finds shop closed, funeral notice
Day 15: New blacksmith (lower quality) takes over shop

Consequence:
- Lost access to Torin's master-level crafting
- Guilt (if player cared about Torin)
- New quest: Torin's apprentice asks player to finish revenge
- World feels alive (NPC acted independently)
```

---

#### 5. Cascading Triggers (событие → цепная реакция)

**War Cascade:**
```json
{
  "trigger_type": "cascading",
  "initial_event": "war_declared",
  "factions": ["kingdom_valencia", "orc_clans"],
  "cascade_chain": [
    {
      "stage": 1,
      "event": "mobilization",
      "delay": "immediate",
      "effects": [
        "conscription_begins",
        "young_men_drafted",
        "families_separated",
        "npc_warriors_leave_city"
      ]
    },
    {
      "stage": 2,
      "event": "trade_disruption",
      "delay": "3 days",
      "effects": [
        "trade_routes_unsafe",
        "caravans_stop",
        "prices_increase: +40%",
        "shortages: food, metal, medicine"
      ]
    },
    {
      "stage": 3,
      "event": "refugee_crisis",
      "delay": "7 days",
      "effects": [
        "refugees_flood_into_city",
        "slums_overcrowded",
        "disease_risk_increases",
        "crime_rate_up: +30%"
      ]
    },
    {
      "stage": 4,
      "event": "battles",
      "delay": "10-30 days (multiple)",
      "outcomes": [
        "kingdom_victory → orc_territory_lost",
        "orc_victory → kingdom_territory_lost",
        "stalemate → prolonged_war"
      ]
    },
    {
      "stage": 5,
      "event": "war_exhaustion",
      "delay": "60+ days",
      "effects": [
        "economy_collapse",
        "famine",
        "plague_outbreaks",
        "desertion_increases",
        "peace_negotiations_start"
      ]
    }
  ],
  "player_influence_points": [
    "can_prevent_war (diplomacy before stage 1)",
    "can_protect_trade_routes (stage 2)",
    "can_help_refugees (stage 3)",
    "can_fight_in_battles (stage 4)",
    "can_broker_peace (stage 5)"
  ]
}
```

**Plague Cascade:**
```json
{
  "trigger_type": "cascading",
  "initial_event": "plague_outbreak",
  "location": "city_valencia",
  "cascade_chain": [
    {
      "stage": "initial",
      "day": 1,
      "infected": "0.5%",
      "public_awareness": "low",
      "effects": ["isolated_deaths", "healers_puzzled"]
    },
    {
      "stage": "spread",
      "day": 5,
      "infected": "5%",
      "public_awareness": "medium",
      "effects": [
        "panic_begins",
        "rich_flee_city",
        "quarantine_poor_district",
        "prices_medicine: +200%"
      ]
    },
    {
      "stage": "crisis",
      "day": 10,
      "infected": "15%",
      "public_awareness": "high",
      "effects": [
        "mass_graves",
        "city_gates_closed",
        "martial_law",
        "economy_halts",
        "desperation_sets_in"
      ]
    },
    {
      "stage": "collapse",
      "day": 20,
      "infected": "40%",
      "public_awareness": "terror",
      "effects": [
        "government_breaks_down",
        "looting",
        "cannibalism_rumors",
        "city_becomes_ghost_town"
      ]
    }
  ],
  "intervention_points": [
    {
      "stage": "initial",
      "player_can": "investigate_source (easy to solve)",
      "time_to_solve": "3-5 days"
    },
    {
      "stage": "spread",
      "player_can": "find_cure OR quarantine_source (medium difficulty)",
      "time_to_solve": "7-10 days"
    },
    {
      "stage": "crisis",
      "player_can": "mass_cure_effort (hard, expensive)",
      "time_to_solve": "15+ days"
    },
    {
      "stage": "collapse",
      "player_can": "nothing (too late, city doomed)",
      "permanent_consequence": "city_valencia marked as 'fallen'"
    }
  ]
}
```

---

### Event Queue System

**Структура Event Queue:**

```python
class EventQueue:
    def __init__(self):
        # Priority queue sorted by scheduled_time
        self.queue = PriorityQueue()
        self.event_dependencies = {}  # event_id -> [dependency_ids]
        
    def schedule_event(self, event, scheduled_time, dependencies=None):
        """
        Schedule an event for future execution
        
        Args:
            event: Event object
            scheduled_time: in-game timestamp
            dependencies: list of event_ids that must complete first
        """
        event_entry = {
            "id": event.id,
            "event": event,
            "scheduled_time": scheduled_time,
            "status": "pending",
            "dependencies": dependencies or [],
            "cancellable": event.cancellable
        }
        
        self.queue.put((scheduled_time, event_entry))
        
        if dependencies:
            self.event_dependencies[event.id] = dependencies
    
    def process_events(self, current_time):
        """
        Execute all events scheduled for current_time or earlier
        """
        executed_events = []
        
        while not self.queue.empty():
            scheduled_time, event_entry = self.queue.peek()
            
            # Check if event time has come
            if scheduled_time > current_time:
                break
            
            # Check dependencies
            if self.has_unmet_dependencies(event_entry):
                # Reschedule for later
                self.queue.get()
                self.queue.put((current_time + 1, event_entry))
                continue
            
            # Execute event
            self.queue.get()
            result = self.execute_event(event_entry["event"])
            executed_events.append(result)
            
            # Schedule cascading events
            for cascade in result.cascading_events:
                self.schedule_event(
                    event=cascade.event,
                    scheduled_time=current_time + cascade.delay,
                    dependencies=cascade.dependencies
                )
        
        return executed_events
```

**Event Structure:**

```json
{
  "event_id": "event_king_death_001",
  "event_type": "npc_death",
  "scheduled_time": "day_52_hour_14",
  "status": "pending",
  "cancellable": false,
  
  "target": {
    "type": "npc",
    "id": "npc_king_aldric"
  },
  
  "trigger": {
    "type": "time_based",
    "reason": "old_age_and_illness"
  },
  
  "immediate_effects": [
    {
      "action": "set_npc_status",
      "npc_id": "npc_king_aldric",
      "status": "dead",
      "death_reason": "natural_causes"
    },
    {
      "action": "notify_related_npcs",
      "npcs": ["queen", "prince", "court_members"],
      "emotional_state": "grieving"
    }
  ],
  
  "cascading_events": [
    {
      "event_id": "event_royal_funeral_001",
      "delay": 3,
      "dependencies": []
    },
    {
      "event_id": "event_succession_001",
      "delay": 5,
      "dependencies": ["event_royal_funeral_001"]
    },
    {
      "event_id": "event_coronation_001",
      "delay": 10,
      "dependencies": ["event_succession_001"]
    }
  ],
  
  "world_state_changes": [
    {
      "property": "kingdom_valencia.ruler",
      "old_value": "npc_king_aldric",
      "new_value": "npc_prince_edric"
    },
    {
      "property": "kingdom_valencia.stability",
      "change": -10,
      "reason": "leadership_transition"
    }
  ],
  
  "narrative_generation": {
    "if_player_present": "generate_dramatic_death_scene",
    "if_player_in_city": "player_hears_bells_and_announcement",
    "if_player_absent": "player_learns_via_rumors_when_returns"
  }
}
```

---

### Consequence Severity Tiers

#### Tier 1: MINOR (локальные, обратимые)

**Примеры:**
- NPC mood changes
- Small reputation shifts (-5 to +5)
- Price fluctuations (±10%)
- Weather changes
- Rumors spread

**Механика:**
```json
{
  "severity": "minor",
  "reversible": true,
  "scope": "individual_npc OR small_location",
  "duration": "temporary (hours to days)",
  "player_impact": "minimal",
  
  "example": {
    "event": "player_insults_shopkeeper",
    "consequence": "shopkeeper_refuses_service_for_1_day",
    "can_fix": "apologize OR wait OR bribe"
  }
}
```

---

#### Tier 2: MAJOR (значительные, частично обратимые)

**Примеры:**
- NPC leaves city
- Shop closes (temporarily)
- Quest fails
- Moderate reputation loss (-30)
- Faction relationship damaged

**Механика:**
```json
{
  "severity": "major",
  "reversible": "partially",
  "scope": "multiple_npcs OR district",
  "duration": "medium-term (weeks)",
  "player_impact": "significant",
  
  "example": {
    "event": "player_fails_quest_save_daughter",
    "consequence": [
      "mother_dies_of_grief",
      "daughter_orphaned",
      "reputation_slums: -30",
      "new_quest_available: help_orphan"
    ],
    "can_fix": "can't revive mother, but can help daughter"
  }
}
```

---

#### Tier 3: CRITICAL (масштабные, необратимые)

**Примеры:**
- Important NPC dies (permanent)
- War starts
- City district destroyed
- Faction collapse
- Major quest lines locked

**Механика:**
```json
{
  "severity": "critical",
  "reversible": false,
  "scope": "city OR region",
  "duration": "permanent OR very long-term",
  "player_impact": "major gameplay changes",
  
  "example": {
    "event": "player_assassinates_king",
    "consequence": [
      "king_dead (permanent)",
      "civil_war_begins",
      "player_wanted_by_kingdom",
      "entire_region_becomes_hostile",
      "major_questlines_locked",
      "new_questlines_opened (rebellion)"
    ],
    "can_fix": "cannot undo, but can choose sides in war"
  }
}
```

---

#### Tier 4: CATASTROPHIC (world-changing, permanent)

**Примеры:**
- City completely destroyed
- Entire faction wiped out
- Player character permadeath (optional mode)
- Region becomes uninhabitable
- Major lore consequences

**Механика:**
```json
{
  "severity": "catastrophic",
  "reversible": false,
  "scope": "multiple_regions OR world",
  "duration": "permanent",
  "player_impact": "game-altering",
  
  "example": {
    "event": "plague_not_stopped_city_collapses",
    "consequence": [
      "city_valencia: status = 'fallen'",
      "all_npcs_in_city: dead OR fled",
      "location_inaccessible: true",
      "entire_economy_shifted (no major trade hub)",
      "refugee_crisis_spreads_to_other_cities",
      "world_map_updated (city_ruins)"
    ],
    "narrative_weight": "player_lives_with_failure",
    "can_fix": "never (permanent scar on world)"
  }
}
```

---

### Time Management: Simulation vs Real-Time

**Hybrid approach:**

#### When Player Active (in-game turn):
```
Player takes action → Immediate consequences trigger
→ Event queue processes scheduled events for current in-game time
→ World state updates
→ AI GM narrates
```

#### When Player Inactive (between sessions):
```
Option 1: Time frozen (simple)
- No events progress
- World waits for player

Option 2: Background simulation (complex, recommended)
- Critical events still happen
- NPC goals progress slowly
- Player learns about changes when returns

Example:
Player logs out for 3 real days
→ In-game time passes: 3 days
→ Background simulation:
  - King's health deteriorates
  - Blacksmith's revenge quest progresses
  - Faction tension increases
  - Some minor events resolve
→ Player logs back in:
  AI GM: "Three days have passed. You hear troubling news..."
```

#### Time Scale Control:
```python
class TimeManager:
    def __init__(self):
        self.current_time = 0  # in-game days
        self.time_scale = "flexible"
        
    def advance_time(self, player_action):
        """
        Different actions take different time
        """
        time_costs = {
            "dialogue": 0.1,  # ~2 hours
            "short_travel": 0.5,  # half day
            "long_travel": 3.0,  # 3 days
            "rest": 0.5,  # sleep
            "crafting": 1.0,  # full day
            "wait": "player_specified"
        }
        
        time_passed = time_costs.get(player_action.type, 0)
        self.current_time += time_passed
        
        # Process events scheduled for this time
        self.event_queue.process_events(self.current_time)
```

---

### NPC Autonomous Behavior

**NPC Goal Simulation:**

```python
class NPCGoalSimulator:
    def simulate_npc_progress(self, npc, goal, days_passed):
        """
        Simulate NPC working towards goal independently
        """
        # Calculate success probability
        success_chance = self.calculate_success_chance(npc, goal)
        
        # Progress check every few days
        if days_passed % goal.check_interval == 0:
            roll = random.random()
            
            if roll < success_chance:
                # NPC succeeds at goal
                outcome = self.generate_success_outcome(npc, goal)
                self.apply_outcome(outcome)
                self.event_queue.schedule_event(
                    event=Event(
                        type="npc_goal_achieved",
                        npc=npc,
                        goal=goal,
                        outcome=outcome
                    ),
                    scheduled_time=self.current_time
                )
            elif roll > (1 - goal.failure_threshold):
                # NPC fails at goal
                outcome = self.generate_failure_outcome(npc, goal)
                self.apply_outcome(outcome)
            else:
                # Still in progress
                self.update_goal_state(npc, goal, "progressing")
    
    def calculate_success_chance(self, npc, goal):
        """
        Factor in NPC abilities, resources, opposition
        """
        base_chance = 0.3
        
        # NPC competence
        if npc.tier == "major":
            base_chance += 0.2
        
        # Resources
        if npc.wealth > goal.cost:
            base_chance += 0.2
        
        # Allies
        ally_bonus = len(npc.allies) * 0.05
        base_chance += ally_bonus
        
        # Opposition
        if goal.has_opposition:
            base_chance -= 0.3
        
        return max(0.1, min(0.9, base_chance))
```

**Пример: Blacksmith's Revenge**

```
Initial state:
- Blacksmith Torin: goal = "avenge son's death"
- Resources: 200 gold
- Allies: 2 friends
- Opposition: bandit camp (10 bandits)
- Success chance: 30%

Day 1: Player declines to help
→ Torin begins planning

Day 3: Torin sells heirloom sword (+300 gold)
→ Success chance: 40% (more resources)

Day 5: Torin hires 2 mercenaries (-400 gold)
→ Success chance: 55% (more allies)

Day 8: Torin and mercenaries scout bandit camp
→ Discovers camp has 15 bandits (not 10)
→ Success chance drops to: 35%

Day 10: Torin attacks camp
→ Roll: 0.52 (vs 0.35)
→ FAILURE

Outcome generated:
- Torin dies in battle
- 1 mercenary escapes, spreads tale
- Bandits remain, emboldened
- Shop closes
- Quest generated: Torin's apprentice seeks hero to finish job

Player discovers:
AI GM: "You return to the city and notice Torin's smithy is dark. 
A neighbor tells you grimly: 'He went after those bandits... 
didn't come back. Found his body three days ago.'"
```

---

### Faction Dynamics Simulation

**Faction Resource Model:**

```json
{
  "faction_id": "merchants_guild",
  "resources": {
    "wealth": 50000,
    "influence": 70,
    "military_power": 20,
    "member_count": 150,
    "morale": 60
  },
  "income_per_day": 500,
  "expenses_per_day": 300,
  "relationships": {
    "thieves_guild": -40,
    "royal_court": 60,
    "common_folk": 30
  },
  "goals": [
    {
      "type": "economic",
      "description": "Establish trade monopoly",
      "progress": 45
    },
    {
      "type": "political",
      "description": "Get representative in royal council",
      "progress": 20
    }
  ]
}
```

**Faction Interaction Simulation:**

```python
class FactionSimulator:
    def simulate_faction_dynamics(self, days_passed):
        """
        Simulate faction relationships and conflicts
        """
        for faction_a in self.factions:
            for faction_b in self.factions:
                if faction_a == faction_b:
                    continue
                
                # Calculate tension
                tension = self.calculate_tension(faction_a, faction_b)
                
                # Check for conflict threshold
                if tension > 80:
                    self.trigger_conflict(faction_a, faction_b)
                
                # Check for alliance opportunity
                if tension < -50 and self.mutual_interests(faction_a, faction_b):
                    self.propose_alliance(faction_a, faction_b)
                
                # Economic interaction
                if faction_a.type == "economic" and faction_b.type == "economic":
                    self.simulate_trade_competition(faction_a, faction_b)
    
    def trigger_conflict(self, faction_a, faction_b):
        """
        Initiate faction conflict event
        """
        conflict_type = self.determine_conflict_type(faction_a, faction_b)
        
        if conflict_type == "economic_war":
            self.event_queue.schedule_event(
                event=Event(
                    type="trade_war",
                    factions=[faction_a, faction_b],
                    effects=[
                        "prices_increase",
                        "shortages",
                        "both_factions_lose_wealth"
                    ]
                ),
                scheduled_time=self.current_time
            )
        elif conflict_type == "open_warfare":
            self.event_queue.schedule_event(
                event=Event(
                    type="faction_war",
                    factions=[faction_a, faction_b],
                    cascading_events=[
                        "battles",
                        "civilian_casualties",
                        "city_disruption",
                        "player_must_choose_side"
                    ]
                ),
                scheduled_time=self.current_time
            )
```

---

### Player Awareness: Visible vs Hidden Consequences

**Visibility Layers:**

#### 1. IMMEDIATE (игрок видит сразу)
```
Player kills NPC in public
→ Guards attack immediately
→ AI GM: "The guards draw their swords!"

Visibility: 100%
Player knows consequence instantly
```

#### 2. DELAYED VISIBLE (игрок узнает позже)
```
Player kills NPC in private
→ Body discovered 2 days later
→ Investigation begins
→ AI GM (2 days later): "Wanted posters with your description appear"

Visibility: High (but delayed)
Player eventually learns
```

#### 3. RUMORED (игрок слышит слухи)
```
Player ignores quest in distant village
→ Village suffers consequence
→ Player in different city hears:
  AI GM: "A merchant mentions a village that was raided last week. 
  'Shame no one helped them,' he mutters."

Visibility: Medium (vague)
Player suspects, but not certain
```

#### 4. HIDDEN (игрок может не узнать)
```
Player steals item, not detected
→ Shop owner suspects employee
→ Employee fired
→ Employee becomes homeless
→ Player never learns (unless investigates)

Visibility: 0-20%
Consequence exists, but player unaware
```

**Discovery Mechanics:**

```python
class ConsequenceDiscovery:
    def reveal_consequence_to_player(self, consequence, player_location):
        """
        Determine how/when player learns about consequence
        """
        visibility = consequence.visibility_level
        distance = self.calculate_distance(consequence.location, player_location)
        
        if visibility == "immediate":
            return self.generate_immediate_narrative(consequence)
        
        elif visibility == "delayed":
            delay = consequence.discovery_delay
            self.event_queue.schedule_event(
                event=Event(
                    type="player_discovers_consequence",
                    consequence=consequence,
                    method="direct_observation"
                ),
                scheduled_time=self.current_time + delay
            )
        
        elif visibility == "rumored":
            if distance < 50:  # nearby
                # High chance of hearing rumor
                if random.random() < 0.7:
                    return self.generate_rumor_narrative(consequence)
            else:
                # Low chance
                if random.random() < 0.2:
                    return self.generate_distant_rumor(consequence)
        
        else:  # hidden
            # Player must actively investigate
            if player_asks_about_consequence:
                return self.reveal_if_connected(consequence, player_inquiry)
```

---

### Consequence Examples: Full Chains

#### Example 1: Ignored Quest → Cascading Tragedy

**Initial State:**
```
Quest: "Save missing daughter"
NPC: Mother Helena (desperate)
Timeline: 14 days to find daughter
```

**Timeline if ignored:**

```
Day 1: Quest offered, player declines
→ No immediate consequence

Day 3: Mother grows more desperate
→ Stops eating, obsesses over daughter
→ Visible: Mother NPC looks haggard if player visits

Day 5: Mother decides to search herself
→ Sells belongings to hire guide
→ Visible: Mother's house emptier, neighbors gossip

Day 7: Mother enters forest (dangerous)
→ Unprepared, no combat skills
→ Hidden: Player doesn't know unless in city

Day 9: Mother encounters bandits
→ Simulation roll: 85% failure chance
→ Roll: 0.67 → Mother captured

Day 10: Bandits discover mother has no money
→ Decide she's useless
→ Mother and daughter both killed

Day 11: Bodies found by hunter
→ Event: Hunter reports to city guard

Day 12: Funeral held in slums
→ Visible if player in city:
  AI GM: "You see a somber procession. 
  Two simple coffins. Someone whispers, 
  'That woman who was looking for her daughter... 
  found them both dead.'"

Day 13+: Permanent consequences
→ Mother NPC: deleted from world
→ Daughter NPC: deleted from world
→ Slum NPCs remember: "Player was asked to help, refused"
→ Reputation: -30 (slums)
→ Emotional weight: Living world feels real

Future impact:
→ Slum NPCs less likely to trust player
→ Potential quest: Neighbor blames player, becomes antagonist
→ Missed opportunity: Mother had unique knowledge that's now lost
```

---

#### Example 2: Player Kills Merchant → Economic Cascade

**Action:**
```
Player assassinates wealthy merchant Oscar (night, private)
```

**Cascade:**

```
IMMEDIATE (same turn):
→ Body falls, blood pools
→ AI GM: "Oscar slumps to the floor, lifeless. The room is silent."
→ Graph DB: npc_merchant_oscar.alive = false

DAY 1 (morning):
→ Servant discovers body
→ Guards called
→ Investigation begins
→ Event: "murder_investigation_001" created

DAY 2:
→ Shop closed (sign: "Closed due to tragedy")
→ Oscar's rare imports no longer available
→ Prices of similar goods: +25%
→ Event: "economic_impact_oscar_death"

DAY 3:
→ Guards interview witnesses
→ If player was seen near area: suspicion +30%
→ If player was stealthy: no suspicion

DAY 5:
→ Oscar's family arrives
→ Wealthy brother takes over shop
→ Brother hires private investigators
→ Event: "private_bounty_posted" (if evidence points to murder)

DAY 7:
→ Funeral held
→ Brother vows revenge
→ Hires assassins guild
→ Event: "assassins_hunt_player" (if identified)

DAY 10:
→ Power vacuum in merchant district
→ Rival merchant (NPC_Lucia) expands territory
→ New shop opens in Oscar's old location
→ Economic balance shifts

DAY 15:
→ If player identified: Assassins attempt hit
→ If player not identified: Investigation goes cold

PERMANENT:
→ Oscar's unique items never available again
→ Oscar's questline (if existed) locked forever
→ Family becomes potential antagonists
→ Economic landscape changed
→ Player's hidden action has visible ripples
```

---

#### Example 3: Plague Not Stopped → City Collapse

**Scenario:** Player ignores plague quest

```
DAY 1: Plague discovered (5 deaths)
→ Quest available: "Investigate mysterious illness"
→ Player ignores

DAY 5: Spread accelerates (50 infected, 15 dead)
→ Healers overwhelmed
→ Rich citizens flee city
→ Prices: Medicine +200%, Food +40%

DAY 10: Crisis point (500 infected, 150 dead)
→ Quarantine of poor district
→ City gates closed
→ Martial law declared
→ Economy halts (shops close)

DAY 15: Breakdown (2000 infected, 600 dead)
→ Guards desert posts
→ Looting begins
→ Mass graves dug
→ Government collapses

DAY 20: Collapse (5000 infected, 2000 dead)
→ City declared "fallen"
→ Survivors flee
→ Kingdom quarantines entire city
→ Event: "city_valencia_abandoned"

DAY 30: Aftermath
→ City becomes ruins
→ Only undead/monsters inhabit
→ Trade routes reroute (economic impact on region)
→ Refugee crisis in neighboring cities
→ Player's failure is permanent scar on world

If player returns:
AI GM: "You approach Valencia. The gates hang open, broken. 
No guards stand watch. The stench of death fills the air. 
The city is silent... a tomb."

Consequences:
→ Entire city's NPCs: dead or fled (hundreds)
→ All Valencia quests: impossible
→ Major trade hub lost (regional economy damaged)
→ Player reputation: "The one who let Valencia fall"
→ New content: Ruins exploration, survivor guilt quests
→ Permanent world change (can never be undone)
```

---

### Technical Implementation: Consequence Processor

```python
class ConsequenceEngine:
    def __init__(self, graph_db, vector_db, event_queue, llm):
        self.graph_db = graph_db
        self.vector_db = vector_db
        self.event_queue = event_queue
        self.llm = llm
        self.time_manager = TimeManager()
    
    def process_player_action(self, action):
        """
        Main entry point: analyze action and trigger consequences
        """
        # 1. Immediate consequences
        immediate = self.evaluate_immediate_consequences(action)
        for consequence in immediate:
            self.apply_consequence(consequence)
        
        # 2. Schedule delayed consequences
        delayed = self.evaluate_delayed_consequences(action)
        for consequence in delayed:
            self.event_queue.schedule_event(
                event=consequence.event,
                scheduled_time=self.time_manager.current_time + consequence.delay
            )
        
        # 3. Check cascading triggers
        cascades = self.check_cascade_triggers(action)
        for cascade in cascades:
            self.initiate_cascade(cascade)
        
        # 4. Update world state
        self.update_world_state(action, immediate)
        
        # 5. Log in memory
        self.vector_db.add_memory({
            "action": action,
            "consequences": immediate + delayed,
            "timestamp": self.time_manager.current_time
        })
        
        return self.generate_narrative_response(action, immediate)
    
    def evaluate_immediate_consequences(self, action):
        """
        Use LLM to evaluate what happens immediately
        """
        prompt = f"""
        PLAYER ACTION: {action.description}
        CONTEXT: {self.get_relevant_context(action)}
        
        Evaluate immediate consequences:
        1. Who is affected?
        2. How do they react?
        3. What changes in world state?
        4. Severity tier? (minor/major/critical/catastrophic)
        
        Output: JSON list of consequences
        """
        
        response = self.llm.generate(prompt)
        return self.parse_consequences(response)
    
    def initiate_cascade(self, cascade):
        """
        Start a multi-stage cascade of events
        """
        for stage in cascade.stages:
            self.event_queue.schedule_event(
                event=stage.event,
                scheduled_time=self.time_manager.current_time + stage.delay,
                dependencies=stage.dependencies
            )
    
    def apply_consequence(self, consequence):
        """
        Execute a consequence: update DB, create events, etc.
        """
        if consequence.type == "npc_death":
            self.graph_db.update_npc_status(
                npc_id=consequence.target,
                alive=False,
                death_reason=consequence.reason
            )
            # Schedule funeral
            self.event_queue.schedule_event(
                event=Event(type="funeral", npc=consequence.target),
                scheduled_time=self.time_manager.current_time + 3
            )
        
        elif consequence.type == "reputation_change":
            self.graph_db.update_reputation(
                player=consequence.player,
                faction=consequence.faction,
                change=consequence.amount
            )
        
        elif consequence.type == "economy_shift":
            self.graph_db.update_prices(
                location=consequence.location,
                item_category=consequence.category,
                multiplier=consequence.price_change
            )
        
        # ... more consequence types
```

---

### AI GM Integration: Narrating Consequences

**Narrative Generation:**

```python
class ConsequenceNarrator:
    def generate_consequence_narrative(self, consequence, player_context):
        """
        AI GM describes consequence to player
        """
        visibility = consequence.visibility_level
        
        if visibility == "immediate":
            prompt = f"""
            Generate dramatic narrative for immediate consequence:
            
            Player action: {consequence.trigger_action}
            Consequence: {consequence.description}
            Affected NPCs: {consequence.affected_npcs}
            Location: {consequence.location}
            
            Style: Show, don't tell. Be vivid and immersive.
            Length: 2-4 sentences.
            """
        
        elif visibility == "rumored":
            prompt = f"""
            Generate rumor about distant consequence:
            
            Event: {consequence.description}
            Distance: {consequence.distance_from_player} km
            Source: {consequence.rumor_source} (tavern talk, merchant, etc.)
            
            Style: Hearsay, uncertain, second-hand information
            Length: 1-2 sentences
            """
        
        elif visibility == "hidden":
            # Player doesn't learn about this
            return None
        
        narrative = self.llm.generate(prompt)
        return narrative
```

**Example outputs:**

```
IMMEDIATE:
Player kills merchant in public
→ AI GM: "Oscar's eyes widen in shock as your blade pierces his chest. 
He stumbles back, blood spreading across his fine silks. 
The crowd screams. Guards shout, drawing weapons. 
You have seconds before they reach you."

DELAYED:
Player fails quest, returns 10 days later
→ AI GM: "You enter the slums. The usual bustle is subdued. 
A funeral procession passes—two simple pine coffins. 
An old woman spits at your feet. 'That's the one Helena asked for help. 
Too busy to save a mother and child.'"

RUMORED:
War breaks out in distant region
→ AI GM: "The innkeeper shakes his head. 'Heard the orcs invaded 
the northern valleys. Bad business. Trade's gonna suffer.'"

HIDDEN:
Player steals, not detected, NPC consequence
→ (Player never learns: Shop owner fires innocent employee)
→ Later, if player investigates:
  AI GM: "You see the former employee begging on streets. 
  He mutters, 'Lost my job over some stolen goods. 
  I didn't take them, but the boss didn't believe me...'"
```