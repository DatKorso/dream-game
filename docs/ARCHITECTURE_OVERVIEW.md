# Dream Game — Architecture Overview

## Table of Contents

1. [System Architecture](#system-architecture)
2. [Core Components](#core-components)
3. [Data Flow](#data-flow)
4. [Integration Points](#integration-points)
5. [Failure Modes & Mitigation](#failure-modes--mitigation)
6. [Technology Stack](#technology-stack)

---

## System Architecture

### High-Level Component Diagram

```mermaid
graph TB
    accTitle: Dream Game System Architecture
    accDescr: High-level component diagram showing major system components and their relationships

    Player[Player/Frontend] -->|Actions| GM[AI Game Master]
    
    GM -->|Query Context| VectorDB[(Vector DB<br/>Semantic Memory)]
    GM -->|Query State| GraphDB[(Graph DB<br/>World State)]
    GM -->|Generate| LLM[LLM API<br/>Claude/GPT-4]
    
    GM -->|Evaluate| ConseqEngine[Consequence Engine]
    GM -->|Generate| NPCGen[NPC Generator]
    GM -->|Generate| WorldGen[World Generator]
    GM -->|Evaluate| QuestEval[Quest Evaluator]
    
    ConseqEngine -->|Update| GraphDB
    ConseqEngine -->|Schedule| EventQueue[Event Queue]
    
    NPCGen -->|Create Nodes| GraphDB
    WorldGen -->|Materialize| GraphDB
    QuestEval -->|Update| GraphDB
    
    EventQueue -->|Trigger| ConseqEngine
    
    VectorDB -->|Memories| GM
    GraphDB -->|World State| GM
    
    GM -->|Narrative| Player
    
    style GM fill:#4a90e2
    style LLM fill:#e27d60
    style GraphDB fill:#85dcb0
    style VectorDB fill:#e8a87c
    style ConseqEngine fill:#c38d9e
```

---

## Core Components

### 1. AI Game Master (Orchestrator)

**Responsibility**: Central coordinator that processes player actions and generates narrative responses.

**Key Functions**:
- Receive and parse player input
- Query relevant context from Vector DB and Graph DB
- Invoke LLM for narrative generation
- Delegate to specialized systems (Consequence Engine, Quest Evaluator, etc.)
- Return immersive narrative to player

**Interfaces**:
- **Input**: Player action (text, structured command)
- **Output**: Narrative response, world state updates

**Technologies**: Python/TypeScript orchestration layer

---

### 2. LLM API (Language Model)

**Responsibility**: Generate natural language narratives, evaluate situations, make contextual decisions.

**Key Functions**:
- Narrative generation (descriptions, dialogues, reactions)
- Quest completion evaluation
- NPC dialogue generation
- Consequence severity assessment

**Interfaces**:
- **Input**: Structured prompts with context
- **Output**: JSON or text responses

**Technologies**: OpenAI GPT-4 / Anthropic Claude API

**Prompt Engineering**:
- System prompts define AI GM persona
- Context injection from Vector/Graph DB
- Few-shot examples for consistency

---

### 3. Vector Database (Semantic Memory)

**Responsibility**: Store and retrieve semantic memories of game events, dialogues, and player history.

**Key Functions**:
- Semantic search ("What did NPC X say about Y?")
- Store player action history
- Store quest progress narratives
- Enable AI GM to "remember" past events

**Schema**:
```json
{
  "id": "mem_12345",
  "type": "dialogue" | "action" | "quest_event" | "discovery",
  "timestamp": "2025-11-11T10:00:00Z",
  "player_id": "player_001",
  "embedding": [0.12, 0.45, ...],
  "content": "Player saved Elyra from guards",
  "metadata": {
    "npcs": ["npc_elyra_047"],
    "location": "city_valencia_slums",
    "emotional_weight": "high"
  }
}
```

**Technologies**: 
- Pinecone (managed)
- Weaviate (self-hosted)
- PostgreSQL + pgvector (cost-effective)

---

### 4. Graph Database (World State)

**Responsibility**: Store and query the structured world state (NPCs, locations, factions, relationships).

**Key Functions**:
- Store world entities (NPCs, locations, items, quests)
- Track relationships (NPC ↔ NPC, Player ↔ Faction, etc.)
- Query complex relationship paths
- Enable Consequence Engine to propagate changes

**Schema (Cypher-style)**:
```cypher
// Nodes
(Player {id, beliefs, bonds, instincts})
(NPC {id, name, tier, alive, traits})
(Location {id, name, type, lod})
(Faction {id, name, power, goals})
(Quest {id, type, state, conditions})
(Event {id, type, timestamp})

// Edges
(Player)-[:RELATIONSHIP {trust, fear, type}]->(NPC)
(NPC)-[:LOCATED_IN]->(Location)
(NPC)-[:MEMBER_OF]->(Faction)
(Faction)-[:ALLIED_WITH | AT_WAR_WITH]->(Faction)
(Quest)-[:RELATED_TO]->(NPC)
(Event)-[:TRIGGERED_BY]->(Player|NPC)
```

**Technologies**:
- Neo4j (industry standard)
- ArangoDB (multi-model)

---

### 5. Consequence Engine

**Responsibility**: Detect player actions, world events, and trigger cascading consequences.

**Key Functions**:
- Monitor player actions for triggers
- Schedule delayed events
- Simulate NPC autonomous behavior
- Propagate faction relationship changes
- Update world state based on consequences

**Trigger Types**:
1. **Action-based**: Player kills NPC → revenge quest spawns
2. **Time-based**: King ages → health declines → death event
3. **Condition-based**: Plague spreads > 40% → city collapses
4. **NPC Goal-based**: Blacksmith seeks revenge → autonomous quest

**Flow**:
```mermaid
sequenceDiagram
    accTitle: Consequence Engine Flow
    accDescr: Sequence diagram showing how player actions trigger consequences

    Player->>AI GM: "I kill the merchant"
    AI GM->>Consequence Engine: Trigger: player_killed_npc
    Consequence Engine->>Graph DB: Query merchant relationships
    Graph DB-->>Consequence Engine: Family, faction, employees
    Consequence Engine->>Event Queue: Schedule funeral (3 days)
    Consequence Engine->>Event Queue: Schedule revenge quest (7 days)
    Consequence Engine->>Graph DB: Update NPC status (dead)
    Consequence Engine->>Graph DB: Update faction reputation (-50)
    Consequence Engine-->>AI GM: Immediate consequences
    AI GM-->>Player: "The merchant falls... guards shout!"
```

**Technologies**: Python/TypeScript with job scheduling (Celery, Bull)

---

### 6. NPC Generator

**Responsibility**: Procedurally generate NPCs with personalities, goals, secrets, and relationships.

**Key Functions**:
- Generate NPC from archetype and context
- Assign Tier (Major/Minor/Background)
- Create relationship edges in Graph DB
- Generate secrets with reveal conditions
- Upgrade NPC tier if player interacts frequently

**Generation Pipeline**:
1. Determine context (location, role, player interaction)
2. Select archetype (merchant, warrior, child, etc.)
3. Generate name (seed-based for consistency)
4. LLM generates personality traits, goals, secrets
5. Store in Graph DB with relationships
6. Return NPC card to AI GM

**Technologies**: Python/TypeScript + LLM API

**Generation Flow**:
```mermaid
flowchart TB
    accTitle: NPC Generation Pipeline
    accDescr: Complete pipeline for procedurally generating NPCs

    Start([Trigger: Need NPC]) --> Context[Determine Context]
    Context --> Arch[Select Archetype]
    
    Arch --> CheckExist{NPC Exists?<br/>seed-based}
    CheckExist -->|Yes| Load[Load from Graph DB]
    CheckExist -->|No| GenName[Generate Name]
    
    GenName --> Tier{Determine Tier}
    Tier -->|Major| GenMajor[LLM: Full Generation]
    Tier -->|Minor| GenMinor[LLM: Basic Generation]
    Tier -->|Background| GenBG[Template + Random]
    
    GenMajor --> CreateCard[Create NPC Card]
    GenMinor --> CreateCard
    GenBG --> CreateCard
    
    CreateCard --> GenSecrets[Generate Secrets<br/>based on tier]
    GenSecrets --> GenGoals[Generate Goals]
    GenGoals --> GenRelations[Create Relationships]
    
    GenRelations --> StoreGraph[Store in Graph DB]
    StoreGraph --> CheckUpgrade{Player Interacts<br/>Frequently?}
    
    CheckUpgrade -->|Yes| Upgrade[Upgrade Tier]
    CheckUpgrade -->|No| Return
    
    Upgrade --> EnrichCard[Enrich Details via LLM]
    EnrichCard --> UpdateGraph[Update Graph DB]
    
    Load --> Return([Return NPC to AI GM])
    UpdateGraph --> Return
    
    style Start fill:#4a90e2
    style Return fill:#4a90e2
    style GenMajor fill:#e27d60
    style GenMinor fill:#e27d60
    style StoreGraph fill:#85dcb0
    style UpdateGraph fill:#85dcb0
```

---

### 7. World Generator

**Responsibility**: Procedurally materialize world locations, factions, and geography using LOD system.

**Key Functions**:
- Maintain base layer (region archetypes)
- Materialize details on-demand (LOD: Distant → Medium → Close)
- Ensure seed-based consistency (same city name for all players)
- Update world state based on events

**LOD Levels**:
- **DISTANT**: Player heard rumors (name, archetype)
- **MEDIUM**: Player traveling (basic details, key NPCs)
- **CLOSE**: Player arrived (full details, districts, minor NPCs, quests)

**Technologies**: Python/TypeScript + Graph DB

**LOD Materialization Flow**:
```mermaid
flowchart LR
    accTitle: World LOD Materialization
    accDescr: Level-of-detail system for procedural world generation

    subgraph Unknown
        A[Unknown Location]
    end
    
    subgraph Distant
        B[Name Generated<br/>seed-based]
        C[Archetype Assigned]
        D[Rumors Available]
    end
    
    subgraph Medium
        E[Basic Details]
        F[Key NPCs Created<br/>Tier 2]
        G[Factions Instantiated]
        H[Geography Defined]
    end
    
    subgraph Close
        I[Full Districts]
        J[Buildings Generated]
        K[Minor NPCs<br/>Tier 3]
        L[Active Quests]
        M[Events Scheduled]
    end
    
    A -->|Player Hears Rumor| B
    B --> C
    C --> D
    
    D -->|Player Travels| E
    E --> F
    F --> G
    G --> H
    
    H -->|Player Arrives| I
    I --> J
    J --> K
    K --> L
    L --> M
    
    M -->|Player Explores| N[Dynamic Updates<br/>based on actions]
    
    style A fill:#666
    style B fill:#e8a87c
    style E fill:#c38d9e
    style I fill:#85dcb0
    style N fill:#4a90e2
```

**Consistency Guarantee**:
```python
# Seed-based generation ensures same result
location_seed = hash(location_id)
random.seed(location_seed)
name = generate_name(template)  # Always same for this ID
```

---

### 8. Quest Evaluator

**Responsibility**: Evaluate if player actions satisfy quest goals using AI judgment.

**Key Functions**:
- Monitor player actions for quest relevance
- Query Vector DB for quest history
- Use LLM to evaluate if goal achieved
- Update quest state (in_progress → completed/failed)
- Trigger rewards and consequences

**Evaluation Flow**:
```mermaid
flowchart LR
    accTitle: Quest Evaluation Pipeline
    accDescr: Flowchart showing how quest completion is evaluated

    A[Player Action] --> B{Relevant to<br/>Active Quest?}
    B -->|No| Z[Ignore]
    B -->|Yes| C[Query Quest Details]
    C --> D[Query Player Action History]
    D --> E[Build Evaluation Context]
    E --> F[LLM Evaluates:<br/>Goal Achieved?]
    F -->|Yes| G[Mark Completed]
    F -->|Partial| H[Update Progress]
    F -->|No| I[Continue Quest]
    G --> J[Generate Rewards]
    J --> K[Update Graph DB]
    K --> L[Narrative Closure]
```

**Technologies**: Python/TypeScript + LLM API

---

### 9. Event Queue

**Responsibility**: Schedule and execute delayed events (funerals, wars, NPC autonomous actions).

**Key Functions**:
- Priority queue sorted by in-game time
- Track event dependencies
- Process events when in-game time advances
- Trigger Consequence Engine for event execution

**Event Structure**:
```json
{
  "event_id": "event_king_death_001",
  "scheduled_time": "day_52_hour_14",
  "type": "npc_death",
  "target": "npc_king_aldric",
  "cascading_events": ["funeral_003", "succession_004"],
  "cancellable": false
}
```

**Technologies**: Redis (queue) or in-memory priority queue

---

## Data Flow

### Player Action → World Update Flow

```mermaid
flowchart TB
    accTitle: Player Action Data Flow
    accDescr: Complete data flow from player action to world state update and narrative response

    Start([Player Submits Action]) --> Parse[AI GM Parses Input]
    Parse --> CheckQuest{Relevant to<br/>Quest?}
    
    CheckQuest -->|Yes| QuestEval[Quest Evaluator]
    CheckQuest -->|No| Context
    QuestEval --> Context
    
    Context[Build Context] --> VectorQuery[Query Vector DB:<br/>Recent Memories]
    Context --> GraphQuery[Query Graph DB:<br/>World State]
    
    VectorQuery --> BuildPrompt
    GraphQuery --> BuildPrompt
    
    BuildPrompt[Build LLM Prompt] --> LLMCall[Call LLM API]
    
    LLMCall --> ParseResp[Parse LLM Response]
    ParseResp --> CheckConseq{Action Triggers<br/>Consequences?}
    
    CheckConseq -->|Yes| ConseqEng[Consequence Engine]
    CheckConseq -->|No| UpdateMem
    
    ConseqEng --> UpdateGraph[Update Graph DB]
    ConseqEng --> ScheduleEvents[Schedule Events]
    
    UpdateGraph --> UpdateMem[Log to Vector DB]
    ScheduleEvents --> UpdateMem
    
    UpdateMem --> GenNarr[Generate Narrative Response]
    GenNarr --> End([Return to Player])
    
    style Start fill:#4a90e2
    style End fill:#4a90e2
    style LLMCall fill:#e27d60
    style ConseqEng fill:#c38d9e
    style UpdateGraph fill:#85dcb0
    style UpdateMem fill:#e8a87c
```

---

## Integration Points

### External APIs

| Integration | Purpose | Protocol | Error Handling |
|-------------|---------|----------|----------------|
| **LLM API** | Narrative generation, evaluation | REST/gRPC | Retry with exponential backoff, fallback to cached responses |
| **Vector DB** | Semantic search | REST/gRPC | Cache recent queries, degrade gracefully |
| **Graph DB** | World state queries | Cypher/AQL | Connection pooling, read replicas |

### Internal Contracts

#### AI GM ↔ Consequence Engine
```python
# Input
{
  "action_type": "player_killed_npc",
  "target": "npc_merchant_oscar",
  "context": {
    "location": "city_valencia_market",
    "witnesses": true,
    "method": "sword"
  }
}

# Output
{
  "immediate_consequences": [
    {"type": "guards_alerted", "severity": "high"},
    {"type": "reputation_change", "faction": "merchants_guild", "delta": -50}
  ],
  "scheduled_events": [
    {"event_id": "evt_123", "type": "funeral", "delay_days": 3},
    {"event_id": "evt_124", "type": "revenge_quest", "delay_days": 7}
  ]
}
```

#### AI GM ↔ Quest Evaluator
```python
# Input
{
  "quest_id": "quest_missing_daughter_001",
  "player_action": "informed mother about daughter's safety",
  "world_state": {
    "daughter_status": "safe_in_temple",
    "mother_location": "city_slums"
  }
}

# Output
{
  "goal_achieved": true,
  "quest_state": "completed",
  "completion_method": "rescued_and_informed",
  "rewards": {
    "reputation_change": {"+50": "slums"},
    "relationship_change": {"npc_mother_helena": "+50 trust"}
  }
}
```

---

## Failure Modes & Mitigation

### Critical Failure Scenarios

| Failure Mode | Impact | Probability | Mitigation |
|--------------|--------|-------------|------------|
| **LLM API Outage** | No narrative generation | Medium | Cache recent prompts/responses; fallback to template-based responses; queue requests |
| **Graph DB Corruption** | World state loss | Low | Regular backups; write-ahead logging; read replicas |
| **Vector DB Loss** | Memory loss | Low | Periodic snapshots; reconstruct from Graph DB events |
| **Infinite Consequence Loop** | System hang | Medium | Max cascade depth (5 levels); cycle detection; timeout mechanisms |
| **LLM Hallucination** | Inconsistent narrative | High | Validation layer; fact-check against Graph DB; player feedback mechanism |

### Graceful Degradation Strategy

```mermaid
graph TD
    accTitle: Graceful Degradation Strategy
    accDescr: Fallback strategy when primary systems fail

    A[LLM API Call] -->|Success| B[Full Narrative]
    A -->|Timeout| C{Retry?}
    C -->|Yes, < 3 attempts| A
    C -->|No| D[Fallback: Template-Based]
    D --> E[Use Cached Patterns]
    
    F[Vector DB Query] -->|Success| G[Rich Context]
    F -->|Failure| H[Use Graph DB Only]
    H --> I[Limited Context]
    
    J[Graph DB Write] -->|Success| K[State Updated]
    J -->|Failure| L{Critical?}
    L -->|Yes| M[Queue for Retry]
    L -->|No| N[Log & Continue]
```

---

## Technology Stack

### Recommended Stack

#### Core Services
- **Backend Framework**: FastAPI (Python) or NestJS (TypeScript)
- **LLM API**: Anthropic Claude 3.5 Sonnet (primary), OpenAI GPT-4 (fallback)
- **Vector DB**: PostgreSQL + pgvector (cost-effective) or Pinecone (managed)
- **Graph DB**: Neo4j Community Edition (self-hosted) or ArangoDB
- **Event Queue**: Redis with Bull/Celery

#### Infrastructure
- **Deployment**: Docker + Kubernetes (scalable) or Railway/Render (simple)
- **Caching**: Redis
- **Monitoring**: Prometheus + Grafana
- **Logging**: ELK Stack or Loki

#### Frontend (if needed)
- **Web**: React/Next.js with Tailwind CSS
- **State Management**: Zustand or Jotai
- **Real-time**: WebSockets for streaming narrative

### Cost Optimization

| Component | Free/Cheap Option | Premium Option | Trade-offs |
|-----------|-------------------|----------------|------------|
| **LLM** | GPT-3.5-turbo | Claude 3.5 Sonnet | Quality vs cost |
| **Vector DB** | pgvector | Pinecone | Setup complexity vs managed |
| **Graph DB** | Neo4j Community | Neo4j Enterprise | Features vs license |
| **Hosting** | Railway free tier | AWS/GCP | Simplicity vs scale |

---

## Development Phases

### Phase 1: MVP (Proof of Concept)
- [ ] Basic AI GM with LLM integration
- [ ] Simple Graph DB schema (NPCs, Locations)
- [ ] Memory via Vector DB (basic semantic search)
- [ ] Character creation flow
- [ ] One sample location (city)

### Phase 2: Core Systems
- [ ] Consequence Engine (basic triggers)
- [ ] Quest Evaluator (5 archetypes)
- [ ] NPC Generator (Tier 1-2)
- [ ] World Generator (LOD system)
- [ ] Event Queue

### Phase 3: Polish & Scale
- [ ] Advanced consequence cascades
- [ ] All 10 quest archetypes
- [ ] Full NPC relationship graph
- [ ] Multi-region world
- [ ] UI/UX improvements

### Phase 4: Advanced Features
- [ ] Shared world state (async multiplayer)
- [ ] Territory management
- [ ] Faction wars
- [ ] Memory & Legacy system

---

## Information Requested

### Open Questions for Implementation

1. **LLM Selection**: Claude 3.5 Sonnet vs GPT-4o vs Mixtral (local)?
   - **Answer**: quality model x-ai/grok-4-fast (input $0,02 / 1 million; output $0,50 / 1 million, context window 128k tokens),
   simple model mistralai/mistral-nemo (input $0,02 / 1 million; output $0,04 / 1 million, context window 128k tokens),
   embeddings model qwen/qwen3-embedding-8b ($0,01 / 1 million, context window 32k tokens)

2. **Vector DB Choice**: pgvector vs Pinecone vs Weaviate?
   - **Answer**: pgvector (cost-effective, self-hosted)

3. **Graph DB Choice**: Neo4j vs ArangoDB vs JanusGraph?
   - **Answer**: Neo4j Community Edition (self-hosted, open-source)

4. **Event Queue**: Redis vs RabbitMQ vs Kafka?
    - **Answer**: Redis with Bull (simple, sufficient for MVP)

5. **Deployment Strategy**: Monolith vs Microservices?
   - **Answer**: Monolith (simpler for small team, faster iteration)

6. **Frontend Requirement**: Web UI or text-only API?
    - **Answer**: Web UI (React/Next.js) for better user experience
