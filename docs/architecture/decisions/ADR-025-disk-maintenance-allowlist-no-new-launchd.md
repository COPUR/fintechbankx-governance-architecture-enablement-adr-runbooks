---
status: "accepted"
date: 2026-12-06
decision-makers: the owner (request t201u, 2026-12-06); Engineering Lead
consulted: -
informed: the owner
---

# ADR-025: Disk maintenance with an allowlist, inside the existing nightly job, no new launchd jobs

## Context and Problem Statement

The Mac volume was at 98% and the Docker VM at 99% because CI images, test volumes, build cache, agent memory and worktrees grew without cleanup. A first cleanup freed about 29 GB on each disk.

## Decision Drivers

* Never touch live data
* No new scheduled job without the owner's yes
* Self-healing when space is low

## Considered Options

* Manual cleanup
* Delete broadly with docker system prune
* Allowlisted `disk_maint.sh` run inside the approved 03:00 job plus an emergency trigger

## Decision Outcome

Chosen: third option. `~/grok-handover/tools/disk_maint.sh` removes only allowlisted old artifacts (images older than three days that are unused, unnamed volumes, build cache, runner work folders, merged worktrees, package caches, old logs). It never touches Kaneo, MVP databases, orders, locked tests, `~/.gemini` or Downloads. It runs non-fatally inside `nightly_local.sh` (the already-approved com.<owner>.grokhandover.nightly-econ job). The 5-minute check runs an emergency cleanup if the Docker VM drops below 10 GB free or the Mac below 30 GiB.

### Consequences

* Good, because disk stays healthy without new launchd jobs
* Good, because safe by construction
* Bad, because old images are rebuilt when needed
* Bad, because antigravity's agent-memory folder (14.5 GB written per day) is outside the allowlist and still grows

### Confirmation

`disk_check.sh` each tick; Kaneo and every service 18085-18400 and 8000 verified healthy after cleanup.

## More Information

* Source: `~/grok-handover/tools/disk_maint.sh`, `tools/disk_check.sh`, `agent-economics/tools/nightly_local.sh`
* Decision date and source orders file: 2026-12-06, `~/grok-handover/tools/disk_maint.sh`
