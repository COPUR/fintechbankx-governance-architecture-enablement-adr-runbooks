---
status: accepted
date: 2026-12-06
decision-makers: Engineering Lead (decisions delegated by Ali Çopur on 2026-12-04)
consulted: data-architect, application-architect, technology-architect (synthesis: orders/answers/pqc-gate-synthesis.md, accepted 2026-12-06)
informed: Ali Çopur
---

# ADR-017: Phased PQC rollout: report-only now, blocking for public and partner ingress on 2027-03-31

## Context and Problem Statement

Baseline 2026-12-06: all local MVP endpoints are plain HTTP (local dev), and the only TLS terminator we run in a gateway role, Kong 3.9.5, is built with OpenSSL 3.2.3 and negotiates only classical groups. A blocking gate today would fail every public-facing design by construction.

## Decision Drivers

* No gate that cannot be satisfied
* Time to put an OpenSSL 3.5 terminator (nginx 1.29 or Envoy) in front of Kong and Keycloak
* Partner-facing and payment endpoints matter most
* Local-dev plain HTTP must not block

## Considered Options

* Block immediately
* Report-only forever
* Phase 1 report-only plus completeness checks, Phase 2 blocking for public/partner ingress on a fixed date, Phase 3 internal and certificates tracked

## Decision Outcome

Chosen: phases in `policy.yaml`. Phase 1 (from 2026-12-06): report-only; required checks are that the probe runs and the inventory is complete. Phase 2 (from 2027-03-31): blocking hybrid ML-KEM on endpoints with exposure public or partner and role ingress, plus TLS required on ingress; exemptions require `reason`, `expires` (`<=90d` TTL), and `approved_by`, are retained for audit rather than auto-deleted, and surface `EXEMPT_EXPIRED` / `EXEMPT_EXPIRING_SOON` (`<=14d`) warnings even in Phase 1. Phase 3 (from 2027-09-30): internal endpoints and certificate tracking, non-blocking. Local-dev plain HTTP is noted, never blocked; `PASS_EDGE_ONLY` CDN verdicts pair with direct origin checks where applicable.

### Consequences

* Good, because date gives teams about 16 weeks to adopt a terminator
* Good, because the policy file is the single source; the date moves only by PR
* Bad, because partner traffic stays classical until 2027-03-31
* Bad, because cDN-fronted endpoints pass at the edge only (PASS_EDGE_ONLY)

### Confirmation

`pqc_probe.py --today 2027-03-31` flips the gate to blocking; tests `test_phase1_is_report_only`, `test_phase2_blocks_public_classical`, `test_local_dev_plain_http_is_noted_never_blocked`.

## More Information

* Design and tooling: `~/grok-handover/security/pqc/` (POLICY.md, policy.yaml, pqc_probe.py)
* Baseline evidence: `~/grok-handover/security/pqc/out/local-2026-12-06/pqc-report.md`
