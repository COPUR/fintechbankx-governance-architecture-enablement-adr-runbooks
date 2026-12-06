---
status: "accepted"
date: 2026-12-06
decision-makers: Engineering Lead (delegated decisions); precedent set 2026-12-06 10:55 Dubai
consulted: technology-architect and cicd-devsecops approve a re-lock
informed: Ali Çopur
---

# ADR-023: Locked journey graders with a sha256 manifest and a one-time controlled re-lock

## Context and Problem Statement

Journeys are written test-first and locked so agents cannot weaken the grader. Locking hit a real conflict on CBDC (ELMS#158, finding 2): the locked grader provisioned KYC status through the request body, which the security fix must reject.

## Decision Drivers

* Graders cannot be changed to pass
* Security beats a wrong test
* Every change is traceable

## Considered Options

* Never re-lock
* Let the chief edit the grader freely
* Re-lock once under written rules

## Decision Outcome

Chosen: graders are `chmod 444` with a `.eval.sha256` manifest verified before every keep; a diff touching the grader is reverted. A re-lock is allowed only on explicit Lead authorisation: a separate commit before the fix, steps use the trusted path, all existing scenarios kept plus a negative scenario, old and new sha256 recorded on the Kaneo card, and approval of the new head by technology-architect and cicd-devsecops. Precedent: CBDC CB-J2-FUND grader v2 (2026-12-06 10:55).

### Consequences

* Good, because integrity of the metric
* Good, because a defined escape hatch for a wrong grader
* Bad, because needs two approvals and card bookkeeping

### Confirmation

Hash check in CI and by the Lead; reviews on the PR; card note with both hashes.

## More Information

* Source: `~/grok-handover/orders/msg-CBDC-finding2-decision-1055.txt`; skill: engineering-lead-ratchet
* Decision date and source orders file: 2026-12-06, `~/grok-handover/orders/msg-CBDC-finding2-decision-1055.txt`
