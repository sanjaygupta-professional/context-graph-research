# Context graphs, knowledge graphs, and decision tracing: a structured research map

> A cluster of ideas converging fast in 2024–2026: what exists today, who's building it,
> how it's implemented, the research base, and where the gaps and opportunities are.

---

## Table of Contents

1. [What "context graph" means right now](#1-what-context-graph-means-right-now)
   - [A) Academic meaning: a KG that explicitly models context per fact](#a-academic-meaning-a-kg-that-explicitly-models-context-per-fact)
   - [B) Agent engineering meaning: a graph-shaped memory and decision trace](#b-agent-engineering-meaning-a-graph-shaped-memory-and-decision-trace)
   - [C) Data/enterprise meaning: operational metadata, governance, lineage, and decisions](#c-dataenterprise-meaning-operational-metadata-governance-lineage-and-decisions)
2. [How a context graph relates to a knowledge graph](#2-how-a-context-graph-relates-to-a-knowledge-graph)
3. [The bigger system: context graphs as the backbone](#3-the-bigger-system-context-graphs-as-the-backbone)
4. [Technologies that exist today](#4-technologies-that-exist-today)
   - [A) GraphRAG: graph-enhanced retrieval for corpora](#a-graphrag-graph-enhanced-retrieval-for-corpora)
   - [B) Temporal / contextual knowledge graphs](#b-temporal--contextual-knowledge-graphs)
   - [C) Agent memory as a graph](#c-agent-memory-as-a-graph)
   - [D) Decision tracing / provenance tooling](#d-decision-tracing--provenance-tooling)
   - [E) Operational context graphs in enterprise data stacks](#e-operational-context-graphs-in-enterprise-data-stacks)
5. [Use cases where context graphs are doing real work](#5-use-cases-where-context-graphs-are-doing-real-work)
6. [Where the research is going](#6-where-the-research-is-going)
7. [Gaps and unsolved problems](#7-gaps-and-unsolved-problems)
8. [Who is building what](#8-who-is-building-what)
9. [A crisp working definition](#9-a-crisp-working-definition)
10. [Practical starter map of tools](#10-practical-starter-map-of-tools)
11. [References](#references)

---

## 1) What "context graph" means right now

In 2026, "context graph" is being used in at least **three overlapping ways**. A context graph is rarely useful in isolation — it earns its keep as one layer in a full agent or enterprise AI stack, not as the stack itself.

### A) Academic meaning: a KG that explicitly models context per fact

A concrete academic definition appears in the **"Context Graph"** paper ([Xu et al., 2024][1]): classic triple KGs `(s, r, o)` miss contextual info like **temporal validity** and **provenance**, so they propose "context graphs" that incorporate **time validity, geographic location, and source provenance**, and a reasoning paradigm (CGR³) that retrieves/ranks contexts and reasons whether enough info is present.

Think: **a more faithful, queryable representation of reality** than a static triple KG.

### B) Agent engineering meaning: a graph-shaped memory and decision trace

This is the "agents need memory + explainability" interpretation: you store **entities, episodes, tool calls, intermediate steps, outcomes**, and use the graph to retrieve the right subset for the next step, plus keep an audit trail.

You see this explicitly in:

- **Zep / Graphiti** — temporal KG engine for agent memory; "dynamic, temporally-aware knowledge graph" ([arXiv][2])
- **Neo4j Agent Memory** — short-term + long-term + reasoning memory; reasoning memory stores reasoning traces and tool calls ([GitHub][3])

### C) Data/enterprise meaning: operational metadata, governance, lineage, and decisions

Here "context graph" is closer to "active metadata graph / governance graph": it connects data assets, definitions, policies, lineage, owners, and decision traces so systems can answer "what is this, who owns it, can I use it, what will break if I change it?"

Atlan's definition is a clear example: context graphs extend knowledge graphs with **operational metadata, governance policies, lineage/temporal context, and decision traces** ([Atlan][4]).

**Practical takeaway:** most real systems combine (A) contextualized facts, (B) agent memory + decisions, and (C) governance/lineage into one "context layer," even if they don't store it as one physical graph.

---

## 2) How a context graph relates to a knowledge graph

A clean way to think about it:

### Knowledge graph (KG) vs context graph (CG)

| Dimension | Knowledge Graph (KG) | Context Graph (CG) |
|---|---|---|
| Primary job | Represent domain knowledge (entities, relations) | Add time, provenance, operational signals, decisions |
| Strengths | Stable semantics, multi-hop reasoning, disambiguation | Dynamic truth, auditability, agent grounding |
| Temporal support | Typically static or versioned | Bi-temporal: event time vs ingestion time |
| Provenance | Usually absent | First-class citizen (W3C PROV standard) |
| Decision traces | Not modeled | Stored as reasoning memory nodes/edges |
| Permissions/governance | Optional | Central in enterprise framing |

A context graph is usually **KG + extra dimensions + operational signals**:

1. **Temporal validity** — when a fact was true; when it was observed/ingested
   - Graphiti uses a **bi-temporal** model: track event time vs ingestion time; edges have validity intervals ([Neo4j Blog][5])

2. **Provenance / lineage** — where did this node/edge come from? Which document, tool output, dataset, person?
   - The W3C PROV family is the standard model for provenance interchange (entities, activities, agents) ([W3C][6])

3. **Decision traces** — what goal/intent, what retrieval, what tools, what intermediate results, what final action?
   - Neo4j Agent Memory explicitly models "reasoning memory" for traces/steps/tool calls ([DeepWiki][7])
   - Decision provenance research frames this as exposing decision pipelines across systems-of-systems

4. **Permissions and governance** — who can see/use what; policy constraints
   - This is central in the enterprise "context graph" framing ([Atlan][4])

So, you can accurately describe a context graph as:

- **an extension of a KG**, or
- **an overlay on a KG**, or
- **a union** of KG + metadata/provenance graphs + agent memory graphs,

...depending on your architecture.

```mermaid
flowchart LR
    subgraph KG["Knowledge Graph (KG)"]
        E1["Entity A"]
        E2["Entity B"]
        R1["Relation: worksAt"]
        E1 -->|worksAt| E2
    end

    subgraph CG["Context Graph Extensions"]
        T["Temporal Validity\n(valid_from, valid_to)"]
        P["Provenance\n(source doc, tool, agent)"]
        D["Decision Traces\n(intent, tool calls, outcomes)"]
        G["Governance\n(permissions, policies, lineage)"]
    end

    KG --> T
    KG --> P
    KG --> D
    KG --> G

    style KG fill:#1e3a5f,stroke:#4a9eff,color:#fff
    style CG fill:#1a3a2a,stroke:#4aff9e,color:#fff
```

---

## 3) The bigger system: context graphs as the backbone

Here is the agent/system architecture where "context graph" becomes the backbone (not the whole product):

```mermaid
flowchart TD
    subgraph Ingestion["Component 1: Ingestion + Extraction Layer"]
        I1["Documents / Tickets / DBs / APIs"]
        I2["Entity & Relation Extraction\n(spaCy / GLiNER / LLM fallback)"]
        I3["Normalize + De-duplicate"]
        I1 --> I2 --> I3
    end

    subgraph Store["Component 2: Knowledge Store Layer"]
        S1["Graph DB / Triple Store\n(relationships, traversal)"]
        S2["Vector Index\n(semantic similarity)"]
        S3["Document Store\n(source text, citations)"]
    end

    subgraph Assembly["Component 3: Context Assembly Layer"]
        A1["Retrieve Subgraph\n(entities, neighbors, events)"]
        A2["Apply Filters\n(time, permissions, trust score)"]
        A3["Produce Context Package\nfor LLM"]
        A1 --> A2 --> A3
    end

    subgraph Reasoning["Component 4: Reasoning + Planning Layer"]
        R1["LLM / Agent: Plan Actions"]
        R2["Call Tools"]
        R3["Update Memory / Graph"]
        R4["Produce Answers / Actions"]
        R1 --> R2 --> R3 --> R4
    end

    subgraph Tracing["Component 5: Tracing / Observability Layer"]
        T1["Log: Inputs, Retrievals,\nTool Calls, Outputs, Costs"]
        T2["Connect Logs to Context Graph\n(provenance edges)"]
        T1 --> T2
    end

    subgraph Governance["Component 6: Governance + Evaluation + Safety"]
        G1["Permissioning & PII Handling"]
        G2["Policy Enforcement"]
        G3["Retrieval Quality Evals\n(hallucination rate, drift)"]
        G4["Audit Requirements"]
    end

    Ingestion --> Store
    Store --> Assembly
    Assembly --> Reasoning
    Reasoning --> Tracing
    Tracing -->|provenance edges| Store
    Governance -.->|constraints| Assembly
    Governance -.->|audit| Tracing
```

### Component 1: Ingestion and extraction layer

- Pull from documents, tickets, DBs, APIs, conversations, tool outputs
- Extract entities/relations/events, normalize, de-duplicate
- Example: Neo4j agent-memory uses multi-stage extraction (spaCy/GLiNER/LLM fallback) and a configurable schema ([GitHub][3])

### Component 2: Knowledge store layer

Most modern systems are **hybrid**:

- **Graph DB / triple store** — relationships, constraints, traversal
- **Vector index** — semantic similarity
- **Document store** — source-of-truth text, citations

GraphRAG systems explicitly frame this: graph structure complements baseline vector RAG ([Microsoft GraphRAG][8]).

### Component 3: Context assembly layer (where the "context graph" lives)

This layer chooses **what context to present** to the model for a query/task:

- Retrieve a **subgraph** (entities, neighbors, events, prior decisions)
- Retrieve supporting **documents/chunks**
- Apply **filters** (time window, permissions, trust score, relevance)
- Produce a compact "context package" for the LLM

This is the core promise of tools like **TrustGraph** (continuous context graph + serve structured context) ([GitHub][9]).

### Component 4: Reasoning and planning layer (LLM/agent)

- Plans actions
- Calls tools
- Updates memory/graph
- Produces answers/actions

Agent-memory products frame memory graphs as what agents are missing when they rely on stateless calls ([Neo4j Blog][10]).

### Component 5: Tracing and observability layer (decision tracing in practice)

Decision tracing gets concrete here:

- Log inputs, retrieval results, tool calls, outputs, costs, latencies
- Connect these logs back into the context graph (provenance edges)

Concrete technologies:

- **OpenTelemetry**-compatible tracing into LLM observability platforms like **LangSmith** ([LangChain Docs][11])
- **Langfuse** as an open-source LLM tracing/observability platform ([Langfuse][12])

### Component 6: Governance, evaluation, and safety layer

- Permissioning, PII handling, policy enforcement
- Offline/online evals (retrieval quality, hallucination rate, drift)
- Audit requirements (especially enterprise + regulated domains)

**Why context graphs matter here:** once you need _auditability, temporal truth, and "why" explanations_, plain vector RAG + chat history stops being sufficient.

---

## 4) Technologies that exist today

Grouped by what you are actually trying to build.

```mermaid
flowchart LR
    subgraph GRAG["A) GraphRAG"]
        G1["Microsoft GraphRAG"]
        G2["LazyGraphRAG"]
        G3["Neo4j GraphRAG for Python"]
        G1 --- G2 --- G3
    end

    subgraph TKG["B) Temporal + Contextual KGs"]
        T1["Context Graph paper\n(Xu et al. 2024)"]
        T2["Bi-temporal models\n(Graphiti)"]
        T3["RDF-star / Named Graphs"]
        T1 --- T2 --- T3
    end

    subgraph AMG["C) Agent Memory as Graph"]
        A1["Zep + Graphiti\n(temporal KG memory)"]
        A2["Neo4j Agent Memory\n(short/long/reasoning)"]
        A3["TrustGraph\n(context harness)"]
        A4["AriGraph / REMem\n(academic)"]
        A1 --- A2 --- A3 --- A4
    end

    subgraph DTP["D) Decision Tracing + Provenance"]
        D1["W3C PROV\n(standard model)"]
        D2["LangSmith\n(OpenTelemetry)"]
        D3["Langfuse\n(open source tracing)"]
        D1 --- D2 --- D3
    end

    subgraph EMG["E) Enterprise Metadata Graphs"]
        E1["DataHub\n(metadata graph)"]
        E2["OpenLineage + Marquez\n(lineage events)"]
        E1 --- E2
    end

    GRAG --> AMG
    TKG --> AMG
    AMG --> DTP
    DTP --> EMG
```

### A) GraphRAG: graph-enhanced retrieval for corpora

**What it is:** build a graph index of a document corpus (entities + relationships), often plus hierarchical summaries; at query time retrieve relevant subgraphs + summaries + source text.

#### Key implementations

| Tool | Organization | Description |
|---|---|---|
| Microsoft GraphRAG | Microsoft Research | Build entity graph from docs + community summaries; local + global query mechanisms |
| LazyGraphRAG | Microsoft Research | Reduces upfront summarization/indexing cost by deferring work until query is known |
| Neo4j GraphRAG for Python | Neo4j | Includes retrieval patterns and a "KG Builder" pipeline for constructing KG from unstructured data |

#### Academic consolidation

- A 2025 survey: "Retrieval-Augmented Generation with Graphs (GraphRAG)" reviews domain-specific techniques and challenges ([arXiv][17])

**Key papers:**
- "From Local to Global: A Graph RAG Approach..." ([arXiv][24])
- Microsoft GraphRAG open source repo ([GitHub][13])
- LazyGraphRAG blog post ([Microsoft Research][14])
- Neo4j GraphRAG Python package ([GitHub][15])
- Microsoft Research GraphRAG publications ([Microsoft][16])

---

### B) Temporal / contextual knowledge graphs

**What it is:** represent not just `(A, worksAt, B)` but `(A, worksAt, B) was true from t1–t2, asserted by source S, observed in region R` etc.

#### Research examples

- "Context Graph" paper (Xu et al., 2024) — direct "KG → CG" framing emphasizing temporal dynamics + provenance; shows improvements in KG completion and KGQA ([arXiv][1])
- Temporal KG representation learning is an active area with surveys (useful if you care about time consistency and temporal reasoning) ([arXiv][18])

#### Implementation patterns

| Pattern | Description | Standard/Tool |
|---|---|---|
| Property graph | Time/provenance as **edge properties** | Neo4j, property graph DBs |
| RDF-star / named graphs / quads | Attach provenance and contextual assertions | RDF-star spec |
| Bi-temporal model | Track "valid time" vs "transaction/ingest time" | Graphiti ([Neo4j Blog][5]) |

---

### C) Agent memory as a graph

Of the five categories here, this one maps most directly to "context graph + decision tracing + intent."

#### 1) Zep and Graphiti (open source Graphiti; product around memory)

- Zep proposes a memory layer service for agents; core is **Graphiti**, described as a **temporally-aware KG engine** synthesizing conversational + business data and maintaining historical relationships; they evaluate against memory benchmarks (DMR, LongMemEval) ([arXiv][2])
- Graphiti is open-sourced as "Build Real-Time Knowledge Graphs for AI Agents" ([GitHub][19])

#### 2) Neo4j Agent Memory (Neo4j Labs; open source)

- Positions "context graphs" as requiring **three memory types**: short-term, long-term, reasoning memory; reasoning memory stores traces/tool calls/steps so the agent can learn from patterns ([GitHub][3])

#### 3) TrustGraph (open source platform framing)

- Positions itself as continuously building a "context harness" via context graphs, combining KG + embeddings + retrieval for agents ([GitHub][9])

#### 4) Academic agent-memory graphs

- **AriGraph**: agents build and update a memory graph integrating semantic + episodic memory; shows benefits in interactive environments; code is available ([arXiv][20])
- **REMem** (OpenReview, 2026): focuses on constructing and reasoning with episodic memory via a hybrid memory graph + iterative retrieval tools — very aligned with the "decision tracing + context" theme ([OpenReview][21])

---

### D) Decision tracing / provenance tooling

This splits into two related but distinct things:

#### 1) System-of-systems provenance (data flow + accountability)

- "Decision provenance" frames the problem as exposing decision pipelines and data flows across interconnected systems; this is the "auditability" basis
- W3C **PROV** is the standard model family for provenance interchange ([W3C][6])

#### 2) LLM/agent execution traces (observability)

- LangSmith supports OpenTelemetry-based tracing (capture tool calls, prompts, steps) ([LangChain Docs][11])
- Langfuse is open-source tracing/observability for LLM apps ([Langfuse][12])

**Implementation pattern (important):** Most production teams do **not** store raw "chain-of-thought" as the "decision trace." Instead they store:

- Inputs/outputs
- Retrieved evidence (doc IDs, graph nodes/edges)
- Tool calls + tool outputs
- A short **rationale summary**
- Links/provenance edges tying it all together

That gives auditability without turning your logs into a privacy/security nightmare.

---

### E) Operational context graphs in enterprise data stacks

If your goal is "agents grounded in enterprise reality," you often need the **metadata graph** too:

- **DataHub**: open-source metadata platform (LinkedIn-origin) that explicitly uses a real-time "metadata graph" concept in its ecosystem ([docs.datahub.com][22])
- **OpenLineage** (standard) + **Marquez** (reference implementation) for collecting lineage events and storing/visualizing lineage metadata ([OpenLineage][23])

These don't "compete" with your agent context graph; they often become **inputs** into it (e.g., "this dataset is stale" → affects what the agent should trust).

---

## 5) Use cases where context graphs are doing real work

The strongest current use cases, where teams are actually shipping:

| # | Use Case | Why Context Graphs Help | Key Tools/Papers |
|---|---|---|---|
| 1 | **Enterprise copilots and agents with session continuity** | Remembering user preferences, open tasks, commitments, exceptions; graph memory avoids "amnesia" and supports multi-hop recall | Zep/Graphiti ([arXiv][2]), Neo4j Agent Memory |
| 2 | **Complex investigative Q&A over internal corpora** | "Connect the dots across many documents" | GraphRAG ([arXiv][24]) |
| 3 | **Regulated domains: audit and explainability** | Show "what evidence was used," "what policy applied," "who/what approved it," "what changed since last time" | W3C PROV, Decision provenance research |
| 4 | **Operational decision support with dynamic truth** | Facts change (pricing, policies, product availability, org structure); temporal/contextual KGs reduce "stale truth" failures | Context Graph paper ([arXiv][1]) |
| 5 | **Impact analysis and governance-aware AI** | "If we change this metric definition, what dashboards/models/agents break?" Needs lineage + ownership + policy constraints | Atlan ([Atlan][4]), DataHub, OpenLineage |

---

## 6) Where the research is going

```mermaid
flowchart TD
    subgraph D1["Direction 1: Static KG -> Temporal + Provenance-Aware KG"]
        D1A["Context Graph paper\n(CGR3 reasoning paradigm)"]
        D1B["Temporal KG surveys\n(evolving facts modeling)"]
    end

    subgraph D2["Direction 2: RAG Chunks -> Structured Graph Retrieval"]
        D2A["GraphRAG + LazyGraphRAG\n(Microsoft Research)"]
        D2B["GraphRAG survey 2025\n(domain techniques)"]
        D2C["ReMindRAG\n(LLM-guided KG traversal)"]
    end

    subgraph D3["Direction 3: Agent World Models + Episodic Memory Graphs"]
        D3A["AriGraph\n(episodic + semantic memory)"]
        D3B["Zep / Graphiti\n(temporal KG memory benchmarks)"]
        D3C["REMem\n(episodic recollection + reasoning)"]
    end

    subgraph D4["Direction 4: Decision Provenance as First-Class Requirement"]
        D4A["Decision provenance research\n(accountability across pipelines)"]
        D4B["W3C PROV standard"]
        D4C["OpenLineage\n(practical lineage standards)"]
    end

    D1 --> D2
    D2 --> D3
    D3 --> D4
```

### Direction 1: From "static KG" to "temporal + provenance + context-aware KG"

- Academic "Context Graph" definition and reasoning paradigm (CGR³) ([arXiv][1])
- Temporal KG surveys show this has been an active research thread for several years, focused on modeling facts that change over time ([arXiv][18])

### Direction 2: From "RAG chunks" to "structured retrieval over graphs"

- GraphRAG (Microsoft Research) + LazyGraphRAG (cost-quality scaling) ([arXiv][24])
- Broader GraphRAG survey literature (2025) plus follow-on work like filtering/integration techniques ([arXiv][17])
- Efficiency work like ReMindRAG (LLM-guided KG traversal with cost-efficiency focus) ([arXiv][25])

### Direction 3: Agent "world models" and episodic memory graphs

- AriGraph (episodic + semantic memory graphs; code available) ([arXiv][20])
- Zep/Graphiti (temporal KG memory layer; benchmarks) ([arXiv][2])
- REMem (episodic recollection + reasoning over a memory graph) ([OpenReview][21])

### Direction 4: Decision provenance as a first-class requirement

- "Decision provenance" research motivates provenance for accountability across pipelines/systems
- Standardization anchors (W3C PROV) + practical lineage standards (OpenLineage) ([W3C][6])

---

## 7) Gaps and unsolved problems

If you want to do research or build something defensible, these are the most valuable gaps:

### Gap 1: Reliable graph construction from messy reality

Entity/relation extraction + dedup + schema alignment is still brittle:

- Aliasing ("Sam Altman" vs "Samuel Altman")
- Contradictory facts
- Implicit events
- Ambiguous time ranges

### Gap 2: "Truth maintenance" with time and provenance

Once you store multiple claims with different sources and time validity, you need:

- Conflict resolution policies
- Trust scoring
- Query-time selection rules ("what should the agent treat as true?")

### Gap 3: Context selection is still more art than science

Even with a context graph, you must choose:

- Which subgraph to retrieve
- How big it can be (token budget)
- How to summarize without losing critical constraints

GraphRAG/LazyGraphRAG are steps, but context assembly is a big open space ([arXiv][24]).

### Gap 4: Decision traces that are useful and safe

The hard part is not "logging everything," it's:

- What is the **minimal** trace that supports auditing/debugging
- Without leaking sensitive info
- While staying robust to prompt injection / tool manipulation

### Gap 5: Evaluation is underdeveloped and fragmented

We have benchmarks (DMR/LongMemEval in Zep's work; episodic memory benchmarks emerging), but:

- Cross-domain, real enterprise eval is still immature
- "Context correctness" and "decision trace quality" are hard to measure ([arXiv][2])

### Gap 6: Interoperability — no shared "context graph schema"

We have standards for provenance (PROV) and lineage events (OpenLineage), but there is no widely adopted standard for:

- Agent intents/goals
- Tool-call semantics
- Memory episodes
- Reasoning trace structures

That's a real product and standards opportunity.

| Gap | Status | Existing Partial Solutions |
|---|---|---|
| Graph construction from messy data | Active research, still brittle | spaCy, GLiNER, LLM extraction |
| Truth maintenance with time + provenance | Partially addressed | Bi-temporal models (Graphiti), trust scoring |
| Context selection (what to retrieve) | More art than science | GraphRAG, LazyGraphRAG, ReMindRAG |
| Safe + useful decision traces | Open problem | LangSmith, Langfuse (logging); PROV (schema) |
| Evaluation benchmarks | Immature for enterprise | DMR, LongMemEval (Zep) |
| Shared context graph schema / interoperability | No standard exists yet | W3C PROV, OpenLineage (partial) |

---

## 8) Who is building what

### Open source / platform implementations

| Organization | Product | What They Build |
|---|---|---|
| Microsoft Research | GraphRAG, LazyGraphRAG | Graph index over corpora; community summaries; cost-quality scaling |
| Neo4j | GraphRAG tooling + Agent Memory | KG Builder pipeline + short/long/reasoning memory system |
| Zep | Graphiti (open source) | Temporally-aware KG engine; memory layer; benchmarks (DMR, LongMemEval) |
| TrustGraph | TrustGraph platform | Open-source "context harness" / context graph platform for agents |
| LangChain | LangSmith | LLM tracing + OpenTelemetry integration |
| Langfuse | Langfuse | Open-source LLM observability/tracing |
| DataHub (LinkedIn) | DataHub | Open-source metadata platform with real-time metadata graph |
| OpenLineage + Marquez | OpenLineage standard | Lineage event collection and storage (governance-grade context) |

### Enterprise KG vendors pushing "KG + GenAI"

| Vendor | Approach |
|---|---|
| Stardog | Pushes "LLM + Knowledge Graph" fusion as enterprise GenAI architecture; emphasizes grounding and policy invariants beyond vector DBs ([Stardog][26]) |
| Atlan | "Active metadata graph" framing; context graphs for governance + lineage + decision traces ([Atlan][4]) |

### Academic / research labs

| Lab | Focus |
|---|---|
| Microsoft Research | GraphRAG line of research ([Microsoft][16]) |
| AIRI Institute | AriGraph code repo ([GitHub][27]) |
| Broader academic community | Temporal/contextual KGs and KG reasoning (large sustained body of work) ([arXiv][18]) |

---

## 9) A crisp working definition

If your focus is **agents + intent + decision tracing**, a good working definition is:

> **A context graph is a temporally-aware, provenance-rich graph memory that connects:**
> - the user's **intent/goals**,
> - the agent's **observations and retrieved evidence**,
> - the agent's **actions/tool calls**,
> - the resulting **decisions/outcomes**,
> - with links back to **sources, permissions, and lineage**,
>
> so the system can retrieve the right context _and_ explain "why" it did what it did.

This aligns with:

- The academic push to add context like time/provenance to KG reasoning ([arXiv][1])
- The agent-memory push to store episodic + semantic memory plus traces ([arXiv][2])

---

## 10) Practical starter map of tools

If your goal is to quickly build intuition, review in this order:

| Priority | Tool / Resource | Why |
|---|---|---|
| 1 | **Microsoft GraphRAG** (paper + repo) | The "graph over corpora" story; best starting point for structured retrieval |
| 2 | **Zep / Graphiti** | Temporal memory graphs and "dynamic enterprise context"; benchmarks included |
| 3 | **Neo4j Agent Memory** | "Short/long/reasoning memory" + decision traces as first-class data |
| 4 | **W3C PROV** + **OpenLineage** | How provenance/lineage are modeled in interoperable, standard ways |
| 5 | **LangSmith (OpenTelemetry)** or **Langfuse** | Tracing the agent pipeline end-to-end; practical observability |

**Choose your focus area to tailor a concrete research + build plan:**

- **Enterprise copilots** — data governance + permissions heavy
- **Personal agents** — memory + personalization heavy
- **Decision support** — auditability heavy
- **Scientific/analyst tooling** — GraphRAG + synthesis heavy
- **Autonomous agents** — planning + episodic memory heavy

---

## References

[1]: https://arxiv.org/abs/2406.11160 "Xu et al. (2024) — Context Graph [arXiv:2406.11160]"
[2]: https://arxiv.org/abs/2501.13956 "Zep: A Temporal Knowledge Graph Architecture for Agent Memory [arXiv:2501.13956]"
[3]: https://github.com/neo4j-labs/agent-memory "GitHub — neo4j-labs/agent-memory: A graph-native memory system for AI"
[4]: https://atlan.com/know/what-is-a-context-graph/ "Atlan — Context Graph: Definition, Architecture, and Implementation Guide"
[5]: https://neo4j.com/blog/developer/graphiti-knowledge-graph-memory/ "Neo4j Blog — Graphiti: Knowledge Graph Memory for an Agentic World"
[6]: https://www.w3.org/TR/prov-overview/ "W3C — PROV-Overview"
[7]: https://deepwiki.com/neo4j-labs/agent-memory/3.1.3-reasoning-memory "DeepWiki — Reasoning Memory | neo4j-labs/agent-memory"
[8]: https://microsoft.github.io/graphrag/ "Microsoft GraphRAG — Welcome"
[9]: https://github.com/trustgraph-ai/trustgraph "GitHub — trustgraph-ai/trustgraph: Graph powered context harness for AI"
[10]: https://neo4j.com/blog/developer/modeling-agent-memory/ "Neo4j Blog — Modeling Agent Memory"
[11]: https://docs.langchain.com/langsmith/trace-with-opentelemetry "LangChain Docs — Trace with OpenTelemetry"
[12]: https://langfuse.com/docs/observability/overview "Langfuse — LLM Observability and Application Tracing (Open Source)"
[13]: https://github.com/microsoft/graphrag "GitHub — microsoft/graphrag: A modular graph-based Retrieval-Augmented Generation"
[14]: https://www.microsoft.com/en-us/research/blog/lazygraphrag-setting-a-new-standard-for-quality-and-cost/ "Microsoft Research Blog — LazyGraphRAG: Setting a new standard for quality and cost"
[15]: https://github.com/neo4j/neo4j-graphrag-python "GitHub — Neo4j GraphRAG Package for Python"
[16]: https://www.microsoft.com/en-us/research/project/graphrag/publications/ "Microsoft Research — Project GraphRAG Publications"
[17]: https://arxiv.org/abs/2501.00309 "Retrieval-Augmented Generation with Graphs (GraphRAG) Survey [arXiv:2501.00309]"
[18]: https://arxiv.org/abs/2403.04782 "A Survey on Temporal Knowledge Graph: Representation Learning and Reasoning [arXiv:2403.04782]"
[19]: https://github.com/getzep/graphiti "GitHub — getzep/graphiti: Build Real-Time Knowledge Graphs for AI Agents"
[20]: https://arxiv.org/abs/2407.04363 "AriGraph: Learning Knowledge Graph World Models with Episodic Memory for LLM Agents [arXiv:2407.04363]"
[21]: https://openreview.net/forum?id=fugnQxbvMm "OpenReview — REMem: Reasoning with Episodic Memory in Language Agent"
[22]: https://docs.datahub.com/docs/introduction "DataHub — Introduction"
[23]: https://openlineage.io/ "OpenLineage — Home"
[24]: https://arxiv.org/abs/2404.16130 "From Local to Global: A Graph RAG Approach to Query-Focused Summarization [arXiv:2404.16130]"
[25]: https://arxiv.org/abs/2510.13193 "ReMindRAG: Low-Cost LLM-Guided Knowledge Graph Traversal for Efficient RAG [arXiv:2510.13193]"
[26]: https://www.stardog.com/blog/how-ai-uses-stardog/ "Stardog — How AI Uses Stardog"
[27]: https://github.com/AIRI-Institute/AriGraph "GitHub — AIRI-Institute/AriGraph"
