# Multi-Agent AI KYC System

Welcome to the documentation hub for the Multi-Agent AI KYC System. This project implements a production-oriented, extensible Know Your Customer (KYC) orchestration platform using:

- FastAPI backend (async, scalable)
- Multi-agent orchestration (specialist document agents for PAN, Aadhaar, DL, Passport, Form 60)
- Memory-augmented routing with hierarchical memory (L1/L2/L3)
- Retrieval-augmented intent classification
- OCR fallback and structured extraction workflows
- Markdown-driven conversational UX

## High-Level Overview

The system ingests a user's natural-language input and routes it through an intelligent orchestrator that:
1. Classifies intent using contextual + memory-enhanced prompting
2. Delegates to a specialist agent (e.g., PAN agent) or general query agent
3. Maintains conversational + episodic state
4. Applies structured extraction + verification
5. Returns a markdown-formatted reply

## Core Components

| Component | Responsibility |
|----------|----------------|
| Orchestrator | Decides user intent + routes workflows |
| Specialist Agents | Handle document-specific multi-step workflows |
| Memory Manager | Maintains L1 (working), L2 (episodic summary), L3 (semantic retrieval) |
| Tools Layer | OCR, validation utilities, database checks |
| Prompts Layer | Deterministic, role-based instruction templates |
| State Graphs | LangGraph-based explicit workflow flow control |

## 🏗 System Architecture

```mermaid
flowchart LR
    U[User] --> API[FastAPI /chat]
    API --> ORCH[Main Orchestrator]
    ORCH -->|Intent: START_PAN| PAN[PanAgent]
    ORCH -->|Intent: START_AADHAAR| AAD[AadhaarAgent]
    ORCH -->|Intent: DECLARE_NO_PAN| PC[PanCheckAgent\nProbe]
    ORCH -->|Intent: FORM60| F60[Form60Agent]
    ORCH -->|General Query| GQ[GeneralQueryAgent]

    PAN --> TOOLS[Tools & OCR]
    AAD --> TOOLS
    F60 --> TOOLS
    PC --> TOOLS

    ORCH --> MEM[Memory Manager]
    MEM --> RDS[(Redis L1/L2)]
    MEM --> MEM0[mem0 Vector Store]

    subgraph Frontend
      FE[Chat UI\nMarkdown Renderer]
    end

    API --> FE
```

## Workflow Model (LangGraph)

```mermaid
stateDiagram-v2
    [*] --> IntentParse
    IntentParse --> PAN_Flow: START_PAN_VERIFICATION
    IntentParse --> Aadhaar_Flow: START_AADHAAR_VERIFICATION
    IntentParse --> Probe_PAN: DECLARE_NO_PAN
    IntentParse --> Form60_Flow: START_FORM60_VERIFICATION
    IntentParse --> GeneralQA: ASK_GENERAL_QUESTION

    Probe_PAN --> PAN_Flow: proceed_with_pan
    Probe_PAN --> Form60_Flow: proceed_with_form60
    PAN_Flow --> Completed: SUCCESS
    Aadhaar_Flow --> Completed: SUCCESS
    Form60_Flow --> Completed: SUCCESS
    GeneralQA --> [*]
```

## Why This Architecture Matters

- Deterministic flow control over LLM hallucination
- Separation of concerns → easier compliance updates
- Layered memory prevents context bloat
- Probe logic enforces regulatory flow before Form 60 fallback
- OCR fallback ensures resilience when structured data is missing

## Next Sections

- [[Architecture]] – Deep dive into modular design
- [[Memory]] – How hierarchical memory works
- [[Prompts]] – Prompt design strategies

---
Return to: [[Home]]
