# Worked examples

The numbers are invented to be easy to follow. The formulas are in the [complete reference](Formulas.md).

## 1. A full hit

A Tank hero attacks an Aircraft hero, who counters them. No season resistance.

| Input | Value |
|---|---|
| Attack A | 200,000 |
| Defense D | 40,000 |
| Skill coefficient c | 5.00 |
| Damage bonuses | +30% general, +32% energy |
| Target's reductions | 14% general, 20% energy |
| Target's gear resistance | 10% |
| Critical damage / reduction | 2.12 / 0.12 |
| Morale ratio | 1.20 |

```math
\frac{200000^2}{200000 + 2.5 \times 40000} = 133{,}333
```
```math
B = 1 + 0.30 + 0.32 = 1.62
\qquad
T = (1 - 0.14 - 0.20) \times (1 - 0.10) = 0.594
```
```math
hit = 133{,}333 \times 5 \times 1.62 \times 0.594 \times 0.80 \times 1.20 = 615{,}859
```

On a critical, × (2.12 − 0.12) = ×2: **1,231,718**.

## 2. Attack or damage bonus?

Same hero. Which is better: +10% Attack, or +10% damage?

- **+10% Attack** (A = 220,000): 220,000² ÷ 320,000 = 151,250, so **+13.4%**.
- **+10% damage** (B = 1.72): 1.72 ÷ 1.62, so **+6.2%**.

Attack wins by far here, for two reasons: it pays more than once against Defense, and the damage bonus is diluted in an existing total.
But an Attack buff shares its bracket with the lineup bonus. With a full lineup, a +10% battle buff is worth 1.30 ÷ 1.20 = +8.3% Attack, or about **+11.1%** damage.

## 3. Critical rate or critical damage?

```math
K = 1 + p\,(K_{crit} - 1)
```

With 50% critical rate and ×2.00: K = 1.50.

- +10% critical rate: 1 + 0.60 × 1.00 = 1.60, so **+6.7%**
- +10% critical damage: 1 + 0.50 × 1.10 = 1.55, so **+3.3%**

Break-even: rate and damage are worth the same when **p = K_crit − 1**. At ×2.00, critical rate is always better until 100%.

## 4. Is one more reduction worth it?

A front-row hero next to Murphy, hit by physical damage:

| Source | Reduction | Total | Damage taken |
|---|---|---|---|
| Stand Firm | 18% | 18% | ×0.82 |
| + Ironclad Barrier | 32% | 50% | ×0.50 |
| + own passive | 33% | 83% | **×0.25 (cap)** |
| + anything else | 10% | 93% | ×0.25 |

The last 8% of the passive, and everything after it, is wasted. A 10% *gear* resistance would still work: 0.25 × 0.90 = ×0.225.

## 5. Damage over time and Defense

Tesla has A = 200,000. How much is one tick worth, compared with the hit that applied it?

| Target's Defense | Tick ÷ hit | All 30 ticks |
|---|---|---|
| 0 | 3.00% | 90% |
| 1,000 | 2.14% | 64% |
| 10,000 | 0.65% | 20% |
| 40,000 | 0.25% | 8% |
| 100,000 | 0.16% | 5% |

Swift's Burn, with x = 10%:

| Target's Defense | Tick ÷ hit | All 10 ticks |
|---|---|---|
| 0 | 10.00% | 100% |
| 1,000 | 9.00% | 90% |
| 10,000 | 5.00% | 50% |
| 40,000 | 2.50% | 25% |
| 100,000 | 1.67% | 17% |

Against a boss with almost no Defense, one stack of Inductive Current is worth 90% of an extra hit. Against a player with 40,000 Defense, all 30 ticks together are worth about 8%. Burn holds up better, with 25%.
**Damage over time is mostly a boss weapon**, unless your target has very low Defense.

## 6. Five McGregor stacks

Each stack adds 20% to damage over time: 1 + 5 × 0.2 = **×2**.
The value is locked when each stack is applied, so the stacks McGregor adds *later* don't improve damage already running.

## 7. Attacking with 80% of your troops

A = 200,000 and D = 40,000 for both sides, r = 0.80:

- **Damage dealt:** 160,000² ÷ 260,000 = 98,462, against 133,333. That is **−26%**.
- **Damage taken:** your Defense drops to 32,000. 200,000² ÷ 280,000 = 142,857, so **+7%**.
- **Morale** also falls to 80%. If both sides were equal, enemy hits get ×1.25 on top: **+34%** in total.
- **HP:** if troops give half of your HP, 0.8 × (0.5 + 0.8 × 0.5) = **72%** left.

You deal 26% less, take 34% more, and have 28% less HP.

## 8. How many Tactics in a fight?

| Fight | Cooldown 10 s | With +10% (9.09 s) |
|---|---|---|
| 30 s | 3 | 3 |
| 90 s | 9 | 9 |
| 180 s | 18 | 19 |

The extra casts are rare: +10% cooldown speed often gives **no** extra Tactics in a short fight. The gain is that each cast comes earlier, so buffs line up differently.

## 9. Season: 94% or 100% resistance?

Required: 23,000. You have 21,700, so q = 94%.

- You deal ×0.88 and take ×0.6.
- With a +500 coffee (22,200, 96%): ×0.92 and ×0.4. You take a third less.
- With +500, Weekly Pass, Purgator and Protectors (22,950): **99%**, so ×0.98 and ×0.1.
- With 50 more: **100%**. Damage taken falls to ×0.0001.

Those last 50 points are worth more than the 1,250 before them.
