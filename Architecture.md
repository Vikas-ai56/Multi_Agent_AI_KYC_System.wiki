
# Architecture

This page provides an in-depth description of the Multi-Agent AI KYC System architecture, design rationale, and extensibility patterns.

## 🧱 Layered Architecture Overview

```mermaid
flowchart TB
    subgraph Presentation
        FE["Chat Frontend<br/>Markdown Rendering"]
    end

    subgraph "API Layer"
        FASTAPI["FastAPI App<br/>Routers & Models"]
    end

    subgraph "Orchestration Layer"
        ORCH["Main Orchestrator<br/>(Intent + Routing)"]
        GQ[GeneralQueryAgent]
        MANAGER["KYCManagerAgent<br/>(Delegation Hub)"]
    end

    subgraph "Specialist Agents"
        PAN[PanAgent]
        AAD[AadhaarAgent]
        DL[DLAgent]
        PASS[PassportAgent]
        FORM60[Form60Agent]
        PANCHK["PanCheckAgent<br/>(Probe Flow)"]
    end

    subgraph "Memory Layer"
        L1[("Redis Working Memory")]
        L2[("Redis Episodic Summary")]
        L3["mem0 Vector Store"]
    end

    subgraph "Tools & Services"
        OCR["OCR Engines / Parsers"]
        VALIDATE["Format & DB Validators"]
        PROMPTS["Prompt Templates"]
        DB[("Reference CSV / NSDL / UIDAI Mock")]
    end

    FE --> FASTAPI
    FASTAPI --> ORCH
    ORCH --> MANAGER
    MANAGER --> PAN
    MANAGER --> AAD
    MANAGER --> DL
    MANAGER --> PASS
    MANAGER --> FORM60
    ORCH --> PANCHK
    ORCH --> GQ

    ORCH --> L1
    ORCH --> L2
    ORCH --> L3

    PAN --> OCR
    AAD --> OCR
    PAN --> VALIDATE
    AAD --> VALIDATE
    FORM60 --> VALIDATE
    VALIDATE --> DB
    PROMPTS -.-> ORCH
    PROMPTS -.-> PAN
    PROMPTS -.-> AAD
```

## 🔄 Request Lifecycle

```mermaid
sequenceDiagram
    participant U as User
    participant FE as Frontend
    participant API as FastAPI
    participant OR as Orchestrator
    participant MM as MemoryManager
    participant AG as Specialist Agent
    participant TL as Tools/OCR

    U->>FE: Message
    FE->>API: POST /chat
    API->>OR: Route(user_message, state)
    OR->>MM: get_memory_context(query)
    MM-->>OR: L1 + L2 + L3 context
    OR->>OR: Intent Classification (LLM + Rules)
    OR->>AG: Delegate workflow step
    AG->>TL: (If needed) OCR / Validation
    TL-->>AG: Parsed / verified data
    AG-->>OR: Updated state + response
    OR->>MM: add_turn(user, ai, workflow)
    OR-->>API: ai_response
    API-->>FE: JSON (markdown text)
    FE-->>U: Rendered markdown
```

## 🧬 Orchestrator Responsibilities
- Memory-enriched intent recognition
- Enforces workflow exclusivity (no parallel doc confusion)
- Probing logic for edge cases (DECLARE_NO_PAN → probe → decision branch)
- Applies compliance-driven routing heuristics

## 🛠 Specialist Agent Pattern
Each agent implements:
- StateGraph (LangGraph) with explicit nodes
- Deterministic edges + optional Interrupt-based pauses
- Structured extraction (LLM → Pydantic models)
- Multi-path fallback (e.g., manual entry → NSDL → OCR image parse)

```mermaid
flowchart LR
    START --> Prefill{Aadhaar present?}
    Prefill -->|Yes| UseAadhaar[Prefill PAN Fields]
    Prefill -->|No| Manual[Prompt Manual Input]
    Manual --> Validate[Validate Format]
    UseAadhaar --> Validate
    Validate -->|Invalid| Retry[Retry / Correction]
    Validate -->|Valid| Confirm[User Confirmation]
    Confirm -->|Yes| NSDL[Verify via NSDL]
    Confirm -->|Correction| Manual
    NSDL -->|Success| Done((SUCCESS))
    NSDL -->|Fail| OCRPath[Request Image]
    OCRPath --> OCRExtract[OCR Parse]
    OCRExtract -->|Extract OK| NSDL
    OCRExtract -->|Exceeded Attempts| Terminate((FAILURE))
```

## 🧠 Memory Integration Points
| Stage | Layer Used | Purpose |
|-------|------------|---------|
| Intent Parsing | L1 + L2 + L3 | Disambiguate user requests |
| Agent Decision | L2 Summary | Avoid redundant prompts |
| Compliance Probing | L3 Semantic | Past declarations influence probe |
| Response Generation | L1 Recent Turns | Contextual continuity |

## ✅ Why This Architecture Scales
- Plug-and-play agent extension
- Clear failure isolation (one agent cannot corrupt another)
- Memory abstraction decouples state from agents
- Deterministic graphs for compliance + auditability
- Each layer testable independently (prompts, agents, memory)

## 🧪 Extensibility Checklist
| Add New Doc Type | Action |
|------------------|--------|
| New Agent | Clone template + define graph state |
| Tools | Implement validators / OCR adaptors |
| Prompts | Add instruction templates |
| Orchestrator | Extend intent enum + routing |
| Memory | Add classification metadata if needed |

---
Return to: [[Home]]