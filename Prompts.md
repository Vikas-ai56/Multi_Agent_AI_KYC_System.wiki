# Prompt Engineering Strategy

The system relies on **role-stable, state-aware, memory-enriched prompts**. Each layer of the application uses deliberate prompt structure to reduce ambiguity, enforce compliance, and govern tool usage.

## 🧩 Prompt Categories
| Category | Location | Purpose |
|----------|----------|---------|
| Orchestrator Intent Prompt | `prompts/orchestrate.py` | Decide routing + enforce rule hierarchy |
| Specialist Agent Extraction | Inside agent methods | Parse structured entities (PAN, name, DOB) |
| Correction / Retry Prompts | Agents | Guide user on re-entry flow without frustration |
| Probing Prompts | PanCheckAgent | Compliance screening before fallback |
| Summarization Prompt | `prompts/prompts.py` | Episodic compression for L2 memory |
| Confirmation Prompt | Agents | Ensure user acknowledgement before critical steps |

## 🧠 Orchestrator Decision Prompt Design
Characteristics:
- Embeds memory block (L1 + L2 + L3 fused)
- Explicit rule ordering (PRIORITY 0 → 6)
- Few-shot rationale examples
- Enumerated intent descriptions (Enum-driven)
- Enforces Pydantic schema output

```mermaid
flowchart LR
    subgraph Inputs
      UM[User Message]
      ST[State Flags]
      MEM[Memory Context]
    end
    UM --> P[PROMPT TEMPLATE]
    ST --> P
    MEM --> P
    P --> LLM[[LLM]]
    LLM --> OUT[Structured Intent JSON]
    OUT --> Router
```

## 🧪 Structured Extraction Pattern
Example (PAN manual details):
```
SYSTEM: You are an expert at extracting PAN card information...
USER: my pan is abcde1234f name is arjun dob 12/05/1997
LLM -> Pydantic (pan_card_number / name / dob)
Validation layer -> Format + completeness
```

## 🔄 Retry / Correction Flows
- If format invalid → `PAN_MANUAL_RETRY_PROMPT`
- If user requests correction → `PAN_CORRECTION_PROMPT`
- If OCR fallback engaged → `PAN_OCR_REQUEST`

## 🧪 Probing Logic (No PAN Path)
Probe questions are pre-composed markdown blocks including **regulatory warning** and semantic normalizers (occupation taxonomy). Answers are later analyzed via a compliance-focused secondary prompt (`FORM60_ROUTE_PROMPT`).

## 🧬 Memory Summarization Prompt
The summarizer merges prior compressed state + recent sliding window to yield:
- Entity normalization (names, dates)
- Key verification status
- Outstanding workflow hints

## ✅ Prompt Quality Principles
| Principle | Implementation |
|-----------|----------------|
| Determinism | Enumerated intents + rule ordering |
| Safety | Warnings in probe flows |
| Minimal Ambiguity | Explicit field labels + examples |
| Token Efficiency | Summarization layer + rolling window |
| Explainability | Rationale included in memory meta-block |

## 📌 Example: Incorporating Memory
```
**Key Facts Summary (L2 - Redis):**
<episodic summary>

**Relevant Memories from mem0 (L2/L3):**
<vector retrieval>

**Recent Conversation History (L1):**
<turn buffer>
```

## 🧱 Extending Prompts
| Scenario | Additions Needed |
|----------|------------------|
| New Document Type | Add Enum intent + extraction prompt |
| More Compliance Layers | Add probe template + decision analyzer |
| Multi-lingual Support | Wrap system prompts with locale switch + translation guard |

---
Return to: [[Home]] | See also: [[Memory]] | Back to [[Architecture]]
