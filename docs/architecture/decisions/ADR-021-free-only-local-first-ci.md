---
status: "accepted"
date: 2026-12-06
decision-makers: Ali Çopur; Engineering Lead
consulted: -
informed: Ali Çopur
---

# ADR-021: Free-only, local-first CI: self-hosted copur-free runners for private repos, GitHub-hosted for public repos

## Context and Problem Statement

On 2026-12-05 GitHub Actions stopped starting on private repos after a billing block. Ali required free-only GitHub use and local-first work (2026-12-05 23:27 Dubai).

## Decision Drivers

* $0 paid CI
* No overnight merge stalls
* No gate weakened
* Mac resource limits (mac_guard.sh)

## Considered Options

* Pay for Actions minutes
* Free self-hosted runners for private repos, hosted free minutes for public repos, local tests first
* Run CI only on the Mac

## Decision Outcome

Chosen: second option. Agents test locally and push one PR per milestone when green. Private repos run on free self-hosted Linux runners (label `copur-free`, up to 4 = the heavy-job cap, image pinned by digest, in Docker Desktop). Repos made public (MasruFi_Framework and OPF_Agentive_Platform_V4 on 2026-12-06) use GitHub-hosted `ubuntu-latest` free minutes. Workflows read `vars.CI_RUNNER`.

### Consequences

* Good, because no CI spend
* Good, because same required checks everywhere
* Bad, because runner capacity is bounded by the Mac
* Bad, because docker VM disk pressure (see ADR-025)

### Confirmation

Required checks unchanged; `workflow-runners.test.mjs` in the templates repo asserts the runner rule.

## More Information

* Source: `~/grok-handover/orders/ci-economics-strategy.md` (Engineering Lead, 2026-12-05)
* Skill: ci-economics
* Decision date and source orders file: 2026-12-06, `~/grok-handover/orders/ci-economics-strategy.md`
