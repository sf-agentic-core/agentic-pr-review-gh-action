# ADR-0002: Configurable Seat Packs and Risk-Tier Proportional Quorum

- **Status:** Proposed
- **Date:** 2026-12-15
- **Deciders:** Saul Fernandez (@Sarony11); sf-agentic-core maintainers
- **Target component:** `sf-agentic-core/agentic-pr-review-gh-action`
  (current deployment pin: `v1.2.0`)
- **Predecessor:** ADR-0001 (`docs/adr/0001-rdd-auto-merge-gate.md`) —
  referenced for the receipt-driven roadmap; not duplicated here.

## Context

`v1.2.0` implements a fixed three-seat tribunal: Seat A — correctness,
algorithmic integrity and contracts; Seat B — test quality and verification
boundaries; Seat C — cognitive load and radical simplification.

The three seats are configuration *at the model layer* already: each seat can
override provider, model and API key (`seat-a-provider`, `seat-a-model`,
`seat-a-api-key`, and the same for `seat-b-*` and `seat-c-*`). The three
*jurisdictions* and their prompts are not configuration. They are hard-coded in
`src/tribunal/`: the `SEATS` array is `['seat-a', 'seat-b', 'seat-c']`,
`buildSeatPrompt` selects the prompt by `seatId`, and the tally hard-codes the
same array when it counts votes.

That fixed table is a good default — correctness, tests and simplicity are
dimensions every code change has — but a single fixed table under-serves
specialized domains:

- **Infrastructure and IaC changes** (Terraform, Helm, GitOps) carry
  blast-radius, rollback and cost dimensions no generic seat covers: a diff can
  be correct, well-tested and simple and still drain a quota or make a
  non-reversible cluster change.
- **Public APIs and SDKs** need contract compatibility: semver breaks,
  backward-compatible defaults, generated-doc drift.
- **Data migrations** need data safety: irreversible schema changes, N-1
  compatibility, rollback plans.
- **Security-sensitive code** (auth, payments, PII) needs threat modeling:
  attack surface, authorization boundaries, secret handling, PII in logs.

Each concern is otherwise pushed into the closest generic jurisdiction, where it
is lost or evaluated by a seat whose prompt was never designed for it.

There is also a cost and proportionality problem. Seat cost is linear: one LLM
call per seat per round. Running three always-on seats on a typo fix is ritual,
not review. ADR-0001's roadmap introduces a receipt-driven verification step
that assesses a pull request against its requirement specification; the risk
assessment produced there (hereafter, the *assess* step) makes it possible to
scale active seats to the risk of the diff instead of paying the same price for
every change.

Two invariants from the essay's principles constrain this area, and this ADR
must not weaken either:

- **Principle II — sovereign domain voting:** seats hold disjunct
  jurisdictions. A seat votes only in its own domain; overlapping seats do not
  double-count a concern.
- **Principle III — asymmetric quorum:** a single `Important` finding from any
  seat blocks approval, regardless of how many seats approve.

## Decision

Adopt two coupled changes as the next step after ADR-0001:

1. **Seat Packs.** Repositories declare which seats review their pull requests
   through a `.tribunal/tribunal.yml` configuration file (or an action input
   pointing at an equivalent declaration). A pack selects seats from a curated
   catalog of named seat definitions, or defines local seats inline. The
   built-in `default` pack is today's Seats A, B, C — a repository with no
   configuration keeps the current behaviour exactly.
2. **Risk-tier proportional quorum.** The review scales the active seat count
   by assessed risk tier: `low` runs 1 seat (Seat A), `medium` runs 3 (the
   default pack), `high` runs the repository's full pack (5–6 seats). The tier
   comes from the ADR-0001 *assess* step once RDD lands; until then it comes
   from a static per-repository tier declared in the pack.

Both changes preserve the asymmetric veto (one `Important` blocks) and
sovereign domain voting through an explicit abstention rule in every prompt.

## Design

### Seat definition schema (`tribunal.yml`)

`version` is `1`. `pack` names the active pack. `seats` is an ordered list of
seat definitions; an entry either names a catalog seat by `id` or defines a
local seat with the full field set:

| Field | Required | Meaning |
| ----- | -------- | ------- |
| `id` | yes | Stable seat identifier within the pack (e.g. `seat-d`). Unique; referenced by tier lists and recorded in the verdict. |
| `name` | yes | Human-readable name shown in the verdict and comment layout. |
| `jurisdiction` | yes | One sentence stating what the seat owns. Injected verbatim into the prompt. |
| `prompt` | yes | Path to a prompt file in the repository (e.g. `.tribunal/prompts/blast-radius.md`) or an inline prompt string. |
| `lens` | yes | One of `risk`, `resilience`, `readability`, `reliability` — the RDD lens taxonomy. Used for verdict metadata and receipt/report attribution. |
| `provider`, `model`, `api-key` | no | Per-seat override of the global provider/model/key. Same semantics as `seat-a-*` inputs in `v1.2.0`. |
| `vote-weight` | no | Reserved. Must be `1` and is always `1` in `v1`; any other value is a validation error. |

