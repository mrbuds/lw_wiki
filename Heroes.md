# Hero mechanics

This page lists behaviours the skill text doesn't make obvious. Percentages are for level 40 skills with a level 30 exclusive weapon. *Status names in italics are our translations and may differ from the English game.*

Every hero here also has Super Sensing: +20% HP, Attack and Defense, and +10% cooldown speed.

## Tank

### Murphy
- **Stand Firm**: the front row takes 18% less damage.
- **Ironclad Barrier**: 32% less physical damage for the front row, 8 s.
- *Mitigation* stacks (3 max) each cut **one auto attack** by 50%, or 75% with the level 30 weapon. They never reduce Tactics.
- With the level 30 weapon, the stack from his auto attacks goes to the ally with the lowest HP.

### Williams
- **Iron Will**: +55% Defense for the whole team, 10 s. Enemies also take 12% more energy damage for 4 s.
- Every 2 auto attacks, he locks the auto attacks of the front-row enemy with the **lowest Defense** for 1.3 s. That enemy can still use Tactics and counterattack.

### Marshall
- He attacks the enemy **directly opposite** his slot, not the closest one.
- **Command Strategy**: +18% Attack and +10% critical rate for the team, 8 s. After its first use, your highest-Attack unit focuses Marshall's target with its auto attacks, even while taunted.
- **Damage protection** (up to 13%) goes to the living ally with the highest Attack at the start of battle. Marshall can pick himself. It is chosen again every 90 s, sooner with cooldown speed.
- "Highest Attack" ignores buffs and debuffs received during battle. Ties are broken at random.
- Each auto attack makes the target easier to crit: 1% chance and 2% critical damage per stack, up to the number of Tank heroes.
- Level 30 weapon: after 3 Tactics, the Tactics cooldown of your highest-Attack hero is reset. The reset comes 2 s later, so a hero who has just fired can fire again at once.

### Kimberly
- **Barrage Strike** fires 16 rockets at random enemies, one every 0.1 s. Each rocket picks its target when it leaves, so none is aimed at an enemy already dead.
- Critical auto attacks give *Energy Amplification* stacks (up to the number of Tank heroes). Each stack gives +3% energy damage and one more rocket.
- Level 30 weapon: from 4 stacks, each rocket splashes 5% of its damage to 3 other enemies, criticals included.

### Stetmann
- Extra damage against shields.
- Every 3 auto attacks, he hits 3 back-row enemies.
- His Tactics always fires all its shots: with fewer enemies left, some are hit several times.
- Level 30 weapon: a full charge also gives him immunity to one control effect for 3 s.

## Aircraft

### DVA
- Starts battle with 2 charges per Aircraft hero (10 max). Each gives +3% energy damage, and each auto attack that hits uses one.
- **Steel Barrage**: hits all enemies, then gives +20% attack speed per Aircraft hero for 5 s (5 stacks max).
- Level 30 weapon: she strikes the 2 front-row enemies at the very start of battle.

### Carlie
- Enemy auto attacks deal 12% less damage **while she is alive**. The effect ends when she falls.
- **Inferno Blaze** hits everyone and lowers their energy damage by 16.5% for 5 s. A second strike, 0.3 s later, hits the back row and lowers Attack by 15%.

### Lucius
- Every 2 auto attacks, he shields the ally with the lowest HP *percentage* for 3 s. The shield is worth 2.5% of **his own** max HP. A new one refills the previous one instead of adding to it.
- **Knight's Spirit** shields all heroes for 8 s and lowers their energy damage taken by 23%. Aircraft heroes get another 15%.
- Level 30 weapon: when one of his shields **breaks**, its owner gains +6% attack speed for 5 s, up to 3 stacks. It doesn't create a new shield.
- His shields scale with his HP, so HP gear on him protects the whole team.

### Schuyler
- **Blast Frenzy**: hits 3 enemies, back row first. Each has a 20% chance to be stunned for 2 s. If the stun fails, *Disruption* applies for 9 s.
- A stunned enemy whose Tactics is ready **wastes it**: it fails and goes back on cooldown.
- *Disruption* cancels the next stat buff the target would receive.
- Level 30 weapon: the first Tactics is guaranteed to stun at least one enemy.

### Morrison
- **Armor-Piercing Shot**: 20 hits on random enemies, each aimed as it leaves. Each lowers Defense by 5%, up to 5 stacks, for 9 s.
- Some of his shells deal a percentage of the target's **current** HP, so they are strongest early.

## Missile

### Tesla
- *Inductive Current*: see [damage over time](Damage-Formula.md#damage-over-time). 3 stacks per Missile hero, 15 max.
- **Electric Grid Lockdown** hits 3 enemies, back row first, and adds 2 stacks to each.
- A target already at the maximum refuses new stacks. The old ones keep running.
- Level 30 weapon: each auto attack, counterattacks included, adds 1 stack to a random **back-row** enemy, never the one he just hit. His Tactics also deals +1% damage per stack on the target, up to 15%.

### Swift
- **Targeted Strike** aims at the enemy with the lowest HP *percentage*. At the start, when everyone is full, the target is random.
- His Tactics always fires its 3 shots: with fewer enemies left, some are hit several times.
- *Burn* is worth **10% of his Attack per second** for 10 s (8% before 16 December 2026).
- With the level 10 weapon, each Tactics gives him +10% Attack until the end of battle, up to 4 times. He gets stronger in long fights.

### McGregor
- **Unyielding Heart** taunts 4 enemies for 8 s and lowers their Attack. Taunted enemies aim their **auto attacks** at him. Tactics ignore the taunt.
- His stacks last until the end of battle (5 max). Each makes the target take **20% more damage over time** and lose 2.5% Attack. Direct hits don't benefit from the 20%.
- This makes him a natural partner for Tesla and Swift.

### Adam
- **Counter Defense**: heroes who are hit answer with an auto attack, at most once per second each. At high stars this covers the whole team.
- The front row takes 14% less damage. For Missile heroes, this doubles during Counter Defense.
- Since counterattacks need incoming hits, he is strongest against enemies that attack often.

### Fiona
- **Double Trajectory** adds a *Radiation* stack that deals damage over time.
- Level 30 weapon: **Atomic Blast** also removes 2 enemy buffs.

## Exclusive weapon milestones

| Weapon level | Effect |
|---|---|
| 1 | Improves one of the hero's base skills, usually the auto attack |
| 10 | Improves another skill, usually the Tactics |
| 20 | Type Specialist: +7.5% HP, Attack and Defense for all your heroes of that type |
| 30 | A new effect or a major upgrade |
