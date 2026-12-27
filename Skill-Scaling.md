# Skill scaling

Every value grows in a straight line with the skill level:

```math
value = base + gain \times level
```

These are the versions with a level 10+ exclusive weapon (for Sarah, the 5-star version up to level 30). Coefficients are multiples of Attack: 4.747 means 474.7%.

## Auto attacks

| Hero | Base | Per level | Level 30 | Level 40 | Interval | Level 40 per second |
|---|---|---|---|---|---|---|
| Murphy | 2.4679 | 0.0814 | 4.910 | 5.724 | 1.6 s | 3.58 |
| Williams | 2.0831 | 0.0666 | 4.081 | 4.747 | 1.35 s | 3.52 |
| Marshall | 1.9277 | 0.0629 | 3.815 | 4.444 | 1.25 s | 3.55 |
| Kimberly | 2.3902 | 0.0777 | 4.721 | 5.498 | 1.55 s | 3.55 |
| Stetmann | 2.2348 | 0.0740 | 4.455 | 5.195 | 1.45 s | 3.58 |
| DVA | 2.0831 | 0.0666 | 4.081 | 4.747 | 1.35 s | 3.52 |
| Carlie | 1.5392 | 0.0518 | 3.093 | 3.611 | 1 s | 3.61 |
| Lucius | 1.5392 | 0.0518 | 3.093 | 3.611 | 1 s | 3.61 |
| Morrison | 1.5392 | 0.0518 | 3.093 | 3.611 | 1 s | 3.61 |
| Schuyler | 1.5392 | 0.0518 | 3.093 | 3.611 | 1 s | 3.61 |
| Sarah | 1.3875 | 0.0481 | 2.831 | – | 1 s | 2.83 at level 30 |
| Tesla | 2.0831 | 0.0666 | 4.081 | 4.747 | 1.35 s | 3.52 |
| Swift | 2.0868 | 0.0666 | 4.085 | 4.751 | 1.35 s | 3.52 |
| McGregor | 2.0831 | 0.0666 | 4.081 | 4.747 | 1.35 s | 3.52 |
| Adam | 1.5392 | 0.0518 | 3.093 | 3.611 | 1 s | 3.61 |
| Fiona | 2.0831 | 0.0666 | 4.081 | 4.747 | 1.35 s | 3.52 |

"Per second" is the coefficient divided by the interval, for one target and before any bonus. **At level 40, every hero with an exclusive weapon lands close to 3.5 per second.** The real difference between heroes comes from Tactics, buffs and bonuses.

## Damaging Tactics

| Hero | Base | Per level | Level 30 | Level 40 | Hits | Total at level 40 |
|---|---|---|---|---|---|---|
| Kimberly | 1.3508 | 0.0506 | 2.869 | 3.375 | 16 random | 54.0 |
| Morrison | 0.8118 | 0.0374 | 1.934 | 2.308 | 20 random | 46.2 |
| DVA | 3.6297 | 0.1184 | 7.182 | 8.366 | all enemies | 41.8 |
| Fiona | 3.6297 | 0.1184 | 7.182 | 8.366 | all enemies | 41.8 |
| Stetmann | 3.6586 | 0.1100 | 6.959 | 8.059 | 5 random | 40.3 |
| Tesla | 5.7202 | 0.1850 | 11.270 | 13.120 | 3, back row first | 39.4 |
| Schuyler | 4.5892 | 0.1562 | 9.275 | 10.837 | 3, back row first | 32.5 |
| Swift | 4.6354 | 0.1100 | 7.935 | 9.035 | 3 random | 27.1 |
| Sarah | 1.8436 | 0.0396 | 3.032 | – | all enemies | 15.2 at level 30 |
| Carlie | 1.1066 | 0.0242 | 1.833 | 2.075 | all enemies | 14.0 |

"Total" assumes five living enemies and no critical hits.

- **Kimberly** gains one rocket (+3.375) per stack, up to 5.
- **Carlie** adds a second hit of 3.60 on one back-row enemy, included in the total.
- **Swift** adds one hit of 8.00 with the level 30 weapon, not included.
- **DVA** opens the battle with 7.18 on two front-row enemies with the level 30 weapon, not included.
- **Tesla** gets +1% per Inductive Current stack on the target with the level 30 weapon, up to 15%. Its extra stack per auto attack is not included.
- **Stetmann** fires 5 shots at 4 and 5 stars. He starts with 3, and gains one at 2 stars and one at 4 stars.
- **Morrison** also fires a shell worth 10% of the target's current HP.

### When enemies fall

Skills that hit *all* enemies lose damage as enemies fall. Skills with a fixed number of random hits don't:

| Enemies alive | 5 | 4 | 3 | 2 | 1 |
|---|---|---|---|---|---|
| DVA, Fiona | 41.8 | 33.5 | 25.1 | 16.7 | 8.4 |
| Kimberly, no stack | 54.0 | 54.0 | 54.0 | 54.0 | 54.0 |
| Morrison | 46.2 | 46.2 | 46.2 | 46.2 | 46.2 |
| Stetmann | 40.3 | 40.3 | 40.3 | 40.3 | 40.3 |

## Support effects

| Hero | Effect | Formula | Level 40 |
|---|---|---|---|
| Murphy | Physical damage taken, whole squad (8 s) | 0.20 + 0.003 × level | 32% |
| Williams | Team Defense (10 s) | 0.35 + 0.005 × level | 55% |
| Marshall | Team Attack (8 s) | 0.12 + 0.0015 × level | 18% |
| Marshall | Own cooldown speed | 0.24 + 0.002 × level | 32% |
| Marshall | Damage taken by your highest-Attack ally | 0.09 + 0.001 × level | 13% |
| Carlie | Own energy damage taken | 0.28 + 0.004 × level | 44% |
| Carlie | Enemy energy damage dealt (5 s) | 0.105 + 0.0015 × level | 16.5% |
| Sarah | Aircraft heroes' Attack (10 s) | 0.12 + 0.001 × level | 15% at level 30 |
| Sarah | Back-row Aircraft damage against monsters | 0.21 + 0.0015 × level | 25.5% at level 30 |
| Lucius | Front row damage taken | 0.10 + 0.001 × level | 14% |
| Lucius | Team energy damage taken (8 s) | 0.10 + 0.0033 × level | 23.2% |
| Adam | Front row damage taken | 0.10 + 0.001 × level | 14% |
| Adam | Counter Defense duration | 7 + 0.06 × level | 9.4 s |

## Uptime

```math
uptime = \frac{duration}{cooldown}
```

| Buff | Lasts | Cooldown | Uptime |
|---|---|---|---|
| Murphy, front row | 8 s | 9.09 s | 88% |
| Williams, Defense | 10 s | 9.09 s | 100% |
| Adam, counterattacks | 9.4 s | 9.09 s | 100% |
| Lucius, energy reduction | 8 s | 9.09 s | 88% |
| Sarah, Attack | 10 s | 9.09 s | 100% |
| Marshall, Attack | 8 s | 8.45 s | 95% |

Cooldowns include Super Sensing's +10%, and Marshall's own +32%. Uptime starts after the first cast.
