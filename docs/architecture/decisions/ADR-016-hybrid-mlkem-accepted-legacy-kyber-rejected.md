---
status: accepted
date: 2026-12-06
decision-makers: Engineering Lead (decisions delegated by Ali Çopur on 2026-12-04)
consulted: data-architect, application-architect, technology-architect (synthesis: orders/answers/pqc-gate-synthesis.md, accepted 2026-12-06)
informed: Ali Çopur
---

# ADR-016: Accept hybrid ML-KEM groups, reject the legacy Kyber draft

## Context and Problem Statement

TLS 1.3 post-quantum key exchange exists as standardised hybrid groups (X25519MLKEM768, SecP256r1MLKEM768, SecP384r1MLKEM1024) and as the earlier draft X25519Kyber768Draft00, which is not interoperable with ML-KEM. Classical groups (x25519, secp256r1, secp384r1) give no post-quantum protection, and a classical preferred group does not prove a server lacks PQC support.

## Decision Drivers

* Interoperability with browsers, OpenSSL 3.5+, Go 1.24+, Node 24.5+/22.20+, JDK 27+ and BouncyCastle JSSE
* Defend against harvest-now-decrypt-later
* No false CLASSICAL verdicts

## Considered Options

* Accept only X25519MLKEM768
* Accept the three hybrid groups; treat the Kyber draft as legacy and non-compliant
* Accept the Kyber draft as well

## Decision Outcome

Chosen: accept the three hybrid groups; `X25519Kyber768Draft00` is LEGACY_DRAFT and does not satisfy the gate. The probe offers each accepted group explicitly (not only the default preference) and records the default preference separately. Pure ML-KEM groups are not accepted for now: the JDK and BouncyCastle keep a classical component on purpose.

### Consequences

* Good, because clear, standard-based pass criterion
* Good, because no false negatives from classical-first server preferences
* Bad, because secP256r1MLKEM768 is not offered by Cloudflare or GitHub today, so only X25519MLKEM768 is widely seen
* Bad, because legacy draft detection needs a non-OpenSSL client (not built)

### Confirmation

Unit tests: `test_pqc_found_even_when_default_is_classical`, `test_legacy_draft_only_via_explicit_evidence`; policy.yaml lists accepted_groups and rejected_groups.

## More Information

* Design and tooling: `~/grok-handover/security/pqc/` (POLICY.md, policy.yaml, pqc_probe.py)
* Baseline evidence: `~/grok-handover/security/pqc/out/local-2026-12-06/pqc-report.md`
* [JEP 527, Post-Quantum Hybrid Key Exchange for TLS 1.3 (Delivered in JDK 27)](https://openjdk.org/jeps/527)
* [Cloudflare, PQC support by software](https://developers.cloudflare.com/ssl/post-quantum-cryptography/pqc-support/)
* [bc-java docs/specifications.md (BCJSSE ML-KEM groups)](https://github.com/bcgit/bc-java/blob/main/docs/specifications.md)
