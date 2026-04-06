# Scoring Model — Draft

## Assistant score

The assistant has one global score that reflects how well it is maintaining the human.

## Daily categories

### Body
- Wake on target: +5
- Walk / daylight exposure: +8
- Workout completed: +12
- Food quality acceptable: +8
- Sleep target respected: +10

### Environment
- Bed / desk reset: +4
- Kitchen acceptable: +4
- Bathroom acceptable: +4
- Home guest-ready baseline: +10

### Mind
- English practice: +5
- Greek practice: +3
- Hebrew practice: +3
- Deep work block: +10
- Doomscroll avoided or capped: +5

### Money
- Capital-building action completed: +12
- Work shipped / meaningful output: +12
- Avoided useless spending: +4

## Penalties

- No walk: -8
- No workout on planned day: -10
- Visible room decay: -8
- Avoided check-in: -10
- Claimed progress without proof where proof requested: -15
- Doomscroll spiral: -10
- Slept at destructive hour: -10
- Full rot day: -25

## Multipliers

- 3-day streak in a category: x1.1
- 7-day streak: x1.25
- Recovery after 2 failed days: +5 bonus

## Design notes

- Missing the basics should cost more than doing extras should reward.
- Body + environment should dominate early versions because they change state fastest.
- Money should reward concrete moves, not vague intention.
- Language goals should stay small but daily.
