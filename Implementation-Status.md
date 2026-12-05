# Implementation Status

What actually exists in the crate, what is only designed, and — separately —
what is **reachable in a running deployment**. Those last two are different
questions, and conflating them is how a capability gets cited before it can
fire.

⚠ Updated 2026-12-04. Where this page and
[the production plan](https://github.com/noetl/signal-mesh/blob/main/docs/production-implementation-plan.md)
disagree, the plan is the one checked against code.

---

## Milestones

| M | What | In the crate | Reachable in a deployment |
| :-- | :-- | :-- | :-- |
| **M1** | EHDB persistence (`EhdbStore`, checkpoints, restart survival) | ✅ merged | ✅ via `NOETL_SIGNAL_MESH_STORE` |
| **M2** | Real A2A transport — Agent Card, 8 task states, bearer auth | ✅ merged | ✅ via `NOETL_SIGNAL_MESH_A2A` |
| **M3** | Read consistency (consume ehdb's knob; fire the previously inert gate) | ✅ merged (#12) | ✅ via `NOETL_SIGNAL_MESH_FRESHNESS`, off by default |
| **M9** | Operability — store counters, `/metrics`, deployment spec | ✅ merged | ✅ |
| **M10** | Event-driven escalation (severity bands, dedupe, backpressure) | ✅ merged (#7) | 🔵 wired in #11 — `POST /mesh/escalate`, off by default |
| **M11** | Correlation tier (multi-branch, union population) | ✅ merged (#8) | 🔵 wired in #11 — via `POST /mesh/cascade`, off by default |
| **M12** | Failure semantics (coverage, degraded marker) | ✅ merged (#9) | 🔵 wired in #11 — on the cascade response, off by default |
| M4–M8 | Model reasoner, per-agent streams, concurrency, scale proof, playbook execution | ⛔ design only | ⛔ |

### What is actually running (verified 2026-09-24)

A single replica in namespace `signal-mesh` on the GKE cluster, up 14h,
deployed **by digest**, with its own 1Gi PVC (`signal-mesh-store`) and a
ClusterIP on 8787 (A2A) / 9797 (metrics). Its environment:

```
NOETL_SIGNAL_MESH=true
NOETL_SIGNAL_MESH_STORE=ehdb
NOETL_SIGNAL_MESH_STORE_ROOT=/data/mesh
NOETL_SIGNAL_MESH_CHECKPOINT_SECS=30
NOETL_SIGNAL_MESH_A2A=serve
NOETL_SIGNAL_MESH_A2A_TOKEN_FILE=/etc/signal-mesh/token
```

⚠ Note what is **not** in that list: no escalation, correlation or coverage
flag, because those arms do not exist as env vars yet. The instance serves a
card and metrics; it does not yet run a cascade over HTTP.

**Everything is flag-gated and default-off.** Only the exact string `"true"`
arms a flag — the house convention, so arming is deliberate and reversible.

### ⚠ Why "in the crate" and "reachable" are separate columns

All three merged to `main` on 2026-09-24 and **none of them is reachable**.

This page previously said they would become reachable "when the `/mesh/*`
routes land". Those routes have landed. **The prediction was wrong**, and
wrong in a predictable way: they were written *before* M10, M11 and M12
existed, so landing them could not have wired capabilities that did not yet
exist.

That gap is what **PR #11** closed, as its own increment: a route, three env
reads, and the arms threaded through `serve.rs`. It merged on 2026-09-24:

| | reachable | arm |
| :-- | :-- | :-- |
| `Mesh::escalate` | `POST /mesh/escalate` | `NOETL_SIGNAL_MESH_ESCALATION` |
| correlation | via `POST /mesh/cascade` | `NOETL_SIGNAL_MESH_CORRELATION` |
| coverage | on the cascade response | `NOETL_SIGNAL_MESH_COVERAGE` |

All three default **off**, and with them off the demo's output is byte-identical
to what it was before.

⚠⚠ So *"does it exist"* and *"is it on the path"* really are independent
questions — **and a merge order is not an answer to the second one.** Cite the
row, not the milestone number.

### ⚠⚠ And "reachable" is not "can ever fire"

Wiring the flags exposed the next shape of the same thing. The fixture agents
carried `severity: None` and `correlates: None`, so arming escalation would
have registered a route answering

```json
200 {"escalated": false, "armed": true, "suppressed": "nominal"}
```

**forever** — which is exactly what a healthy, correctly-quiet detector
returns. A reachable-and-inert capability ships as a feature, because its
failure mode is indistinguishable from success.

The fixture now declares its policies unconditionally (inert while the flags
are off), and a test asserts the shipped fixture *can* escalate.

A third variant appeared in the same increment: coverage was armed but the
cascade response carried no `degraded` and no `coverage`, so an armed mesh
answered a caller identically to an unarmed one. **Armed, running, and
unobservable is — from the caller's side — the same as not running.**

---

## Since 2026-09-24

The cluster snapshot above was verified on 2026-09-24 and is left as a dated
observation; this page has not re-probed the running replica.

### M3 — read consistency (#12, merged 2026-09-28)

M3 consumes ehdb's read-consistency knob and makes the previously inert
`fold::admits` gate fire. Unset `NOETL_SIGNAL_MESH_FRESHNESS` means the gate
is not consulted, exactly as before. A malformed policy **refuses to start**
rather than silently defaulting to `Strong`.

### Toolchain pin (#14, merged 2026-10-03)

`rust-toolchain.toml` pins the CI lint floor to **1.99.0**, so an unallow-listed
clippy `-D warnings` gate cannot redden `main` when `@stable` rolls on its own.
The crate's MSRV remains `rust-version = "1.82"` — that promise to consumers is
not what the pin tests.

### ehdb pin (#13, merged 2026-10-06)

M3 had shipped on a temporary `rev` pin because the needed ehdb commit landed
after v0.3.1 and no tag then contained it. #13 retires that pin in favour of
ehdb tag **v0.4.1** for both `ehdb-core` and `ehdb-l0`. The current pin is a
tag, not a rev and not a branch. ⚠ `v0.4.1` is an annotated tag: compare
`Cargo.lock` against the commit it records (`1d0a85e`), not the tag object.

---

## M11 — the correlation tier

**What it adds.** A correlator reads **multiple branches** — network, endpoint
and identity together — instead of only its own children in one signal class.

**The arithmetic trap it exists for.** Three branches watching the same
workstation each report `input_count: 1`. Summing gives **3**, so the
correlator believes it has three independent observations of three hosts when
it has one host seen three ways. It inflates its confidence *precisely when the
branches agree* — the moment the signals mean something and the error is most
expensive.

So a correlator's population is the **union of contributing identities**, which
forces the event-model change: an aggregate carries *which* identities it
summarises, not merely how many.

⚠ **The weights move too.** Reporting the union upward is not sufficient.
Weighting a branch by `input_count` reintroduces the same double-count one
level down, where a branch that saw one host a hundred times outweighs three
branches that each saw a different host once. The weight is `|identities|`.

⚠⚠ **An empty identity set is two different facts.** *"The agent ran and its
class was silent"* is a real observation; *"a pre-M11 writer carries no set at
all"* is an unknown that cannot be proven not to overlap its siblings. They are
`Some(vec![])` and `None`. The first build conflated them and refused a silent
agent as a legacy writer — the wrong cause, in the record an operator reads.
**"Absent is not zero" applies to an agent's own population exactly as it
applies to a metric.**

A silent branch also does **not** satisfy a 3-of-3 requirement: *"network AND
endpoint AND identity fired"* must not be satisfiable by two that fired and one
that said nothing.

**Observability.** The result carries `naive_sum` alongside `population`, so
`naive_sum − population` is exactly the number of double-counted identities —
the overlap is *observable rather than asserted*.

**Refusals are events.** A correlator that cannot produce a value emits **no**
aggregate but **does** emit `mesh.correlation.refused` and fails its A2A task.
Skipping silently is how a missing branch becomes an invisible hole in the
denominator one tier up.

---

## M12 — failure semantics

**What it adds.** An aggregator's `children` are its **declared** expectation.
`expected − present` is the gap; the aggregate carries it and the verdict is
marked degraded.

**Why a threshold cannot do this job.** With three children reporting similar
values, dropping one moves a weighted mean by a fraction of a percent. The
verdict is wrong **in kind, not in magnitude** — an answer about two thirds of
the fleet wearing the name of an answer about all of it. No tolerance on the
value separates those.

⚠⚠ **Withholding a child's signals does not remove it.** Every declared agent
runs each cascade, so a signal-less agent still emits a zero-`input_count`
aggregate — M11's *known-empty* case, correctly given zero weight. A declared
child is genuinely absent in exactly three situations:

1. **declared but not deployed** — topology drift;
2. **it refused at runtime** — e.g. an M11 correlator that could not correlate;
3. **it has not landed by the watermark** — the slow-child case.

Case 2 is where M11 and M12 meet, and it is the one that arises at runtime
rather than from a deployment mistake.

**Design notes.**

- `coverage: None` means **not assessed**, never "complete". A *complete*
  coverage is written to the wire rather than skipped, so the two stay
  distinguishable.
- `degraded` and the shortfall are **derived**. The one stored bit is
  `inherited_degraded`, carried because transitivity cannot be recomputed from
  a single tier of inputs: if C is complete but C's own child was missing, C's
  numbers read clean and the taint would die at C.
- `present` counts **declared children that reported**, not reporters — an
  undeclared agent must not paper over a missing declared one.
- The marker rides the **verdict**, not only the aggregate that caused the gap.

**Two limits, stated rather than discovered.**

- It covers the **aggregation** path. A tier-0 agent declares no device roster,
  so "which of the 200 workstations should have reported" is unanswerable — **a
  silent collector is still invisible at tier 0.**
- It **marks**; it does not decide. Whether a degraded verdict is servable is a
  deployment policy this milestone deliberately does not set.

---

## Event kinds

| kind | added by |
| :-- | :-- |
| `mesh.signal.observed` | POC |
| `mesh.agent.reasoned` | POC |
| `mesh.aggregate.emitted` | POC; `population_ids` (M11), `coverage` (M12) |
| `mesh.task.transitioned` | POC |
| `mesh.agent.card_published` | POC |
| `mesh.verdict.synthesised` | POC; `degraded` + `degraded_reason` (M12) |
| `mesh.agent.escalated` | M10 |
| `mesh.correlation.refused` | M11 |

⚠ Every payload change so far has been **additive with a serde default**, so a
build predating a kind still folds a newer log. That is a rolling-upgrade
requirement, not a courtesy: a tier mesh is upgraded tier by tier, and a fold
that refused an unknown field would make an upgrade an outage.

---

## Related

- [Architecture Blueprint](Architecture-Blueprint) — the topology and the cascade.
- [Concepts](Concepts) — population weighting, watermarks, A2A vocabulary.
- [Scope and Non-Goals](Scope-and-Non-Goals) — the eight things the POC does not prove.
- [The production plan](https://github.com/noetl/signal-mesh/blob/main/docs/production-implementation-plan.md) — the milestone detail, in the repo.
