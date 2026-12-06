---
status: "accepted"
date: 2026-12-06
decision-makers: Ali Çopur (2026-12-06 10:14 Dubai); Engineering Lead
consulted: -
informed: Ali Çopur
---

# ADR-022: Cumulative regression gate: every MVP-n covers all earlier MVPs

## Context and Problem Statement

Iterative MVPs could pass their own new journey while breaking an earlier one. Ali ruled that each MVP must satisfy and cover the previous MVPs' feature sets and regression tests.

## Decision Drivers

* No silent regressions
* Auditable evidence per inherited test
* No test deleted, skipped or weakened

## Considered Options

* Run only the new journey
* Cumulative suite plus a regression manifest, enforced in CI

## Decision Outcome

Chosen: second option, a merge gate. A PR merges only if, on its current head: earlier journeys for that family pass; earlier unit, contract, smoke and P0 suites pass; `regression/MVP-n.manifest` lists every inherited test and its result; CI runs the cumulative tags. Merged MVP-2s (MSF, LEND, OPF) got follow-up PRs for the manifest and CI job; CON, CBDC and DEN had to meet it before merging.

### Consequences

* Good, because earlier work stays proven
* Good, because merge review checks test diffs for deletions
* Bad, because longer CI and local runs as MVPs accumulate

### Confirmation

Manifest present and CI job `cumulative` green on the head SHA; the Engineering Lead reviews test diffs before merging.

## More Information

* Source: `~/grok-handover/orders/mvp2-2026-12-06.md` (CUMULATIVE REGRESSION RULE) and `orders/msg-ALL-cumulative-regression.txt`
* Decision date and source orders file: 2026-12-06, `~/grok-handover/orders/mvp2-2026-12-06.md`
