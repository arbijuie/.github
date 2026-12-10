# Arbijuie

Risk-first tooling for cross-exchange perps funding arbitrage — clear operator workflows, controlled decisions, and measured rollout.

## Repositories

The former organization monorepo `arbijuie/arbitrage` has been **removed**. Work happens **directly** in the split repositories:

| Repository | Visibility | Role |
| --- | --- | --- |
| **[frontend](https://github.com/arbijuie/frontend)** | public | Product UI (Telegram Mini App): deals, health, operations, operator feedback |
| **[backend](https://github.com/arbijuie/backend)** | private | Screener runtime, API, execution, ops, and engineering docs |
| **[.github](https://github.com/arbijuie/.github)** | public | Org profile, public release index, and historical wrapper scripts |

Live demo: [Arbijuie](http://t.me/arbijuie_bot)

A combined local checkout still exists at `C:\Repos\arbitrage` (personal account, tip `3575bd62` at the split). It is **not** an organization repository. New work should land in `arbijuie/frontend` and `arbijuie/backend`.

## Latest Public Milestone

[`frontend` release `v2026.11.15.01`](https://github.com/arbijuie/frontend/releases/tag/v2026.11.15.01) — memory-safe stop/artifact calibration (no full ~1.9M snapshot load), RecordedDataStore Phases 0–3 behind flags default off, and project-board cleanup automation.

Live trading with real money stays **off by default**. This milestone is about collector stability and storage readiness, not flipping the live switch.

## Public Release Streams

- [Frontend releases](https://github.com/arbijuie/frontend/releases) — product-facing timeline and changelog
- [Release index](../RELEASES.md) — short public index of recent tags

Backend operational notes live on [arbijuie/backend](https://github.com/arbijuie/backend) (org members).

## Layout (operators)

How the org is structured today (no monorepo mirror, no `upstream` sync to a deleted repo):

- [SYNC.md](../SYNC.md) — current repository map

## Why This Matters

Funding markets are fragmented and operationally noisy. Most tooling underinvests in risk-first execution. We convert that inefficiency into repeatable, controlled decision flows — reliability and controls before scale.

## Execution Principles

- Reliability before scale
- Risk controls before automation depth
- Measured rollout with audit-friendly changes
- Transparent communication through the public frontend

## Current Stage

- Soft-public phase through the frontend surface
- Mid-November cut published (`v2026.11.15.01`)
- Next gates remain explicit: RecordedDataStore host parity / Phase 4, VOOI execution canary, and distribution / go-live sign-off — not claimed as done

## Contact

Share interest, partnership ideas, or strategic context via [frontend issues](https://github.com/arbijuie/frontend/issues).
