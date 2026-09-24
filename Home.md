# signal-mesh

A tiered **A2A / ReAct** agent mesh over an [EHDB](https://github.com/noetl/ehdb)-shaped
event log.

Thousands of devices emit thousands of signals. No single model can reason over
all of them, and no single number is meaningful without knowing how it was
reached. So the mesh is a **hierarchy of small reasoners**: each looks at a
narrow slice, decides something, and publishes a reduced value for the tier
above. The top emits **one number and one boolean** — and because every step is
an event, that answer can be replayed and audited rather than trusted.

⚠ **A POC that now runs, in isolation.** As of 2026-09-24 the MVP (M1 store +
M2 A2A transport + M9 metrics) is deployed to the cluster in its **own
`signal-mesh` namespace**, with its own PVC, its own dataset and its own token
— it shares nothing with the NoETL platform and touches no platform data. It
executes no generated code.

⚠⚠ **Deployed is not enabled.** The running instance serves an Agent Card and
metrics. The reasoning capabilities that make the mesh interesting — escalation
(M10), correlation (M11), failure semantics (M12) — are **not armed and not
reachable over HTTP**; see
[Implementation Status](Implementation-Status). Before quoting any page here as
evidence, read [Scope and Non-Goals](Scope-and-Non-Goals).

---

## Where things live

**This wiki is the readable front door. The repository is the source of truth.**
Every page here links into it; where a page and a repo document disagree, the
repo document is the one that was checked against code.

| | |
| :-- | :-- |
| 📐 [https://github.com/noetl/signal-mesh/blob/main/docs/architecture/a2a-signal-mesh-blueprint.md](https://github.com/noetl/signal-mesh/blob/main/docs/architecture/a2a-signal-mesh-blueprint.md) | **The blueprint.** The full team reference, in the repo. |
| 🔬 [https://github.com/noetl/signal-mesh/blob/main/docs/spec/a2a-react-signal-mesh.md](https://github.com/noetl/signal-mesh/blob/main/docs/spec/a2a-react-signal-mesh.md) | **The implementation/proof spec.** `file:line` grounding, the flag matrix, the open forks, and §11 *"what the POC does NOT prove"*. |
| 🚧 [https://github.com/noetl/signal-mesh/blob/main/docs/production-implementation-plan.md](https://github.com/noetl/signal-mesh/blob/main/docs/production-implementation-plan.md) | **The production scope.** How this POC becomes deployable: M1-M9, each flag-gated and default-off. Plan only - nothing built. |
| 🦀 [https://github.com/noetl/signal-mesh](https://github.com/noetl/signal-mesh) | The crate. `cargo run --bin signal-mesh-demo`. |

---

## Pages

| Page | Read it for |
| :-- | :-- |
| [Architecture Blueprint](Architecture-Blueprint) | **Start here.** The topology, where A2A fits, the cascade, and what is reused vs genuinely new — five diagrams and the rules that hold them together. |
| [Concepts](Concepts) | A2A Agent Card and Task, ReAct, tiers, watermarks, population weighting. The vocabulary every other page assumes. |
| [EHDB Integration](EHDB-Integration) | Event kinds, the pure fold, bounded reads, staleness, and the library pin. |
| [Scope and Non-Goals](Scope-and-Non-Goals) | What is committed to, what is deliberately open, and the eight things the POC does **not** prove. |
| [Getting Started](Getting-Started) | Clone, run the demo, read its output, run the tests. |
| [Implementation Status](Implementation-Status) | What exists in the crate, what is only designed, and — separately — what is **reachable in a deployment**. |

---

## The one-paragraph version

Signals land in an append-only log. A **tier-0** agent folds its own slice of
that log **up to a named watermark**, runs a ReAct turn (`observe` → `reason` →
`act`), and appends an aggregate carrying its value, the **population** it
summarises, and the watermark it read at. The tier above reduces only *that*
tier's aggregates, at its own watermark, and so on to the synthesizer. **No tier
calls another tier for data** — A2A Tasks carry the request, the log carries the
answer. That separation is what makes the whole thing replayable.

---

## Two traps worth knowing before you read anything else

⚠⚠ **A single global watermark for the whole cascade is wrong.** It is the
obvious design. Tier 0 emits its aggregates at sequences *above* the entry
watermark, so every tier above reads a prefix that structurally cannot contain
them — and reduces zero inputs to `0.0`, confidently, with no error anywhere.
The watermark must advance **per tier**. The POC found this the hard way; see
[Architecture Blueprint § The cascade](Architecture-Blueprint#5-the-cascade-on-a-single-signal).

⚠⚠ **A correlator's population is a union, not a sum.** Three branches
watching the same workstation each report a population of 1. Summing gives 3 —
so the correlator believes it has three independent observations when it has
one host seen three ways, and it is *most* wrong exactly when the branches
agree. The weights have to move to identities too, or the same double-count
reappears one level down. See
[Implementation Status § M11](Implementation-Status#m11--the-correlation-tier).

⚠⚠ **A missing child shrinks the denominator with no symptom.** Drop one of
three children reporting similar values and a weighted mean moves a fraction of
a percent: the verdict is wrong *in kind, not in magnitude*, so no tolerance on
the number can catch it. That is why M12 adds a marker rather than a threshold.
See [Implementation Status § M12](Implementation-Status#m12--failure-semantics).

⚠⚠ **A tier must pass the summed population, not its child count.** Pass the
child count and a weighted mean silently becomes a plain mean of means one tier
up. **The error is invisible whenever the populations happen to be equal** —
which is exactly what a tidy test fixture makes them. See
[Concepts § Population](Concepts#population--the-weighting-trap).

---

## Where it goes next

There is a **production implementation scope**:
[`docs/production-implementation-plan.md`](https://github.com/noetl/signal-mesh/blob/main/docs/production-implementation-plan.md)
(opened as [PR #1](https://github.com/noetl/signal-mesh/pull/1)). It turns each of the eight *"does NOT prove"* items in
[Scope and Non-Goals](Scope-and-Non-Goals) into a milestone with a design,
acceptance criteria, **the flag that gates it**, entry/exit, blast radius and
rollback - plus a dependency graph, a flag matrix, eight open forks, and a
falsifiable capacity target.

⚠ **It is a plan. Nothing in it is built, deployed, or enabled.**

**The MVP cut** is deliberately small: real EHDB persistence + a real Agent Card
and Task lifecycle over the wire + operability, over a **fixed** tier set with
the deterministic reasoner and `Strong` reads. That is the smallest slice where
the mesh is *real* rather than *more* - answers survive a restart, and another
system can discover and ask for one.

⚠⚠ **Writing it falsified something on these pages.** [EHDB
Integration](EHDB-Integration#arming) and the spec both present
`NOETL_EHDB_READ_CONSISTENCY` and `NOETL_EHDB_MAX_STALENESS_MS` as existing
platform knobs to reuse. **Neither string exists anywhere in `noetl/ehdb` or
`noetl/server`** - the *type* and the pure resolvers are real, but nothing reads
configuration into them. So that milestone has to *introduce* the knob, in ehdb,
rather than consume one. The plan's section 2.3 carries the correction; these
pages get theirs in that milestone's own change set, so they do not start
claiming a knob that still does not exist.

---

*Wiki last refreshed: 2026-09-21.*
