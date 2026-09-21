# Architecture Blueprint

**Audience:** the team. You should be able to read this page and understand the
whole architecture without opening a source file.

> 📐 **Source of truth:** [`docs/architecture/a2a-signal-mesh-blueprint.md`](https://github.com/noetl/signal-mesh/blob/main/docs/architecture/a2a-signal-mesh-blueprint.md)
> in the repository. This page carries the diagrams and the load-bearing rules;
> the repo document carries the full prose. Where the two disagree, the repo
> document wins — and the
> [implementation spec](https://github.com/noetl/signal-mesh/blob/main/docs/spec/a2a-react-signal-mesh.md) beats both,
> because it is the one checked against code.

**Pages:** [Home](Home) · [Concepts](Concepts) · [EHDB Integration](EHDB-Integration) · [Scope and Non-Goals](Scope-and-Non-Goals) · [Getting Started](Getting-Started)

---

## 1. The problem in one paragraph

Thousands of devices emit thousands of signals. No single model can reason over
all of them, and no single number is meaningful without knowing how it was
reached. So we build a **hierarchy of small reasoners**: each one looks at a
narrow slice, decides something, and publishes a reduced value for the tier
above. The top of the hierarchy emits **one number and one boolean** — a
numerical definition-function of everything reasoned below it. Every step is an
event, so the answer can be replayed and audited rather than trusted.

---

## 2. The topology

```mermaid
flowchart TB
    subgraph EDGE["Edge — thousands of devices"]
        D1["device 01<br/>temp"]
        D2["device 02<br/>vibration"]
        D3["device N<br/>pressure"]
    end

    subgraph COLL["Collectors — sharded by device / region"]
        C1["collector shard A"]
        C2["collector shard B"]
    end

    subgraph T0["Tier 0 — raw ReAct agents, one per device or signal class"]
        A1["agent: temp<br/>observe -> reason -> act"]
        A2["agent: vibration<br/>observe -> reason -> act"]
        A3["agent: pressure<br/>observe -> reason -> act"]
    end

    subgraph T1["Tier 1 — specialized aggregators"]
        B1["agent: site-health<br/>weighted mean"]
        B2["agent: asset-risk<br/>max"]
    end

    subgraph T2["Tier 2 — synthesizer"]
        S["top agent<br/>numeric definition-function"]
    end

    OUT(["VERDICT<br/>one number + one boolean"])

    D1 --> C1
    D2 --> C1
    D3 --> C2
    C1 --> A1
    C1 --> A2
    C2 --> A3
    A1 --> B1
    A2 --> B1
    A3 --> B2
    B1 --> S
    B2 --> S
    S --> OUT

    EHDB[("EHDB event log<br/>D1 — signals, traces, aggregates")]
    C1 -.append.-> EHDB
    A1 -.append + bounded read.-> EHDB
    B1 -.append + bounded read.-> EHDB
    S  -.append + bounded read.-> EHDB
```

⚠ **Read the dotted lines as the real data path.** The solid arrows show logical
flow, but no tier calls another tier for *data* — every tier **appends to the
log and reads from the log**. A2A Tasks (§4) carry the *request*; the log
carries the *answer*. That separation is what makes the whole thing replayable.

---

## 3. Component responsibilities

| Component | Owns | Explicitly does NOT own |
| :-- | :-- | :-- |
| **Device** | Producing a reading | Any notion of tiers, agents or thresholds |
| **Collector** | Ingest, shard assignment, backpressure, appending `signal.observed` | Interpretation. A collector never reasons |
| **Tier-0 agent** | Local reasoning over ONE device or signal class; emitting a reduced value + its population weight | Cross-class correlation |
| **Aggregator tier** | Reducing its children's aggregates; nothing else | Reading raw signals. An aggregator that touches raw signals has skipped a tier and broken the weights |
| **Synthesizer** | The final reduction, the threshold, and the boolean | Reasoning about individual devices |
| **EHDB (D1)** | The event log: signals, reasoning traces, aggregates, verdicts | Deciding anything |
| **Knowledge base (D6 vector)** | Platform context an agent can retrieve | User documents — see §8 |
| **noetl playbooks** | Orchestration, fan-out, special-case handling | The steady-state cascade, which is event-driven |

⚠ The single most important rule in this table: **each tier reduces only the
tier directly below it.** Skipping a tier silently corrupts the population
weights, and the result looks entirely reasonable (§7).

---

## 4. Where A2A fits

A2A is how agents **find each other and ask each other for work**. It is not how
the data travels.

```mermaid
flowchart LR
    subgraph DISCOVERY["Discovery — who exists, what can they do"]
        CARD["Agent Card<br/>/.well-known/agent-card.json"]
        CAT[("noetl catalog<br/>POST /api/catalog/register")]
        CARD <-->|same content, two surfaces| CAT
    end

    subgraph WORK["Work — the stateful unit between tiers"]
        TASK["A2A Task<br/>id, from, to, state"]
    end

    UP["tier N agent<br/>(dispatcher)"]
    DOWN["tier N-1 agent<br/>(sub-agent)"]

    UP -->|reads card to find a skill| CARD
    UP -->|submits Task 'give me your value as of W'| TASK
    TASK --> DOWN
    DOWN -->|appends its aggregate| LOG[("EHDB log")]
    UP -->|bounded read at W| LOG
```

**Agent Card = capability registration.** A JSON document declaring identity,
skills, endpoint and auth. Served at **`/.well-known/agent-card.json`** (RFC
8615). In our mesh it is registered in the **noetl catalog**, and the well-known
path is a projection of that entry — one source of truth, two surfaces.

**Task = the stateful unit moving between tiers.** A tier-N agent submits a Task
to a tier-(N-1) agent meaning *"produce your value as of watermark W"*.

A2A defines **eight** task states:

```mermaid
stateDiagram-v2
    [*] --> submitted
    submitted --> working
    working --> completed
    working --> failed
    working --> canceled
    working --> rejected
    working --> input_required
    working --> auth_required
    input_required --> working : input
    auth_required --> working : credential
    completed --> [*]
    failed --> [*]
    canceled --> [*]
    rejected --> [*]
```

*(The two interrupted states are spelled `input-required` and `auth-required`
in A2A; the diagram uses underscores because mermaid state identifiers cannot
carry a hyphen.)*

⚠⚠ **`input-required` and `auth-required` are interrupted, not terminal.** They
resume. Treating them as failures is the most common way a dispatcher
mis-implements A2A, and it turns a recoverable pause into a lost branch of the
cascade. Terminal states are exactly four: `completed`, `failed`, `canceled`,
`rejected`.

Protocol version in use: **A2A 1.0.0**. Version negotiation uses `Major.Minor`;
the patch number is excluded.

More on the data model: [Concepts](Concepts).

---

## 5. The cascade on a single signal

```mermaid
sequenceDiagram
    participant DEV as Device
    participant COL as Collector
    participant LOG as EHDB log (D1)
    participant T0 as Tier-0 agent
    participant T1 as Tier-1 aggregator
    participant TOP as Synthesizer

    DEV->>COL: reading (value, device_seq)
    COL->>LOG: append signal.observed
    Note over LOG: watermark W0 = log head

    TOP->>T1: A2A Task (as of W)
    T1->>T0: A2A Task (as of W0)
    Note over T0: ReAct turn
    T0->>LOG: bounded read up to W0
    T0->>LOG: append agent.reasoned (observe)
    T0->>LOG: append agent.reasoned (reason)
    T0->>LOG: append agent.reasoned (act)
    T0->>LOG: append aggregate.emitted (value, population, W0)
    T0-->>T1: Task completed
    Note over LOG: watermark advances: W1 = log head

    T1->>LOG: bounded read up to W1
    T1->>LOG: append agent.reasoned x3
    T1->>LOG: append aggregate.emitted (value, population, W1)
    T1-->>TOP: Task completed
    Note over LOG: watermark advances: W2 = log head

    TOP->>LOG: bounded read up to W2
    TOP->>LOG: append verdict.synthesised (value, boolean, threshold)
```

⚠⚠ **The watermark advances per tier, and it must.** A single global watermark
for the whole cascade is the obvious design and it is wrong: tier-0 emits its
aggregates at sequences *above* the entry watermark, so every tier above reads a
prefix that structurally cannot contain them — and reduces zero inputs to `0.0`,
confidently, with no error anywhere. Each tier therefore reads at the log head
**as of the moment the tier below finished**, and records that watermark on its
aggregate.

Determinism survives because the watermark is **named**, not "latest". Within a
tier, all agents share one watermark, so siblings cannot see each other's output
and the tier is order-independent.

---

## 6. Determinism and replay

Three properties, and each one is load-bearing:

1. **Everything is an event.** Not just the signals — the *reasoning traces* and
   the *aggregates* too. This is the difference between replaying a decision and
   merely having logged it.
2. **Context is a pure fold.** An agent's working context is
   `fold(events, up_to_seq)` — a pure function. No clock, no I/O, no
   hash-ordered output. Each of those would let the same input produce a
   different context.
3. **Cross-tier reads are bounded.** A tier never asks for "latest". It names a
   watermark, and the fold reports how far behind that watermark it actually
   got.

⚠ **Staleness is reported, never hidden.** An agent that cannot distinguish "I
read everything" from "I read what happened to exist" will publish a confident
aggregate over a partial prefix.

Mechanics, types and the forward-compatibility requirement:
[EHDB Integration](EHDB-Integration).

---

## 7. Scalability — thousands × thousands

| Concern | Approach |
| :-- | :-- |
| **Fan-out** | Agents are materialised at runtime by playbook fan-out over a computed list. The number of children is never fixed at authoring time |
| **Sharding** | Collectors shard by device/region; a tier-0 agent is pinned to the shard owning its devices, so its fold is engine-local |
| **Statelessness** | An agent holds **no durable state**. Its entire context is derivable from the log by folding. Any node can run any agent; a restarted agent re-folds and continues |
| **Upward bandwidth** | A tier passes `(value, population, watermark)` — **not** its inputs. Upward traffic is O(agents), not O(signals) |
| **Read cost** | ⚠ **The real constraint.** A fold is O(prefix). If every agent folds one shared log, total work is quadratic in agents. Production needs per-agent streams or an indexed prefix so each agent folds only its own slice |
| **Backpressure** | Bound the **collector**, not the agents. A dropped signal must be visible as a gap, never as a silently smaller denominator |

⚠⚠ The most dangerous scaling bug is arithmetic, not infrastructure — see
[Concepts § Population](Concepts#population--the-weighting-trap).

---

## 8. Safety and gates

| Gate | Rule |
| :-- | :-- |
| **Knowledge base scope** | The D6 vector tier carries **platform context only**. User documents are not ingested |
| **Generated steps** | Special-case handling may *propose* steps. Proposals are validated and counted; **generated code is not executed** |
| **Authoritative store** | Postgres remains authoritative and is never written by the mesh. The mesh appends to the event log only |
| **Arming** | Every capability is flag-gated and off by default. Only the exact string `"true"` arms a flag |
| **Card trust** | An Agent Card with no declared security scheme is not publishable outside the cluster |
| **Determinism** | The default reasoner is deterministic. A model-backed reasoner is flag-gated, and no test asserts on the model path |

The pattern throughout is **shadow first, enforce deliberately**: a new check is
introduced counting and reporting, and promoted to refusing as a separate,
reversible step.

The per-flag defaults and revert paths are the flag matrix in
[the spec §9](https://github.com/noetl/signal-mesh/blob/main/docs/spec/a2a-react-signal-mesh.md).

---

## 9. What exists today vs what is new

```mermaid
flowchart TB
    subgraph HAVE["Already in the tree — reused, not rebuilt"]
        direction TB
        H1["D1 event log — append-only, sequenced"]
        H2["pure fold + canonical digest"]
        H3["ReadConsistency — strong / bounded / exact"]
        H4["D6 vector tier"]
        H5["noetl catalog register"]
        H6["playbook fan-out over a runtime value"]
        H7["runtime-chosen model via mcp tool"]
        H8["sharding + placement + membership"]
        H1 --- H2 --- H3 --- H4
        H5 --- H6 --- H7 --- H8
    end
    subgraph NEW["Genuinely new for the mesh"]
        direction TB
        N1["mesh event kinds — signal / reasoned / aggregate / verdict"]
        N2["tier reduction + population weighting"]
        N3["per-tier watermark cascade"]
        N4["Agent Card to catalog projection"]
        N5["A2A Task transport"]
        N6["per-agent stream partitioning"]
        N1 --- N2 --- N3
        N4 --- N5 --- N6
    end
    HAVE --> NEW
```

**Reused, not rebuilt:** the event log, the fold contract, the read-consistency
vocabulary, the catalog as a registration carrier, playbook fan-out, and the
sharding/placement primitives. The mesh is mostly *composition*.

**Genuinely new:** the mesh event kinds, the tier reduction with population
weighting, the per-tier watermark cascade, the Agent-Card↔catalog projection,
real A2A transport, and per-agent stream partitioning.

---

## 10. Scope, non-goals, and the honest limits

Moved to its own page so it is hard to skip:
**[Scope and Non-Goals](Scope-and-Non-Goals)**.

---

## 11. Glossary

See [Concepts § Glossary](Concepts#glossary).

---

## 12. Related

- [`docs/architecture/a2a-signal-mesh-blueprint.md`](https://github.com/noetl/signal-mesh/blob/main/docs/architecture/a2a-signal-mesh-blueprint.md) — this page's source of truth
- [`docs/spec/a2a-react-signal-mesh.md`](https://github.com/noetl/signal-mesh/blob/main/docs/spec/a2a-react-signal-mesh.md) — the implementation spec, POC and evidence
- ReAct — Yao et al., arXiv:2210.03629 (ICLR 2023)
- HAMMR — Castrejon et al., arXiv:2404.05465 (NeurIPS 2024 Workshop): a dispatcher ReAct agent whose actions are themselves ReAct agents
- A2A specification — <https://a2a-protocol.org/latest/specification/>