`risk_tiers` maps `low`, `medium` and `high` to ordered lists of seat ids.
Listed ids must exist in `seats`. `static_tier` declares the tier used while no
per-PR assessment exists. Validation is fail-closed: an invalid pack aborts the
review before any model call and posts nothing.

Example: a GitOps repository adding Seat D (blast radius) and Seat `$` (cost):

```yaml
# .tribunal/tribunal.yml
version: 1
pack: gitops-platform
seats:
  - id: seat-a          # catalog definitions, unchanged
  - id: seat-b
  - id: seat-c
  - id: seat-d
    name: Blast Radius
    jurisdiction: "Safe to apply to a live cluster: idempotent, ordered, drift-free, reversible through rollback."
    lens: resilience
    prompt: .tribunal/prompts/blast-radius.md
  - id: seat-cost
    name: Cost & Quota
    jurisdiction: "Must not raise infrastructure cost or quota consumption without a declared budget."
    lens: risk
    prompt: .tribunal/prompts/cost-quota.md
    provider: google          # optional per-seat override
    model: gemini-2.5-flash
risk_tiers:
  low: [seat-a]
  medium: [seat-a, seat-b, seat-c]
  high: [seat-a, seat-b, seat-c, seat-d, seat-cost]
static_tier: medium           # until the RDD assess step supplies a per-PR tier
```

Example: an SDK repository adding Seat K (contract compatibility):

```yaml
# .tribunal/tribunal.yml
version: 1
pack: public-sdk
seats:
  - id: seat-a
  - id: seat-b
  - id: seat-c
  - id: seat-k
    name: Contract Compatibility
    jurisdiction: "Public API changes must be semver-correct, backward compatible, and reflected in generated documentation."
    lens: risk
    prompt: .tribunal/prompts/contract-compatibility.md
risk_tiers:
  low: [seat-a]
  medium: [seat-a, seat-b, seat-c]
  high: [seat-a, seat-b, seat-c, seat-k]
static_tier: medium
```

### Proposed seat catalog

The catalog is small and curated. Additional seats beyond the default three:

| id | Name | Jurisdiction (one sentence) | Project type |
| -- | ---- | --------------------------- | ------------ |
| `seat-d` | Blast Radius | Changes must be idempotent, ordered, drift-free and reversible in a live environment. | Infra, IaC, GitOps |
| `seat-cost` | Cost & Quota | Changes must not increase cost or quota consumption without a declared budget. | Infra, cloud resources, batch jobs |
| `seat-k` | Contract Compatibility | Public API changes must be semver-correct, backward compatible and documented. | Public APIs, SDKs, libraries |
| `seat-m` | Data Safety | Migrations must avoid irreversible schema changes, keep N-1 compatibility and state a rollback plan. | Data migrations, storage schemas |
| `seat-s` | Threat Model | Changes must not widen the attack surface, cross authorization boundaries, expose secrets or log PII. | Auth, payments, PII-handling services |
| `seat-u` | User-Facing Quality | Changes must meet WCAG accessibility, performance budgets and avoid responsive regressions. | Web, mobile, design systems |
| `seat-x` | Distributed Correctness | Changes must be correct under concurrency, retries, partial failure and redelivery. | Distributed systems, queues, RPC |
| `seat-e` | Evaluation Integrity | Model and agent changes must keep evaluation quality, avoid data leakage and bound prompt-injection surface. | ML, agent tooling |

### Tally changes

The tally stops hard-coding `SEATS` and reads the resolved pack instead:

- `N` is the number of active seats for this review (the tier subset).
- One `Important` finding from any active seat forces `REQUEST_CHANGES` — the
  asymmetric veto is unchanged and independent of `N`.
- Approval requires a strict majority of active seats voting `APPROVE` (`> N/2`)
  **and** zero `Important` findings anywhere: `N=1` needs 1, `N=3` needs 2,
  `N=5` needs 3, `N=6` needs 4.
- Abstention is `APPROVE` with no findings, so an abstaining seat counts toward
  `N` and the majority and cannot block.
- Cross-seat dedup is unchanged and runs over the findings of the active seats
  before tiering and tally.
- The verdict records the pack, active seat ids, each seat's `lens` and the
  tier applied, so a reader knows which quorum produced the verdict.

### Prompts

`buildSeatPrompt` reads the seat definition (jurisdiction and lens, plus the
referenced or inline prompt body) from the resolved pack instead of switching on
`seatId`. Every generated prompt carries the same template preamble, including
the sovereign abstention rule:

> Vote only within the jurisdiction stated above. Outside your jurisdiction,
> abstain: vote `APPROVE` with no findings. Findings outside your jurisdiction
> are noise and dilute the tribunal.

The abstention rule prevents dilution-by-overlap when pack seats touch: each
seat stays inside its jurisdiction instead of filling its prompt with adjacent
concerns, and tally dedup catches residual overlap between two seats.

### Proportional mechanics

1. The review resolves the pack and validates it.
2. The tier is read from the *assess* step (ADR-0001) when available, otherwise
   from `static_tier`. The tier selects the seat subset from `risk_tiers`.
