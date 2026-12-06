---
status: accepted
date: 2026-12-06
decision-makers: Engineering Lead (decisions delegated by Ali Çopur on 2026-12-04)
consulted: data-architect, application-architect, technology-architect (synthesis: orders/answers/pqc-gate-synthesis.md, accepted 2026-12-06)
informed: Ali Çopur
---

# ADR-018: Terminate hybrid-PQC TLS at an OpenSSL 3.5 gateway for Java 21 services

## Context and Problem Statement

The Spring services run on Java 21. ML-KEM primitives arrived in JDK 24 (JEP 496), but hybrid TLS 1.3 key exchange in javax.net.ssl is delivered in JDK 27 (JEP 527), which is not available for Java 21. BouncyCastle's BCJSSE (1.87) supports and offers X25519MLKEM768 by default but must be wired in as the JSSE provider. Kong 3.9.5 uses OpenSSL 3.2.3; nginx 1.29.8 with OpenSSL 3.5.5 negotiated X25519MLKEM768 in our test.

## Decision Drivers

* Smallest change across about 40 Java repos
* Evidence from vendors, not assumptions
* Keep Java services on a supported LTS

## Considered Options

* Upgrade every service to JDK 27 (non-LTS release)
* Add BouncyCastle BCJSSE to every Spring service
* Terminate TLS at nginx 1.29+/Envoy built with OpenSSL 3.5+ in front of Kong/Keycloak, services stay plain behind it in a private network

## Decision Outcome

Chosen: the third option for public and partner ingress (`nginx:1.29` / OpenSSL 3.5+ edge, or verified Envoy/BoringSSL on Istio clusters). Gateways strip client `Forwarded`, `X-Forwarded-*`, and `X-SSL-Client-*` headers, enforce authenticated internal hops (`proxy_ssl_verify on`), and preserve `PUBLIC_BASE_URL` DPoP `htu` parity (`TRUST_FORWARDED_HEADERS` + trusted CIDRs). OPF/Keycloak inbound partner mTLS follows a two-track model (`nginx:1.29` `REQUIRE_AND_VERIFY` + `X509ClientCertificateLookup` SPI, or TCP/SNI passthrough to `BCJSSE 1.87+` `:8443`). `BCJSSE 1.87+` (`SslProvider.JDK` on Netty; non-FIPS `bctls-jdk18on`) remains the documented exception where a service must terminate or initiate partner mTLS directly (`EV_PNC_hub-gateway`, `OPF` LFI clients). JDK 27 adoption is revisited when it is an LTS target.

### Consequences

* Good, because no application code change
* Good, because one place to patch and to probe
* Bad, because plain HTTP between gateway and service needs private-network controls (mesh mTLS or loopback)
* Bad, because kong needs a newer OpenSSL build or a terminator in front
* Bad, because DPoP `htu`, `X-Forwarded-*`, and `X-SSL-Client-Cert` headers break or become spoofable if gateway path-rewriting and proxy-trust boundaries are misconfigured

### Confirmation

Probe verdict PQC on the gateway endpoint in CI (phase 2); technology-architect confirms the pattern in the DAT synthesis.

## More Information

* Design and tooling: `~/grok-handover/security/pqc/` (POLICY.md, policy.yaml, pqc_probe.py)
* Baseline evidence: `~/grok-handover/security/pqc/out/local-2026-12-06/pqc-report.md`
* [JEP 496, ML-KEM (JDK 24)](https://openjdk.org/jeps/496)
* [JEP 527, Post-Quantum Hybrid Key Exchange for TLS 1.3 (Delivered in JDK 27)](https://openjdk.org/jeps/527)
* [Kong Gateway changelog (OpenSSL 3.5.x bumps)](https://docs.konghq.com/gateway/changelog/)
* [bc-java release notes 1.87 (BCJSSE lists X25519MLKEM768 first)](https://github.com/bcgit/bc-java/blob/main/docs/releasenotes.md)
