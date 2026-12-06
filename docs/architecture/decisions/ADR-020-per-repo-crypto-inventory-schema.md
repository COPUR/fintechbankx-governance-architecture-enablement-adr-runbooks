---
status: accepted
date: 2026-12-06
decision-makers: Engineering Lead (decisions delegated by Ali Çopur on 2026-12-04)
consulted: data-architect, application-architect, technology-architect (synthesis: orders/answers/pqc-gate-synthesis.md, accepted 2026-12-06)
informed: Ali Çopur
---

# ADR-020: Per-repo crypto inventory in `.security/crypto-inventory.yaml`

## Context and Problem Statement

The gate needs to know which endpoints exist, who is exposed, and where TLS terminates, in every repo regardless of stack. A read-only scan of 80 repos across the 18 Kaneo boards that have repos (22 boards in total) found no common place for this. Kaneo does not link GitHub on its own.

## Decision Drivers

* One declarative file, no per-stack parser
* Machine-validated completeness
* Links to Kaneo cards without a database change
* Readable by the architects

## Considered Options

* Infer endpoints from code and compose files
* Central inventory only
* Per-repo YAML, validated by the probe, plus a central rollup

## Decision Outcome

Chosen: per-repo `.security/crypto-inventory.yaml`, schema `crypto-inventory/v1`: required `schema`, `repo`, `owner`, `stack`, `tls_termination`, `endpoints[]` (id, host, port, sni, exposure public|partner|internal|local-dev, class login|payment|api|admin|gateway|other, tls required|plain-http-local|none, role ingress|internal|outbound-dependency, terminator, `kaneo`), optional metadata (`compose`, `data_classification`, `retention_class`, `auth_binding`, `public_origin_env`), and `exemptions[]` (`endpoint`, `reason`, `expires` validated in `pqc_probe.py`, optional `approved_by` and `kaneo`). Repos with no TLS endpoint declare `no_tls_endpoints: true` with a reason. Evidence & rollup (DAT synthesis, accepted 2026-12-06): per-PR `pqc-report.json` retained 30 days in CI artifacts, nightly read-only `agent-economics/reports/pqc_rollup.csv` (90-day raw snapshot retention) with zero 03:00 Docker/live probes, and distinct Kaneo comment markers (`<!-- pqc-gate:PR <owner>/<repo>#<n> -->`) alongside aligned `ROLLOUT.md` board/TLS counts.

### Consequences

* Good, because completeness is a required check from Phase 1
* Good, because same file feeds the gate, the rollout table and Kaneo links
* Bad, because 80 repos need a file or a no_tls_endpoints declaration (rollout table tracks status)
* Bad, because yAML subset parser is intentionally small (stdlib only)

### Confirmation

`pqc_probe.py --check-inventory` (exit 2 if incomplete); tests in `InventoryTests`.

## More Information

* Design and tooling: `~/grok-handover/security/pqc/` (POLICY.md, policy.yaml, pqc_probe.py)
* Baseline evidence: `~/grok-handover/security/pqc/out/local-2026-12-06/pqc-report.md`
* Rollout by Kaneo project: `~/grok-handover/security/pqc/ROLLOUT.md`
