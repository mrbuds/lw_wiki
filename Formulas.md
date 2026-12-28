# Complete formula reference

Every formula we have, in one place. Unless marked **expected**, each one matches real battles.
For an easier introduction, start with the [damage formula](Damage-Formula.md). For numbers, see [worked examples](Worked-Examples.md).

**Notation:** Σ is a sum of bonuses written as decimals (20% = 0.20), and *r* is troops at the start ÷ squad capacity. In Attack and Defense, the "Warmind - One Against Ten" tactics card (value *c*) replaces *r* with 1 − (1 − *r*)(1 − *c*).

- [1. Attack](#1-attack)
- [2. Defense](#2-defense)
- [3. HP](#3-hp)
- [4. Base hit](#4-base-hit)
- [5. Damage bonuses](#5-damage-bonuses)
- [6. Reductions](#6-reductions)
- [7. Type counter](#7-type-counter)
- [8. Critical hits](#8-critical-hits)
- [9. Morale](#9-morale)
- [10. Damage over time](#10-damage-over-time)
- [11. Overlord](#11-overlord)
- [12. Drone](#12-drone)
- [13. Shields](#13-shields)
- [14. Cooldowns and flight time](#14-cooldowns-and-flight-time)
- [15. Troop losses](#15-troop-losses)
- [16. Season resistance](#16-season-resistance)
- [17. Special modes](#17-special-modes)

## 1. Attack

```math
A = r \times \Big[ \big( A_{base}(1 + \Sigma_{\%}) + A_{flat} + (1 + b_{troop})\,T_{atk} \big)(1 + L + \Sigma_{up} - \Sigma_{down}) + A_{fixed} \Big]
```

| Symbol | Meaning |
|---|---|
| A_base | Hero's own Attack, from level and stars |
| Σ% | Attack percentages: general, hero type, heroes deployed, rally... |
| A_flat | Flat Attack, such as gear |
| T_atk | Troop Attack = capacity × (Attack per troop + research) |
| b_troop | "Unit Attack Boost". 0.27 to 0.60 depending on the account |
| L | [Lineup bonus](Types-and-Lineup.md): 0.05, 0.15 or 0.20 |
| Σup, Σdown | Attack buffs and debuffs gained **during** battle |
| A_fixed | Flat Attack from the exclusive weapon and the Overlord. **Never multiplied** by lineup or buffs |

- Against monsters, the Attack bonus that applies **inside your own Warzone** is part of Σ%. The bonus for fights outside it isn't.

- Carlie's −15% Attack, from her second strike or Pebble, goes in **Σ%**, not in Σdown.

Two consequences:
- Percentages of the same group add up. +10% and +20% give +30%, not +32%.
- Lineup and battle buffs share one bracket. With L = 0.20, Marshall's +18% is really 1.38 ÷ 1.20 = **+15%**.

## 2. Defense

```math
D = r \times \Big[ \big( D_{base}(1 + \Sigma_{\%}) + D_{flat} + (1 + b'_{troop})\,T_{def} \big)(1 + L + \Sigma_{up} - \Sigma_{down}) + D_{fixed} \Big]
```

Same structure as Attack. For a monster:

```math
D_{monster} = D_{base}(1 + \Sigma_{\%})(1 + \Sigma_{up} - \Sigma_{down})
```

## 3. HP

```math
HP = HP_{weapon} + HP_{overlord} + (1 + L)\Big[ HP_{base}(1 + \Sigma_{\%}) + HP_{flat} + (1 + b''_{troop})\,T_{hp} \Big]
```

- Exact against monsters, and within 1 to 4% in PvP.
- HP from the exclusive weapon and the Overlord is outside the lineup bonus.

With missing troops, they count **twice**:

```math
HP_{start} = r \times (HP_{hero} + r \times HP_{troops})
```

HP_hero and HP_troops are the two parts of the HP at full strength.

## 4. Base hit

```math
hit = \frac{A^2}{A + 2.5\,D} \times c \times B \times T \times C \times M \times S \times K
```

| Symbol | Meaning | Section |
|---|---|---|
| c | Skill coefficient | [Skill scaling](Skill-Scaling.md) |
| B | Damage bonuses | 5 |
| T | Reductions | 6 |
| C | Type counter | 7 |
| M | Morale | 9 |
| S | Season resistance | 16 |
| K | Critical | 8 |

The final damage of each hit is rounded **down** to a whole number.

**Marginal value of Attack.** With p = A ÷ (A + 2.5D), the share that gets through:

```math
\frac{\Delta hit}{hit} \approx (2 - p)\,\frac{\Delta A}{A}
\qquad\qquad
\frac{\Delta hit}{hit} \approx -(1 - p)\,\frac{\Delta D}{D}
```

- If p = 100%, 1% more Attack gives 1% more damage.
- If p = 50%, 1% more Attack gives 1.5% more damage.
- If p = 20%, 1% more Attack gives 1.8% more damage.

## 5. Damage bonuses

```math
B = 1 + \Sigma_{general} + \Sigma_{physical\,or\,energy} + \Sigma_{hero\,type} + \Sigma_{vs\,monsters} - \Sigma_{damage\,dealt\,down}
```

- All of them add up, so each new bonus is worth less than the last.
- In PvP, "against monsters" bonuses are removed.
- **B never goes below 1.** "Damage dealt reduced" effects, like Carlie's, only cancel damage bonuses: a unit without any bonus isn't weakened at all.

Real gain of a new bonus *x* when you already have B:

```math
gain = \frac{x}{B}
```

With B = 1.80, a +10% bonus gives +5.6% damage.

## 6. Reductions

```math
T = \max(1 - \Sigma_{red} + \Sigma_{taken\,up},\ 0.25) \times (1 - R_{gear}) \times \frac{1}{1 + R_{div}}
```

| Term | What goes in |
|---|---|
| Σred | "Damage taken" reductions: general, physical or energy, and from monsters (PvE only) |
| Σtaken up | "Increased damage taken", such as the drone's +25% |
| R_gear | Damage resistance from gear: general + physical or energy |
| R_div | "Damage Reduction" stat: general + against your hero type |

**The cap hides debuffs too.** With Σred = 1.00, the bracket is 0 and the result stays at 0.25. Adding +25% damage taken brings it to 0.25: **no change at all**.

Relative value of one more reduction *x*, before the cap:

```math
\text{damage taken multiplied by}\quad \frac{1 - \Sigma_{red} - x}{1 - \Sigma_{red}}
```

From 60% to 70% reduction, you take 25% less damage. From 0% to 10%, only 10% less.

### Auto attacks and counterattacks

Auto attacks and counterattacks have one more multiplier. What the attacker deals and what the target takes **add up** in it:

```math
1 + \Sigma_{attacker} + \Sigma_{target}
```

| Side | What goes in |
|---|---|
| Attacker, auto attacks | McGregor's Ironclad −25%, enemy Carlie −12%, her Pebble −8% |
| Attacker, counterattacks | Adam's Spike Armor +6% |
| Target, both | Adam's Armor Break Counter +6%, the Overlord's Armor (a reduction) |

Example: McGregor in Ironclad (−25%) hits a target under Armor Break Counter (+6%): 1 − 0.25 + 0.06 = 0.81, not 0.75 × 1.06 = 0.795. Tactics ignore this multiplier.

## 7. Type counter

```math
C = \begin{cases}
0.80 + m - n & \text{the target counters the attacker} \\
(1 + g) \times (1 - r) & \text{the attacker counters the target} \\
1 & \text{otherwise}
\end{cases}
```

- *m*: the attacker's bonus that softens the penalty (0.005 to 0.03 depending on the account)
- *n*: the target's counter resistance
- *g*: the attacker's "damage when countering" bonus
- *r*: the target's "damage taken when countered" reduction (0.005 to 0.045 depending on the account). Seen against monsters only

## 8. Critical hits

```math
p_{crit} = \min(\max(rate - resist,\ 0),\ 1)
\qquad
K_{crit} = CD - CD_{red}
```

Average over many hits:

```math
K = 1 + p_{crit}\,(K_{crit} - 1)
```

CD is the critical damage (2.00 = double damage). Battle buffs count in every term.

## 9. Morale

```math
morale = \sum_{units} (v + t)\,N\,(1 + \Sigma_{morale})
\qquad
M = \min(\max(\frac{morale_{you}}{morale_{enemy}},\ 1),\ 2)
```

- *v*: [morale value of the troop tier](Morale-and-Troops.md#troop-values)
- *t*: flat morale bonus from tier 11 research
- *N*: troops at the start, Overlord's troops included

The enemy's hits on you use the inverse ratio, with the same limits.

## 10. Damage over time

One stack, one tick, for a share *x* of Attack:

```math
tick = \frac{(xA)^2}{xA + 2.5\,D} \times c \times B \times T \times C \times M \times (1 + 0.2\,n)
```

- *c*: coefficient of the hit that applied the stack
- *n*: McGregor stacks on the target when the stack was applied (0 to 5)
- The first tick lands 1 s after the stack is applied.
- No critical, and the value never changes afterwards.
- When the target already has the maximum number of stacks, the new one is refused.

Compared with the hit that applied it (without critical):

```math
\frac{tick}{hit} = x^2\,\frac{A + 2.5\,D}{xA + 2.5\,D}
```

With no Defense, this is exactly *x*. As Defense rises, it falls towards *x²*.

## 11. Overlord

```math
A = \big( A_{own} + (1 + b_{troop})\,T_{atk} \big)(1 + L + \Sigma_{up})
```
```math
D = \big( D_{own} + (1 + b'_{troop})\,T_{def} \big)(1 + L + \Sigma_{up} - \Sigma_{down})
```
```math
HP = (1 + L)\big( HP_{own} + (1 + b''_{troop})\,T_{hp} \big)
```

Coefficient of the basic attack and of Furious Hunt:

```math
c = (c_0 + 0.0225 \times level) \times \begin{cases} 1.75 & \text{against a monster} \\ 1 & \text{in PvP} \end{cases}
```

| Riot Shot stars | 0★ | 1–2★ | 3–4★ | 5–6★ |
|---|---|---|---|---|
| c₀ | 1.00 | 1.25 | 1.50 | 1.75 |

- Furious Hunt uses c₀ = 1.75 from 3★.
- From 2★, each critical also gives Riot Shot +1% damage (1.5% at 4 and 5★, 2% at 6★), up to 5 stacks.
- Brutal Roar gives the Overlord a critical rate of 0.06 + 0.003 × level at 2 to 4★, and 0.12 + 0.003 × level at 5★.

## 12. Drone

```math
shot = K \times (1 + \Sigma_{drone}) \times \frac{A_d^2}{A_d + 2.5\,D}
```

```math
A_d = A_{sheet}\,(1 + \Sigma_{attack}) + G + (G - P)\,(1 + b)
```

- *G*: Attack the drone gives each hero.
- *P*: the part of *G* that comes from the drone's components.
- *b*: extra bonus of the highest ranks, 0 before.
- *Σdrone*: the "drone damage" bonus.
- The target's damage reductions apply as usual. The shot can't be a critical and isn't affected by morale.
- ×0.8 against Aircraft units.

The multiplier *K* and the mark left on the targets depend on the drone's rank:

| Drone level | K against monsters | K against players | Targets take more damage |
|---|---|---|---|
| Below 30 | 5.33 | 3.55 | No |
| 30 | 5.36 | 3.57 | +20% for 3 s |
| 50 | 8.57 | 4.28 | +20% for 3 s |
| 70 | 9.59 | 4.80 | +25% for 3 s |
| 90 | 13.99 | 5.59 | +25% for 3 s |
| 110 | 14.21 | 5.68 | +25% for 4 s |
| Last two ranks | 19.49 | 6.50 | +25% for 4 s |

Ranks 70, 110 and the last one are confirmed against monsters. The others are **Expected**, from the game's data.

## 13. Shields

| Source | Amount | Duration |
|---|---|---|
| Lucius, every 2 auto attacks | 0.025 × Lucius's max HP | 3 s |
| Lucius, Tactics | 0.025 × Lucius's max HP | 8 s |
| Drone shield chip | 1,200,000 + 80,000 × chip level | 9 s, at the start and at 90 s |

Lucius's skill text rounds 2.5% up to 3%.

The shield from his auto attacks takes 0 to 0.4 s to reach the ally. Its 3 s start when it arrives.

HP you must remove to kill a unit, through its reductions:

```math
HP_{effective} = \frac{HP + shields}{T}
```

## 14. Cooldowns and flight time

```math
CD_{Tactics} = \frac{CD_{base}}{1 + \Sigma_{cooldown}}
\qquad
interval_{auto} = \frac{interval_{base}}{1 + \Sigma_{attack\,speed}}
```

```math
casts = \Big\lfloor \frac{duration}{CD} \Big\rfloor \quad \text{(the first cast comes after one full cooldown)}
```

**Positions**, in game units (side, distance behind the front line):

| Slot | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| Side | −2.5 | 2.5 | −5 | 0 | 5 |
| Depth | 0 | 0 | 6.1 | 6.1 | 6.1 |

The two front lines are 22.4 apart, and equal slot numbers face each other:

```math
distance = \sqrt{\Delta side^2 + (22.4 + depth_1 + depth_2)^2}
\qquad
time = \frac{distance}{1.25 \times speed}
```

Most skills have speed 20. That gives these flight times in ms:

| From \ to | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| **1** | 896 | 918 | 1144 | 1144 | 1179 |
| **2** | 918 | 896 | 1179 | 1144 | 1144 |
| **3** | 1144 | 1179 | 1384 | 1398 | 1441 |
| **4** | 1144 | 1144 | 1398 | 1384 | 1398 |
| **5** | 1179 | 1144 | 1441 | 1398 | 1384 |

The target order of a normal auto attack follows from it (ties go to the lowest slot):

| Your slot | Attacks in this order |
|---|---|
| 1 | 1, 2, 3, 4, 5 |
| 2 | 2, 1, 4, 5, 3 |
| 3 | 1, 2, 3, 4, 5 |
| 4 | 1, 2, 3, 4, 5 |
| 5 | 2, 1, 5, 4, 3 |

Slot 4 is the exception: its shots leave from the center (side 0), but it picks its target as if its side were −2.5.

An enemy Overlord is aimed at as a front-row unit, on the side of slot 3. So once slot 1 has fallen, slot 4 shoots the Overlord before slot 2.

## 15. Troop losses

```math
lost = \sum_{units} N_{start} \times \min(\frac{damage\ taken}{HP_{start}},\ 1)
```

Damage absorbed by shields is not counted. See [Troop losses](Troop-Losses.md).

## 16. Season resistance

With q = your resistance ÷ required resistance, rounded **down** to a whole percent:

```math
S_{dealt} = \begin{cases} 1 & q \ge 1 \\ 1 - 2(1 - q) & 0.51 \le q < 1 \\ 0.01 & q = 0.50 \end{cases}
```
```math
S_{taken} = \begin{cases} 0.0001 & q \ge 1 \\ 10\,(1 - q) & 0.75 \le q < 1 \\ 2.5 + 25\,(0.75 - q) & 0.51 \le q < 0.75 \\ 9 & q = 0.50 \end{cases}
```

Damage taken per damage dealt is what decides a fight:

| q | Dealt | Taken | Taken ÷ dealt |
|---|---|---|---|
| 99% | 0.98 | 0.1 | 0.10 |
| 95% | 0.90 | 0.5 | 0.56 |
| 90% | 0.80 | 1.0 | 1.25 |
| 85% | 0.70 | 1.5 | 2.14 |
| 80% | 0.60 | 2.0 | 3.33 |
| 75% | 0.50 | 2.5 | 5.00 |

Values below 85% are **expected**.

## 17. Special modes

**Crystal Boss**, with *h* bonus heroes and *s* = 0.30 for five heroes of the same type (otherwise 0):

```math
hit_{hero} = 2 \times \frac{A^2}{A + 2.5D} \times c \times B \times T \times K \times (1 + 0.20\,h + s)
```

For the Overlord, 1.75 becomes 1.75 + 0.20 *h*.

**Code Boss**:

```math
T = 1 + f + \Sigma_{taken\,up} - \Sigma_{red}
\qquad f = \begin{cases} 0.75 & \text{favoured type} \\ 0.25 & \text{other types} \end{cases}
```

- With no other effect, a favoured hero deals 1.75 ÷ 1.25 = **1.40 times** the damage of another.
- The boss's Defense is about 20, so A² ÷ (A + 2.5D) is almost equal to A.
- Morale depends on the number of heroes. For example: ×2 with five, ×1.89 with four, ×1.48 with three.

**Rampage Bosses**:

- The normal formula against monsters applies, with no season resistance.
- *f* is the same as for the Code Boss: **+75%** damage from the favoured type and **+25%** from the others, added to T.
- The "+50%" shown in the game is the difference between the two. With the boss's own damage reduction (about 6%), a favoured hero really deals about **1.42 times** the damage of another.
- The boss has far more soldiers than any squad, so your morale multiplier stays at **×1**.
- The boss's hits are negligible: only damage counts.
- Shadow Fighter favours Tank and Shadow Guard favours Aircraft. Shadow Colossus should favour Missile Vehicle (**Expected**).
