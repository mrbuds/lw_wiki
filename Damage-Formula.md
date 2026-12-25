# Damage formula

One formula covers world monsters, season elites, Giant Sandworm, Crystal Boss and PvP.

This page is the short version. See also the [complete formula reference](Formulas.md), the [skill coefficients](Skill-Scaling.md) and the [worked examples](Worked-Examples.md).

```
hit = A² / (A + 2.5 × D)
      × skill coefficient
      × (1 + damage bonuses)
      × damage reductions
      × type counter
      × morale
      × season resistance
      × critical
```

| Term | Meaning |
|---|---|
| **A** | Attacker's Attack in battle, after buffs and debuffs |
| **D** | Target's Defense in battle, after buffs and debuffs |
| **Skill coefficient** | The percentage in the skill text (474.7% = 4.747) |
| **Damage bonuses** | Added together: general, physical or energy, against monsters... |
| **Type counter** | See [Troop types](Types-and-Lineup.md) |
| **Morale** | Between 1 and 2, see [Morale](Morale-and-Troops.md) |
| **Season resistance** | See [Season 5](Season-5.md) |

## Attack against Defense

What matters is the ratio between Attack and Defense:

| Defense compared with Attack | Share of Attack that gets through |
|---|---|
| D = 0 | 100% |
| D = 0.1 × A | 80% |
| D = 0.2 × A | 67% |
| D = 0.4 × A | 50% |
| D = 1 × A | 29% |
| D = 2 × A | 17% |

Attack pays twice: it raises the base value *and* the share that gets through.
With low enemy Defense, +10% Attack gives about +10% damage. With very high Defense, it gives close to +21%.

## Damage reductions

Most reductions **add up**, and damage increases on the target are added to the same total:

```
1 − (all damage reduction + physical or energy reduction + ...) + (increased damage taken)
```

- This total can't go below **0.25**, so this family stops at **75% reduction**.
- A few reductions sit **outside** this total and multiply separately, so they still work at the cap. The "Damage Reduction" stat divides damage by (1 + value), and the damage resistance on gear multiplies by (1 − value).
- "Reduces damage taken from monsters" does nothing in PvP.

**In practice:** a tanky team often reaches the 75% cap from its skills alone. Another "−10% damage taken" may then change nothing.

## Criticals

- Critical chance = attacker's critical rate − target's critical resistance.
- Critical multiplier = attacker's critical damage − target's critical damage reduction.
- Bonuses gained during battle count in both.
- Example: 200% critical damage against 21% reduction gives ×1.79.

## Damage over time

This covers Tesla's Inductive Current, Swift's Burn and Fiona's Radiation. Each stack redoes the **whole formula** using only a share *x* of the Attack:

```
tick = (x × A)² / (x × A + 2.5 × D) × coefficient of the hit × bonuses
```

| Effect | x | Ticks | Duration | Stacks |
|---|---|---|---|---|
| Inductive Current (Tesla) | 3% | every second | 30 s | 3 per Missile hero, 15 max |
| Burn (Swift) | 10% (8% before the 16 December 2026 update) | every second | 10 s | 1 per Missile hero, 5 max |
| Radiation (Fiona) | 5% (**expected**) | every second | 20 s | 10 max |

- The value is **locked when the stack is applied**. Later buffs don't change it.
- At the maximum number of stacks, a new one is **refused**: it doesn't replace or refresh an old one. Confirmed for Inductive Current and Burn.
- Damage over time never crits.
- It **ignores everything that only affects auto attacks**, even when an auto attack applied it: Carlie's −12%, the auto-attack part of the Overlord's Armor, and Adam's +6% from Armor Break Counter.
- The same formula applies against monsters and against players.
- McGregor's stacks increase it by **20% each**, up to 5 stacks. They don't increase direct hits.
- Because the Attack share is small, Defense crushes these effects. They shine against low-Defense targets.
