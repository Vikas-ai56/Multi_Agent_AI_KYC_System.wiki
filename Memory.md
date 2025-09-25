# Memory Architecture

The system implements a **hierarchical hybrid memory stack** to balance recency, abstraction, and semantic retrieval. This enables *stateful, context-rich*, and *regulation-aware* interactions without overloading prompts.

## 🧠 Memory Layers

| Layer | Backing Store | Scope | Persistence | Purpose |
|-------|---------------|-------|-------------|---------|
| L1 Working Memory | Redis List | Last N turns (rolling) | Ephemeral | Maintain immediate dialogue continuity |
| L2 Episodic Summary | Redis Key | Condensed session facts | Semi-persistent (session) | Reduce prompt length via summarization |
| L3 Semantic Memory | mem0 Vector Store | Cross-session semantic embeddings | Persistent | Long-horizon retrieval / personalization |

## 🔁 Update Flow

```mermaid
sequenceDiagram
    participant OR as Orchestrator
    participant MM as MemoryManager
    participant R1 as Redis L1
    participant R2 as Redis L2
    participant V as mem0 (Vector)

    OR->>MM: add_turn(user, ai, workflow)
    MM->>R1: Push user + ai lines
    MM->>V: mem0.add(messages, metadata)
    MM->>MM: Increment turn counter
    alt Threshold Reached (>= summary window)
        MM->>R1: Read full working buffer
        R1-->>MM: Full conversation slice
        MM->>R2: Summarize(old_summary + new)
        MM->>R1: Clear working buffer
    end
```

## 🧪 Summarization Trigger Logic
- `WORKING_MEMORY_TURNS = 6` (retains up to 12 lines user/AI alternation)
- After ≥ `SUMMARIZATION_THRESHOLD = 12` entries AND internal update gate reached → summarization fires
- New summary replaces old; working buffer flushed

## 🧬 Why Hierarchical Memory?
| Challenge | Solution via Layer |
|-----------|-------------------|
| Context window overflow | L2 rolling summary reduces token footprint |
| Forgetting critical compliance signals | L2 retains structured extracted facts |
| Personalization across sessions | L3 semantic retrieval of relevant prior intents |
| Ambiguous user follow-ups | L1 preserves immediate conversational adjacency |

## 🧩 Retrieval Fusion for Intent
The orchestrator injects this composite block into its intent-classification prompt:

```
**Key Facts Summary (L2 - Redis):**
<episodic summary>

**Relevant Memories from mem0 (L2/L3):**
<vector-ranked semantic lines>

**Recent Conversation History (L1):**
<last N turns>
```

## 🧲 Example of L2 Summarization Prompt
The summarizer receives:
```
CURRENT SUMMARY:
(previous)

NEW LINES:
User: I have PAN card
AI: Please provide the number
User: ABCDE1234F
...
```
Returns updated consolidated factual summary.

## 🛡 Compliance Advantages
- Reduces hallucination risk by constraining recency and abstraction layers
- Provides auditability: each decision traceable to memory snapshot
- Avoids leaking stale or irrelevant user info mid-session

## 🔄 Failure Handling
| Failure Mode | Mitigation |
|--------------|------------|
| Redis outage | Fallback: stateless minimal mode (L1 empty) |
| mem0 latency | Skip L3 retrieval that turn |
| Summarization error | Keep existing summary; do not flush L1 |

---
Return to: [[Home]] | Next: [[Architecture]] | See also: [[Prompts]]
