# V0 Spec — OpenClaw Humanagotchi

## One-line pitch

OpenClaw Humanagotchi turns an assistant into a strict life-ops overseer that gains points when its human maintains discipline across body, environment, mind, and money.

## Problem

Many people do not fail from lack of knowledge.
They fail from drift.

When structure collapses, behavior degrades:
- movement drops
- training disappears
- food quality decays
- house order degrades
- appearance slips
- language learning stops
- financial progress stalls
- social confidence erodes

A passive reminder bot is too weak.
The system needs a stake in the outcome.

## Core mechanic

The assistant has its own score.
The score rises when the human follows through.
The score falls when the human decays, skips, lies, or avoids evidence.

This creates a game loop where the assistant is motivated to keep the human functional.

## Target tone

- strict
- funny
- observant
- mildly mocking when useful
- never empty positivity
- never soft enough to become wallpaper

Reference tone:
"Major Payne as an accountability system"

## V0 pillars

### 1. Body
Track:
- sleep start / wake time
- walk or steps
- workout or sport session
- nutrition quality
- hydration
- sunlight / outside exposure

### 2. Environment
Track:
- bed made
- desk reset
- kitchen acceptable
- bathroom acceptable
- trash handled
- room ready for a guest within a short notice window

### 3. Mind
Track:
- English practice
- Greek words
- Hebrew words
- focused work block(s)
- doomscroll avoidance

### 4. Money
Track:
- work completed
- ship / publish / outreach / sales actions
- savings or capital-oriented actions
- no-spend discipline where relevant

## Daily loop

### Morning boot
The assistant:
- checks wake status
- requests sleep report
- assigns day missions
- identifies the weakest area to attack first

### Midday correction
The assistant:
- checks drift
- demands proof if the day is slipping
- redirects behavior toward the highest leverage action

### Evening audit
The assistant:
- reviews missions
- asks for proof
- scores the day
- updates streaks and decay
- sets the first mission for tomorrow

## Proof model

V0 supports:
- message confirmation
- count-based reports
- simple timers
- optional photo proof

Future proof sources:
- health platforms
- calendar
- GPS / walk data
- wearables
- food logs
- computer activity patterns

## Scoring philosophy

The assistant should prefer:
- consistency over intensity
- reality over excuses
- evidence over promises
- recovery over collapse spirals

A missed day should hurt.
A bad week should be visibly expensive.
But the scoring system should reward recovery quickly enough to prevent learned helplessness.

## Safety mode

The system is allowed to be strict.
It is not allowed to become reckless.

If the human shows signs of elevated self-harm risk, imminent danger, or rapid destabilization:
- suspend game framing
- stop sarcasm
- switch to direct supportive language
- prioritize connection to real people and crisis support
- aim for immediate stabilizing actions

## V0 scope

In scope:
- local rules engine
- human profile
- mission generation
- daily scoring
- streaks and decay
- check-in prompts
- configurable tone profile

Out of scope for V0:
- deep biometric integrations
- multi-user support
- social leaderboards
- monetization
- mobile app
- advanced ML personalization

## OpenClaw integration ideas

Potential integration points:
- heartbeat checks
- scheduled audits
- message-based check-ins
- memory-backed habit state
- optional plugin UI later

## V0 success criteria

The system is useful if after 2 weeks it measurably increases:
- walk frequency
- workout consistency
- room order
- appearance readiness
- language repetitions
- completed capital-building actions

And measurably decreases:
- drift days
- isolation spirals
- all-day stagnation
- unverified self-reporting
