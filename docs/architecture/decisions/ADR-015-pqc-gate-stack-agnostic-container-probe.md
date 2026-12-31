---
status: accepted
date: 2026-12-06
decision-makers: Engineering Lead (decisions delegated by the owner on 2026-12-04)
consulted: data-architect, application-architect, technology-architect (synthesis: orders/answers/pqc-gate-synthesis.md, accepted 2026-12-06)
informed: the owner
---

# ADR-015: Stack- and environment-agnostic PQC gate with a pinned-OpenSSL container probe

## Context and Problem Statement

Owner asked for post-quantum (hybrid ML-KEM) TLS checks as a security-gate improvement and for one solution that works for every project driving in Kaneo (Java/Spring, Node, Go, Python, serverless; local compose, self-hosted and GitHub-hosted runners, k8s, cloud). Public testers exist (Cloudflare Radar, Wiz, pqc.naiv.no, qsenselab) but a gate must not depend on third-party websites. The Mac's default OpenSSL is 4.1 and Alpine 3.22 ships 3.5.x, so the engine version must be pinned.

## Decision Drivers

* Free tools only, no paid scanners
* Works the same locally, on self-hosted runners and on GitHub-hosted runners
* No per-stack code; no dependency on external services
* Reproducible: pinned engine, recorded fixtures for unit tests

## Considered Options

* Per-language checks in each service (Java, Node, Go clients)
* Call public tester websites
* Stdlib-only Python driving `openssl s_client` (>= 3.5), shipped as a container pinned by digest, plus a plain-shell wrapper

## Decision Outcome

Chosen: the third option. `pqc_probe.py` (stdlib only) probes each endpoint with OpenSSL >= 3.5; `pqc_probe.sh` uses native OpenSSL >= 3.5 or falls back to bounded `docker run` (`--memory=256m --cpus=1`) of an image built from `alpine:3.22@sha256:49340b34...` (OpenSSL 3.5.10). Following the DAT synthesis (accepted 2026-12-06), Phase 1.5 publishes a multi-arch (`arm64`+`amd64`) public GHCR image digest (`ghcr.io/copur/pqc-probe@sha256:...`), workflow callers pin `platform-ref` to a 40-char commit SHA, and compose runs isolate via `COMPOSE_PROJECT_NAME` + job `concurrency` (macOS host OpenSSL 4.1 remains experimental vs Linux OpenSSL 3.5). Entry points: the shell wrapper (any CI), a `docker run` command, and a GitHub reusable workflow. Inputs are the per-repo inventory (ADR-020) and the policy file (ADR-017).

### Consequences

* Good, because one probe for every stack and CI
* Good, because result is evidence about the wire, not about libraries
* Good, because unit-testable with recorded s_client fixtures (33 tests)
* Bad, because openSSL cannot offer X25519Kyber768Draft00, so the legacy draft is only reported when actually seen (ADR-016)
* Bad, because needs Docker or OpenSSL >= 3.5 on the runner
* Bad, because cDN-fronted hosts report the edge, not the origin

### Confirmation

`python3 -m unittest discover -s security/pqc/tests` (fixtures); the CI job uploads `pqc-report.json`; the required check `probe_runs` fails if any endpoint cannot be probed.

## More Information

* Design and tooling: `~/grok-handover/security/pqc/` (POLICY.md, policy.yaml, pqc_probe.py)
* Baseline evidence: `~/grok-handover/security/pqc/out/local-2026-12-06/pqc-report.md`
* [Cloudflare, PQC support by software](https://developers.cloudflare.com/ssl/post-quantum-cryptography/pqc-support/)
* Verified 2026-12-06: nginx 1.29.8 with OpenSSL 3.5.5 returns PQC; Kong 3.9.5 (OpenSSL 3.2.3) returns CLASSICAL
