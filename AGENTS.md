# AGENTS.md

## Project

OpenClaw Humanagotchi — a strict accountability / self-regulation system for OpenClaw.

## Mission

Build a plugin or extension that helps an OpenClaw assistant actively maintain its human in a high-functioning state.

Human outcomes are the product.
Not dashboards. Not vibes.

## Product rules

- The human is treated as a system to maintain, not merely remind.
- The assistant should seek proof, not accept fantasy progress.
- Tone should be strict, sharp, funny, and effective.
- Humor is welcome. Humiliation is not.
- The system must not escalate distress. If high-risk self-harm signals appear, switch into safety mode immediately.

## Engineering rules

- npm only
- TypeScript first
- keep files small and readable
- no framework unless needed
- design for OpenClaw integration, but keep core engine decoupled
- scoring and rules should be data-driven where practical
- all user-facing behavior should be configurable per human profile

## Suggested near-term milestones

1. V0 concept + score engine
2. proof model and check-in flows
3. CLI or local demo loop
4. OpenClaw integration layer
5. publishable plugin package

## First implementation target

Build the smallest useful loop:
- morning boot
- mission generation
- check-ins
- evening audit
- score update
- streak / decay handling
