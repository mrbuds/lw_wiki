# Morale and troop count

## Morale

```
squad morale = (troop morale value + flat morale bonus) × number of troops × (1 + morale bonuses)
R = your morale / enemy morale
```

- Your damage is multiplied by R, **limited between 1 and 2**.
- Lower morale never weakens your own hits. Instead, the enemy's hits get stronger by the same rule.
- The Overlord's troops count towards morale.
- The morale bonus from tactics cards is **personal**: each unit hits with the bonus on its own sheet. The Overlord often has a smaller one, or none. With m = other morale bonuses and c = the card bonus, a hero's R is multiplied by (1 + m + c) ÷ (1 + m), before the limit of 2.
- In PvP, the **target's** own card works the other way: R is divided by the same factor computed for the target. So a morale card also reduces the damage its owner takes. In the Arena, these cards do nothing.
- Some cards raise morale after each PvP win on the world map, until the squad goes home. That can make up for part of the troops lost.
- Above twice the enemy's morale, extra morale is wasted.

### Troop values

| Tier | Morale | HP | Attack | Defense |
|---|---|---|---|---|
| 1 | 205 | 34.8 | 0.3 | 0.1 |
| 2 | 224 | 52.2 | 0.5 | 0.1 |
| 3 | 245 | 125 | 1 | 0.2 |
| 4 | 268 | 323.1 | 2.6 | 0.6 |
| 5 | 295 | 624.6 | 5 | 1 |
| 6 | 325 | 881.7 | 7 | 1.4 |
| 7 | 370 | 1,187.9 | 9.5 | 1.9 |
| 8 | 425 | 1,622.6 | 12.9 | 2.6 |
| 9 | 500 | 2,064.3 | 16.4 | 3.3 |
| 10 | 600 | 2,514 | 20 | 4 |
| 11 | 640 | 2,769.7 | 24.1 | 4.4 |

Values are per troop, before research.

A hero carrying several tiers counts each troop at its own tier's value. A few low-tier troops filling a squad lower its morale.

## Incomplete squads

Let **r** = troops sent ÷ squad capacity. Both your Attack **and** your Defense are multiplied by r *before* the damage formula. This is separate from morale, which also drops.

The **"Warmind - One Against Ten"** tactics card cancels part of this penalty. With a card of value *c* (0.10 for 10%), use this instead of r:

```math
r' = 1 - (1 - r)(1 - c)
```

With a 10% card, a squad at 50% troops fights as if it had 55%. It works against players and monsters, for Attack and Defense, but not for HP. With a full squad it does nothing.

Real example without the card, one hero alone against the same monster:

| Troops present | Damage dealt | Damage taken |
|---|---|---|
| 98% | ×0.98 | ×1.04 |
| 94% | ×0.93 | ×1.09 |
| 89% | ×0.87 | ×1.14 |
| 71% | ×0.66 | ×1.40 |
| 60% | ×0.54 | ×1.60 |
| 45% | ×0.39 | ×1.95 |
| 37% | ×0.31 | ×2.17 |

At 71% troops, the squad deals a third less damage and takes 40% more.

**Troops lost during a fight don't lower your damage in that fight.** Only the count at the start matters. That is why a squad that wins one round starts the next one weaker.

**In practice:** heal and refill before an important attack. A "nearly full" squad is already noticeably weaker.
