---
status: accepted
date: 2026-12-06
decision-makers: Engineering Lead (decisions delegated by Ali Çopur on 2026-12-04)
consulted: data-architect, application-architect, technology-architect (synthesis: orders/answers/pqc-gate-synthesis.md, accepted 2026-12-06)
informed: Ali Çopur
---

# ADR-019: Certificates stay RSA/ECDSA for now; ML-DSA is tracked as a roadmap item

## Context and Problem Statement

A PQC key exchange does not make the certificate quantum-safe. Public WebPKI ML-DSA certificates are not generally available, and Chrome plans Merkle Tree Certificates instead of ML-DSA X.509 certificates in its root store (per Cloudflare's PQC documentation).

## Decision Drivers

* Do not block on something we cannot buy or issue
* Know what we have (inventory)
* Be ready when ML-DSA certificates exist

## Considered Options

* Block on PQ certificates
* Ignore certificates
* Inventory algorithm, size and signature now; track ML-DSA readiness without blocking

## Decision Outcome

Chosen: third option. The probe records the leaf certificate's public-key algorithm, size, ISO-8601 `not_after` (`YYYY-MM-DDTHH:MM:SSZ`), and signature algorithm for every endpoint, flags ML-DSA/SLH-DSA when present, and policy.yaml sets `certificates.blocking: false`. Re-evaluate on the Phase 3 date (2027-09-30).

### Consequences

* Good, because honest report of the remaining quantum exposure
* Good, because no blocked releases
* Bad, because certificates remain quantum-vulnerable for authentication until the roadmap item lands

### Confirmation

Probe output field `certificate` (key_algorithm, key_bits, signature_algorithm, pq_signature); test `test_x509_fields`.

## More Information

* Design and tooling: `~/grok-handover/security/pqc/` (POLICY.md, policy.yaml, pqc_probe.py)
* Baseline evidence: `~/grok-handover/security/pqc/out/local-2026-12-06/pqc-report.md`
* [Cloudflare, PQC support by software](https://developers.cloudflare.com/ssl/post-quantum-cryptography/pqc-support/)
