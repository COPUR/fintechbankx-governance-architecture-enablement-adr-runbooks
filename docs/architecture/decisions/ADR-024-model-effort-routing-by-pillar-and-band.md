---
status: "accepted"
date: 2026-12-06
decision-makers: the owner (request t193u, 2026-12-06); Engineering Lead
consulted: -
informed: the owner
---

# ADR-024: Model and effort routing by pillar and complexity band, Hydrogen Medium as default

## Context and Problem Statement

Overnight, sub-agents ran 99% on Hydrogen High because each spawn copied its chief's model. 207 agents spent 10,298 cost units in 10.5 hours. Public benchmark scores were grouped into seven pillars (agentic, reasoning, coding, instruction-following, security, long context, speed).

## Decision Drivers

* Lower cost per productizable output
* Quality for security-critical work
* Per-prompt metadata for recalibration

## Considered Options

* Same model for everything
* Route by role, band (S1-S4) and risk flags with explicit model per spawn

## Decision Outcome

Chosen: second option. Hydrogen Medium is the cheap default; Flash only for mechanical jobs; Hydrogen High for chiefs and S3-S4 build; Neon-High (intensive mode) for security-critical or saga-critical review, one turn; Carbon after a second escalation; Argon/Pro only when deadlocked. Step budgets S1 90, S2 140, S3 330, S4 1,100. `pillar_infer.py` scores every prompt and blends the owner's last three messages at 25%.

### Consequences

* Good, because estimated 460-840 units saved on sub-agents plus about 1,234 by keeping chiefs off Neon (overnight data)
* Bad, because estimates for models without a public score are marked as estimated
* Bad, because quality comparison between models is still thin

### Confirmation

Every chief logs one cost line per sub-agent on the Kaneo card; nightly recalibration via the agent-economics skill.

## More Information

* Source: `~/grok-handover/orders/model-effort-routing.md`; evidence `agent-economics/reports/routing-benchmark-2026-12-06.md`; skill agent-economics-metadata-benchmarking
* Decision date and source orders file: 2026-12-06, `~/grok-handover/orders/model-effort-routing.md`
