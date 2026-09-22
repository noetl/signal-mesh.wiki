# Scope and Non-Goals

**Read this page before quoting any other one as evidence.** The architecture is
argued; most of it is not yet demonstrated at scale.

**Pages:** [Home](Home) · [Architecture Blueprint](Architecture-Blueprint) · [Concepts](Concepts) · [EHDB Integration](EHDB-Integration) · [Getting Started](Getting-Started)

> Source of truth: [blueprint §10](https://github.com/noetl/signal-mesh/blob/main/docs/architecture/a2a-signal-mesh-blueprint.md)
> and [spec §11 — *"What the POC does NOT prove"*](https://github.com/noetl/signal-mesh/blob/main/docs/spec/a2a-react-signal-mesh.md).

---

## Committed to

- Tiered reduction where each tier reads only the tier below, at a **named**
  watermark.
- Every signal, reasoning trace, aggregate and verdict being an **event**.
- Agent context as a **pure fold**; agents holding no durable state.
- **A2A** for discovery (Agent Card) and for inter-tier work (Task).
- **Postgres untouched**; the knowledge base scoped to platform context.
- Flag-gated, **shadow-first** rollout.

## Deliberately NOT committed to

| Open | Why it is open |
| :-- | :-- |
| **A transport choice** | JSON-RPC, gRPC and HTTP+JSON are all valid A2A bindings. Recommended default: HTTP+JSON, to match the existing relay style |
| **A specific reasoner** | Arithmetic, a small local model, or a hosted one — per-tier configuration |
| **Dynamic child-playbook selection** | ⚠ Selecting a child playbook by a runtime-computed path is **not demonstrated anywhere in the tree today**. Treat it as an open question, not a capability |
| **A storage layout for per-agent streams** | The O(prefix) constraint is named; the solution is not picked |
| **Cross-region behaviour** | The multi-region work is a separate track |
| **Back-pressure** | Unresolved. Recommended default: bound the **collector**, not the agents — a dropped signal must be visible as a **gap**, never as a silently smaller denominator |

---

## ⚠⚠ What the POC does **not** prove

The proof-of-concept demonstrates the cascade and its replayability. It does
**not** demonstrate:

1. **Durability** — the POC's log is in-memory.
2. **Real A2A transport** — Agent Cards and Tasks are the data model only; no
   HTTP, no auth, no third-party interop.
3. **Scale** — 6 devices and 4 agents. The O(prefix) problem is *described*, not
   solved or measured.
4. **Model quality** — the default reasoner is arithmetic.
5. **Concurrency** — the cascade is single-threaded; ordering, contention and
   partial failure between tiers are untested.
6. **EHDB integration** — the POC mirrors the event/fold contract; it does not
   call the engine.
7. **Playbook execution** — the orchestration mapping is a design claim.
8. **Backpressure or failure injection** — every append succeeds.

> 🚧 **Each of these eight is now a milestone** in the
> [production implementation scope](https://github.com/noetl/signal-mesh/blob/main/docs/production-implementation-plan.md)
> ([PR #1](https://github.com/noetl/signal-mesh/pull/1)), with a design, acceptance criteria, the flag that gates it,
> entry/exit, blast radius and rollback. Still a plan - nothing built.

---

## Why this page exists as its own page

Because the limits are the part people skip.

A design document that argues a shape well is easy to mistake for evidence that
the shape works, and the distance between those two is where the cost lands.
Splitting the limits out of the blueprint — rather than leaving them as a
closing section — is a small structural bet that they get read.

The same discipline runs through the repository: the demo is deterministic so a
changed number is a real change, the population-weighting test uses deliberately
uneven fixtures so it cannot pass against the bug it guards, and
[`tests/target_hygiene.rs`](https://github.com/noetl/signal-mesh/blob/main/tests/target_hygiene.rs) exists because a build
that is green on every developer's machine and broken on every clean checkout is
a thing that actually happened here.

---

## Operational status

| | |
| :-- | :-- |
| **Deployed** | nothing |
| **Enabled** | nothing — `NOETL_SIGNAL_MESH` is unset, and only the exact string `"true"` arms it |
| **Writes to Postgres** | none, ever |
| **Executes generated code** | no |
| **CI** | fmt · target hygiene · test · clippy `-D warnings` · a run of the demo — [https://github.com/noetl/signal-mesh/actions](https://github.com/noetl/signal-mesh/actions) |