3. The selected subset is frozen into the review lineage **before any seat
   runs**: the active seat list is written into the run record and the verdict.
   No seat is added or dropped after model output is seen, so a review cannot
   shop for a favorable quorum.
4. A cost forecast — active seats × expected model calls per round, bounded by
   the correction budget — is surfaced before execution (workflow summary and
   run log), so a repository sees what a high-tier review will spend.

## Consequences / trade-offs

- **Cost scales linearly with active seats.** Every active seat is one model
  call per round; mitigated by proportional scaling (trivial diffs run 1 seat),
  the cost forecast and the correction budget.
- **Configuration surface grows.** `tribunal.yml` needs a schema, validation and
  pack linting (duplicate ids, unknown catalog references, missing tier seats,
  invalid lens values, `vote-weight != 1`), fail-closed before any model call.
- **Dilution risk if pack seats overlap.** Overlapping jurisdictions could
  amplify one concern into a quorum; mitigated by disjunct-jurisdiction pack
  review, the abstention rule and tally dedup.
- **Verdict comparability changes across tiers.** Two PRs of the same repository
  may run different seat counts and quorums. This is recorded, not hidden: the
  verdict names pack, tier and active seats.
- **Maintainer burden of the seat catalog.** Contributed seats need review — a
  badly written jurisdiction or prompt is a governance defect. Keep the catalog
  small and curated.
- **What does NOT change:** the asymmetric quorum invariant (one `Important`
  blocks), three-tier ergonomics (`Important` / `Major` / `Minor`), cross-seat
  dedup, and the correction budget (`max-corrections`).

## What v1.2.0 does NOT include

The deployment pin stays at `v1.2.0`. That version has none of the following:

- no `.tribunal/tribunal.yml` and no pack resolution;
- no seat catalog beyond the fixed three (A, B, C);
- no risk-tier seat scaling — all three seats run on every review;
- no `lens` field on seats;
- no cost forecast;
- no abstention contract in the prompts.

Current seat overrides (`seat-a-provider`, `seat-a-model`, `seat-a-api-key`,
and likewise for `seat-b-*`, `seat-c-*`) only swap provider, model and key; the
jurisdictions, the prompts and the seat count are fixed.

This ADR is a design commitment for `v1.3.x`. Presentation material and tribunal
documentation must not describe any of the above as available today.

## Rollout plan

0. **Now:** `v1.2.0` stays deployed. No repository configures a pack.
1. **Schema and catalog:** add `tribunal.yml` parsing, validation and the first
   catalog seats — D (Blast Radius), K (Contract Compatibility), S (Threat
   Model) — behind a feature flag on a pilot repository. All packs run at
   `static_tier: medium` (default pack) until step 2.
2. **Proportional scaling:** wire the risk tier from ADR-0001's *assess* step
   into tier selection and enable per-tier subsets and the cost forecast, still
   on the pilot repository. Before ADR-0001 lands, `static_tier` is the only
   tier source.
3. **General availability:** ship in `v1.3.0` with a migration note covering the
   `tribunal.yml` schema, the catalog and the lens taxonomy.

Rollback at any stage is to remove `.tribunal/tribunal.yml` (or unset the pack
input): the review falls back to the `default` pack with existing behaviour.
Packs are declarative, so rollback needs no migration and no cleanup.

## Open questions

- **Catalog curation:** who owns the seat catalog and reviews contributed seats,
  and what review bar (jurisdiction sentence, prompt, lens) must a new seat pass
  before entering it?
- **Path-scoped packs in monorepos:** can one pull request run different packs
  per changed path (IaC paths use the GitOps pack, `docs/` uses default), or is
  pack-per-repository the v1 scope? Path scoping multiplies comparability.
- **Minimum seats for a meaningful quorum:** is a 1-seat low tier acceptable? A
  single seat is both the quorum and the veto, so the asymmetric check
  degenerates to that seat's verdict. Confirm this is intended for trivial
  diffs, or raise the floor to 2.
- **Comment layout at N=6:** how do six seat summaries aggregate in the
  published comment without regressing the three-tier ergonomics designed for a
  fixed three seats?
- **Receipt interplay with ADR-0001:** the receipt schema should record which
  seats and lenses ran (pack, tier, active seat ids) so a receipt proves the
  quorum behind the verdict. Confirm the field set before freezing schema v1.

## References

- ADR-0001: Receipt-Driven Development and the Autonomous Merge Gate
  (`docs/adr/0001-rdd-auto-merge-gate.md`) — the roadmap whose assess step
  supplies the risk tier.
- PR-008: The Synthetic Review Tribunal
  (`docs/proposals/PR-008-synthetic-review-tribunal.md`, action repository) —
  the Phase 1 foundation.
- `docs/SYNTHETIC_REVIEW_TRIBUNAL_ESSAY.md` — Principles I–III (cognitive domain
  specialization, sovereign domain voting, asymmetric quorum).
- `sf-agentic-core/agentic-pr-review-gh-action` at tag `v1.2.0` — the deployed
  component (fixed three seats; per-seat provider/model/key overrides).
- Capability-based security ("no token, no step") as the philosophical ancestor
  of "no seat, no vote": authority belongs only to the explicitly granted party.
