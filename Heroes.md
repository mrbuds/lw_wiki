# Hero mechanics

How the skills of 16 heroes really behave in battle.

> **⚠ marks a skill whose in-game text is wrong.** This page gives the real behaviour. The full list is in [When the game text is wrong](Game-Text-Errors.md).

Percentages are for 5-star heroes with level 40 skills and a level 30 exclusive weapon, unless noted. For other levels, see [Skill scaling](Skill-Scaling.md). Sarah's are for level 30 skills. For fewer stars, see [What stars change](#what-stars-change).

**Contents:** [Rules for every hero](#rules-for-every-hero) · [Who aims at whom](#who-aims-at-whom) · [Status effects](#status-effects) · [What stars change](#what-stars-change) · [Tank](#tank) · [Aircraft](#aircraft) · [Missile](#missile) · [Awakened heroes](#awakened-heroes) · [Exclusive weapons](#exclusive-weapon-milestones)

## Rules for every hero

- **Super Sensing**: every hero here has +20% HP, Attack and Defense, and +10% cooldown speed.
- **Tactics cooldown**: 10 s in the text, so 9.09 s with Super Sensing. Marshall is the exception: 12 s in the text, 8.45 s in practice.
- **Damage is calculated on impact**, with the buffs and debuffs active at that moment. Only damage over time is locked when applied.
- **The same buff doesn't add up with itself.** Casting it again restarts its duration. Only effects described as *stacks* accumulate.
- **Stacks with a duration** each have their own timer. At the maximum, a new stack replaces the oldest one. Damage over time is the exception: at the maximum, new stacks are refused.
- **"Highest Attack"** means Attack at the start of battle. Buffs and debuffs received in battle are ignored, and ties are broken at random.
- **"Lowest HP"** means the lowest *percentage*, not the lowest amount.
- Multi-shot skills keep all their shots when few enemies are left: several can hit the same target.

## Who aims at whom

| Hero | Auto attack | Tactics |
|---|---|---|
| Murphy | Closest enemy | Buffs only |
| Williams | Closest enemy | Buffs, and debuffs on all enemies |
| Marshall | Enemy directly opposite | Buffs only |
| Kimberly | Closest enemy | 16 rockets or more, random enemies |
| Stetmann | Closest enemy | 5 shots, random enemies |
| DVA | Closest enemy | All enemies |
| Carlie | Closest enemy | All enemies, then 1 in the back row |
| Lucius | **Random front-row** enemy | Buffs only |
| Schuyler | Closest enemy | 3 enemies, back row first |
| Morrison | Closest enemy | 20 shots, front row favoured |
| Sarah | Closest enemy | All enemies |
| Tesla | Closest enemy | 3 enemies, back row first |
| Swift | **Lowest HP percentage** | 3 random enemies |
| McGregor | **Random front-row** enemy | Taunts 4 enemies, back row first |
| Adam | **Random** enemy | Buffs only |
| Fiona | Closest enemy | All enemies |

Three things can redirect an **auto attack**, never a Tactics: McGregor's taunt, Marshall's focus order, and the fall of the target. Marshall's order wins over the taunt.

## Status effects

| Effect | From | What it does |
|---|---|---|
| **Stun** | Schuyler | 2 s. No auto attack, no counterattack. A Tactics that becomes ready fails and goes back on cooldown |
| **Overwhelm** | Williams | No auto attack. Tactics and counterattacks still work |
| **Disruption** | Schuyler | The next stat buff received is cancelled, then Disruption disappears |
| **Taunt** | McGregor | Auto attacks go to McGregor. Tactics don't care |
| **Mitigation** | Murphy | Cuts the next auto attack received, then one stack is lost. 3 stacks max. Never reduces a Tactics or a counterattack. It takes 0 to 0.9 s to reach the ally: a hit that lands before isn't reduced |
| **Fury** | McGregor | +20% damage *over time* taken and −2.5% Attack per stack, 5 max, until the end of battle |
| **Weakness Detection** | Marshall | +1% chance to be crit and +2% critical damage taken per stack, until the end of battle |
| **Inductive Current, Burn, Radiation** | Tesla, Swift, Fiona | [Damage over time](Damage-Formula.md#damage-over-time) |

A stun or an Overwhelm doesn't delay the shots that follow: the attacks missed are simply lost.

## What stars change

Stars don't only raise numbers: some change who a Tactics reaches. These bonuses come from the stars, **not from the exclusive weapon**.

Each season lets you upgrade one specific hero from SSR to UR: Mason (Season 1), Violet (2), Scarlett (3), Sarah (4), Venom (5), Braz (6). Season 7 should bring Scarlett back (**Expected**). They start at **3★** as UR: their UR versions have no 0–2★ stage.

| Hero | Tactics | 0–1★ | 2★ | 3★ | 4★ | 5★ |
|---|---|---|---|---|---|---|
| **Murphy** | Ironclad Barrier protects | Front row | Front row | Front row | **Whole squad** | Whole squad |
| **Williams** | Iron Will protects | Front row | Front row | **Whole squad** | Whole squad | Whole squad |
| **Kimberly** | Rockets | 8 | 12 | 12 | 16 | 16 |
| **Stetmann** | Electric balls | 3 | 4 | 4 | 5 | 5 |
| **Morrison** | Shots | 10 | 15 | 15 | 20 | 20 |
| **Schuyler** | Targets | 1 | 2 | 2 | 3 | 3 |
| **McGregor** | Enemies taunted | 2 | 3 | 3 | 4 | 4 |
| **Swift** | Attack gained per Tactics, 4 times at most | None | +5% | +5% | +10% | +10% |
| **Lucius** | Extra energy protection for Aircraft heroes | None | 7% | 7% | 15% | 15% |

With the level 30 weapon, Stetmann always fires 5 balls.

Durations and values grow too:

- **Murphy**: the Barrier lasts 6 s at 1★, 7 s at 3★ and 8 s at 5★. It gets 5% stronger at 2★.
- **Williams**: +10% Defense at 1★ and again at 4★. Iron Will lasts 8 s at 2★ and 10 s at 5★.
- **Marshall**: +10% critical rate for the squad at 2★. +3% Attack at 3★ and at 5★. Full Assault lasts 7 s at 1★ and 8 s at 4★.
- **Kimberly**: more damage per rocket at 1★, 3★ and 5★.
- **McGregor**: 2% more Attack reduction at 1★, 3★ and 5★.

---

## Tank

### Murphy
*Physical damage. Auto attack every 1.6 s.*

| Skill | Effect |
|---|---|
| **Cannon Fire II** | 572.4%. Every 2 auto attacks, 1 Mitigation stack to a front-row ally |
| **Ironclad Barrier II** (Tactics) | **Whole squad** takes 32% less *physical* damage for 8 s. 1 Mitigation stack to 3 allies [⚠](Game-Text-Errors.md) |
| **Stand Firm** | Front row takes 18% less damage, all battle |
| **Power Armor** (weapon 30) | Mitigation cuts 75% instead of 50% |

- With Power Armor, the stack from his auto attacks goes to the ally with the **lowest HP percentage**. The three from his Tactics go to the front row first.
- A Mitigation stack has no time limit: it waits for the next auto attack.
- From 4 stars, Ironclad Barrier covers the back row and the Overlord too. This comes from his stars, not from his weapon.
- His Barrier does nothing against energy damage: Kimberly, Stetmann, DVA, Schuyler and Tesla ignore it.
- When several units act at the same instant, he goes **last**.

### Williams
*Physical damage. Auto attack every 1.35 s.*

| Skill | Effect |
|---|---|
| **Blast Shell II** | 474.7%. Every 2 auto attacks, Overwhelm for 1.3 s on the front-row enemy with the **lowest Defense** |
| **Iron Will II** (Tactics) | +55% Defense for the whole squad, 10 s. All enemies take 12% more *energy* damage for 4 s |
| **Fire Lockdown** | After his Tactics, Overwhelm for 4 s on the back-row enemy with the **highest Defense** |
| **All-Around Armor** | He takes 33% less damage |

- Iron Will lasts longer (10 s) than its cooldown (9.09 s), so the Defense bonus is permanent after the first cast.
- From 3 stars, the Defense bonus covers the whole squad, even without the weapon. The energy damage bonus needs the level 30 weapon.
- The energy bonus helps Kimberly, Stetmann, DVA, Schuyler and Tesla. Physical heroes get nothing from it.
- His Overwhelm lasts 1.3 s out of every 2.7 s, so his front-row target loses roughly half of its auto attacks.
- When several enemies have the same Defense, each Overwhelm picks one of them **at random**. Zombie Invasion bosses all have 0 Defense: the two front ones share it, and so do the three back ones.

### Marshall
*Physical damage. Auto attack every 1.25 s.*

| Skill | Effect |
|---|---|
| **Command: Focus Fire** | 444.4% on the enemy **directly opposite**. 1 Weakness Detection stack |
| **Command: Full Assault** (Tactics) | +18% Attack and +10% critical rate for the squad, 8 s |
| **Rapid Start** | +32% cooldown speed for himself. The ally with the highest Attack takes 13% less damage |
| **Command: Ultimate Reset** (weapon 30) | Every 3 Tactics, resets the Tactics of the ally with the highest Attack |

- **Weakness Detection** goes up to 1 stack per Tank hero in the squad, 5 max.
- **Focus order**: from his first Tactics, the ally with the highest Attack aims its auto attacks at Marshall's target. The order lasts 9 s and he renews it every 8.45 s, so it never really stops.
- **Rapid Start's protection** is given when battle starts. Marshall can receive it himself. It is assigned again every 90 s, sooner with cooldown speed, among the living allies.
- **Ultimate Reset** comes 2 s after his third Tactics. If that hero has just fired, it fires **again at once**. It also gives +10% Attack and +10% critical rate for 3 s.
- His squad buff is up about 95% of the time.

### Kimberly
*Energy damage. Auto attack every 1.55 s.*

| Skill | Effect |
|---|---|
| **Energy Assault II** | 549.8% on the **closest** enemy. A critical hit gives 1 Energy Amplification stack [⚠](Game-Text-Errors.md) |
| **Barrage Strike II** (Tactics) | 16 rockets of 337.5% on random enemies, one every 0.1 s |
| **Energy Boost** | +32% energy damage |
| **Lethal Fireworks** (weapon 30) | From 4 stacks, each rocket splashes 5% of its damage to 3 other enemies |

- **Energy Amplification**: +3% energy damage and **+1 rocket** per stack, up to 1 per Tank hero, 5 max. Stacks last until the end of battle.
- She needs at least 4 Tank heroes to reach the 4 stacks required by Lethal Fireworks.
- Only her **auto attacks** build stacks. Critical rockets don't.
- Each rocket picks its target when it leaves, so none is aimed at an enemy already dead.
- The splash includes the critical of the rocket, and isn't recalculated against each target's Defense.
- Critical rate is worth more on her than on most heroes: it also brings her stacks sooner.

### Stetmann
*Energy damage. Auto attack every 1.45 s.*

| Skill | Effect |
|---|---|
| **Shield-Break Pulse** | 519.5%, plus 100% of Attack against shields |
| **EM Charge** | Every 3 auto attacks, 120% on 3 back-row enemies, plus 100% of Attack against shields |
| **Lightning Rush** (Tactics) | **5** shots of 805.9% on random enemies |
| **Critical Charge** | +32% critical rate |
| **Tesla Barrier** (weapon 30) | Every 3 auto attacks, a 3 s barrier that blocks 1 control effect |

- With five enemies alive, each one is hit once. With fewer enemies, all 5 shots still leave and some targets are hit several times.
- The "shield damage" part only exists if the target has a shield. It never touches HP. It lands just before the hit, is worth exactly 100% of his Attack, and ignores Defense, damage reductions and criticals.
- **EM Charge** leaves together with the third auto attack.

---

## Aircraft

### DVA
*Energy damage. Auto attack every 1.35 s, the first one at 1.65 s.*

| Skill | Effect |
|---|---|
| **Vortex Missile II** | 474.7% |
| **Steel Barrage II** (Tactics) | 836.6% on all enemies, then Storm Surge [⚠](Game-Text-Errors.md) |
| **Precision Upgrade** | +32% critical rate |
| **Overdrive** (weapon 30) | At the very start, 718.2% on the 2 front-row enemies, then Storm Surge |

- **Vortex Overload**: 2 stacks per Aircraft hero at the start, 10 max. Each gives +3% energy damage. Every auto attack that hits uses one, and they **never come back**.
- With 5 Aircraft heroes, that is +30% for her opening, gone after 10 auto attacks.
- **Storm Surge**: +20% attack speed per Aircraft hero, 5 stacks max, for 5 s. It speeds up auto attacks only.
- Both depend on the number of Aircraft heroes in the squad, herself included.

### Carlie
*Physical damage. Auto attack every 1 s.*

| Skill | Effect |
|---|---|
| **Dual-string Rocket** | Auto attack on the closest enemy |
| **Inferno Blaze II** (Tactics) | 207.5% on all enemies, who deal 16.5% less *energy* damage for 5 s |
| **Second strike** | 0.3 s later, 360% on 1 back-row enemy, whose Attack drops by 15% for 5 s |
| **Energy Adaption II** | She takes 44% less energy damage. Enemy auto attacks deal 12% less damage |
| **Pebble Strike!** (weapon 30) | Summons Pebble, see below |

- The −12% on enemy auto attacks **ends when she falls**. It doesn't affect counterattacks, or the [damage over time](Damage-Formula.md#damage-over-time) left by an auto attack.
- The second strike has a fixed 360%: it doesn't grow with the skill level. Its target is drawn **at random** in the back row on every cast.
- The −15% Attack (second strike and Pebble) only counts on the hero's **base Attack**, like an Attack percentage from gear. In practice the target deals about **3% less damage**, not 15%.
- **Pebble**: arrives on her second Tactics, or 1 s after she falls if that comes first. Only once per fight. A Tactics cancelled by a stun doesn't count.
  - Enemy auto attacks deal 8% less damage for the rest of the fight, even after Carlie falls.
  - The enemy hero with the **highest Attack** takes 360% and loses 15% Attack for 5 s.
  - Pebble hits with Carlie's stats and buffs as they were when it arrived, but **without the morale bonus** and without her bonus damage to monsters.
  - A boss's Carlie calls Pebble at the very start of the fight.

### Lucius
*Physical damage. Auto attack every 1 s.*

| Skill | Effect |
|---|---|
| **Lightning Triple Strike II** | 361.1% on a random front-row enemy. Every 2 auto attacks, a small shield for 3 s [⚠](Game-Text-Errors.md) |
| **Knight's Spirit II** (Tactics) | Squad takes 23.2% less energy damage, plus a shield, for 8 s [⚠](Game-Text-Errors.md) |
| **Silver Armor** | Front row takes 14% less damage and another 14% less energy damage |
| **Shield Breaker** | When one of his shields breaks, its holder gains +6% attack speed for 5 s, 3 stacks max |

- Each shield is worth **2.5% of Lucius's max HP**, not the holder's. HP gear on him protects the whole squad.
- The small shield goes to the hero with the lowest HP *percentage*, never to the Overlord. A new one refills the previous one instead of adding to it.
- Aircraft heroes get **another 15%** energy reduction from Knight's Spirit. The game doesn't mention it.
- Shield Breaker needs the shield to be **broken by damage**. A shield that simply expires gives nothing. It never creates a new shield.
- He is at his best against energy damage. Against a physical squad, only the shields and half of Silver Armor remain.

### Schuyler
*Energy damage. Auto attack every 1 s.*

| Skill | Effect |
|---|---|
| **Disruptive Beam** | 361.1%, 20% chance to apply Disruption for 2 s |
| **Plasma Blast** (Tactics) | 1084% on 3 enemies, back row first. 20% chance each to Stun for 2 s, otherwise Disruption for 9 s [⚠](Game-Text-Errors.md) |
| **Antimatter Armor** | +43% Attack |
| **EMP Overdrive** (weapon 30) | The first Tactics is sure to stun at least 1 enemy |

- Plasma Blast stuns or disrupts **when it is fired**, not when it lands. The Disruption from her auto attack applies on impact.
- When several units act at the same instant, she goes **first**. Enemy buffs cast at that moment are already cancelled by her Disruption.
- EMP Overdrive hits a back-row enemy just before the first Tactics of the battle, so that hero usually **wastes its opening Tactics**.
- Disruption lasts about as long as her cooldown: back-row heroes regularly lose the first buff they receive.
- The game says 20% for the stun, but it is about 15%. Her basic Tactics, before the exclusive weapon, stuns just as often. It never stunned the Overlord.

### Morrison
*Physical damage. Auto attack every 1 s.*

| Skill | Effect |
|---|---|
| **Annihilation Shots** | 361.1%. Every 5 auto attacks, a Devastation Shell worth 3% of the target's current HP |
| **Devastation Barrage** (Tactics) | 20 shots of 230.8%, each lowering Defense by 5%. Then a Devastation Shell worth 10% of current HP [⚠](Game-Text-Errors.md) |
| **Full Firepower** | +32% physical damage |
| **Explosive AP Rounds** (weapon 30) | A Devastation Shell also lowers Defense by 10% for 5 s |

- The Defense reduction stacks up to 5 times (−25%), and each stack lasts 9 s. It helps the whole squad.
- The text says "random enemy", but the barrage **favours the front row**: with everyone alive, about one shot in three goes to the back row.
- Each shot picks its target when it leaves.
- Devastation Shells aim at the enemy with the **highest current HP**. They use *current* HP, so they are strongest early and never finish a target.
- **Devastation Shells have a ceiling**: 150% of his current Attack for the 3% shell, 450% for the 10% shell. Against very large HP pools, only his Attack matters.
- Devastation Shells ignore Defense, damage reductions, morale and criticals.

### Sarah
*Physical damage. Auto attack every 1 s. Values for her UR version, at 5 stars and level 30.*

| Skill | Effect |
|---|---|
| **Phantom Shot** | 283.1% |
| **Airspace Supremacy** (Tactics) | 303.2% on all enemies, and +15% Attack for all your Aircraft heroes for 10 s [⚠](Game-Text-Errors.md) |
| **Falcon Strike** | +25.5% damage against monsters for your back-row Aircraft heroes |

- Her Attack buff lasts longer than her cooldown (9.09 s), so after her first Tactics it **never drops**. She gets it too.
- The buff only counts Aircraft heroes: a mixed squad wastes part of it.
- To get Falcon Strike herself, she must stand in the back row. It does nothing [in PvP](PvP.md#what-changes-in-pvp) or against the [Crystal Boss](Crystal-Boss.md).

---

## Missile

### Tesla
*Energy damage. Auto attack every 1.35 s, almost instant (0.2 s).*

| Skill | Effect |
|---|---|
| **Lightning Chain II** | 474.7% and 1 Inductive Current stack |
| **Electric Grid Lockdown II** (Tactics) | 1312% on 3 enemies, back row first, and 2 stacks each |
| **Electric Power Boost** | +32% energy damage |
| **EM Induction** (weapon 30) | See below |

- Each critical of Lightning Chain II counts **twice** for the Overlord's [Furious Hunt](Overlord.md#what-each-skill-does).
- **Inductive Current**: 3% of his Attack every second for 30 s. 3 stacks per Missile hero, 15 max.
- At the maximum, new stacks are **refused**. The old ones keep running with the value they had when applied.
- **EM Induction** has two effects:
  - Each auto attack, counterattacks included, adds 1 stack to a random **back-row** enemy, never the one he just hit.
  - His Tactics deals +1% damage per stack already on the target, up to 15%.

### Swift
*Physical damage. Auto attack every 1.35 s.*

| Skill | Effect |
|---|---|
| **Targeted Strike II** | 475.1% on the enemy with the lowest HP percentage, and 1 Burn stack [⚠](Game-Text-Errors.md) |
| **Weakness Targeting II** (Tactics) | 903.5% on 3 random enemies, and 1 Burn stack each. He gains +10% Attack [⚠](Game-Text-Errors.md) |
| **Precise Guidance** | +32% critical rate |
| **Winning Pursuit** (weapon 30) | With each Tactics, one more shot of 800% on the enemy with the most Burn stacks, and 1 Burn stack |

- **Burn**: 10% of his Attack every second for 10 s (8% before 16 December 2026). 1 stack per Missile hero, 5 max. At the maximum, new stacks are refused.
- The "small radius" of his auto attack hits a single enemy, never its neighbours.
- At the start, everyone is at 100% HP, so his first target is **random**. That first choice often decides who he keeps shooting.
- Each Tactics gives him **+10% Attack until the end of battle**, up to 4 times (5% at 2 and 3 stars). The game says it stacks infinitely, but it stops at 4.
- His first Tactics also makes him take 5% less damage until the end of battle. This doesn't stack.
- His Tactics always fires its 3 shots, even at a single enemy.

### McGregor
*Physical damage. Auto attack every 1.35 s.*

| Skill | Effect |
|---|---|
| **Relentless Assault** | Hits a random front-row enemy and adds 1 Fury stack |
| **Indomitable Force** (Tactics) | Taunts 4 enemies for 8 s, back row first. −18% Attack for 6 s and 1 Fury stack each [⚠](Game-Text-Errors.md) |
| **HP Boost** | Despite its name: he takes 33% less damage |
| **Winning Pursuit** (weapon 30) | After his Tactics, Ironclad mode for 8 s |

- Before the level 10 weapon, his taunt picks the **front row** first and gives no Fury. The number of enemies depends on his stars, not on the weapon.
- The Attack reduction ends 2 s before the taunt.
- Taunted enemies aim only their auto attacks at him.
- **Fury** doesn't increase direct hits. It multiplies the damage over time of Tesla, Swift and Fiona, up to ×2 with 5 stacks. It counts when the damage over time is applied, so stack Fury first.
- **Ironclad**: he takes 5% less damage and fires 2 shells per shot, but his attack speed drops by 25% and each shell deals 25% less. In total, about **+12% auto-attack damage**.

### Adam
*Physical damage. Auto attack every 1 s.*

| Skill | Effect |
|---|---|
| **MK43 Machine Gun** | Hits a random enemy |
| **Counter Defense II** (Tactics) | The whole squad counterattacks for 9.4 s and gains +10% Defense [⚠](Game-Text-Errors.md) |
| **Spike Armor II** | Front row takes 14% less damage. Squad counterattacks deal 6% more damage |
| **Armor Break Counter** (weapon 30) | Every 6 squad counterattacks, a 170% shot on the closest enemy, who takes 6% more damage from auto attacks and counterattacks for 4 s |

- Counter Defense lasts 7 s + 0.06 s per skill level. From level 35, it lasts longer than its cooldown and practically never stops.
- If Adam is stunned when Counter Defense is ready, the squad gets no counterattack window until his next cast, 9 s later. An enemy Schuyler can do it on the very first Tactics.
- Before the level 10 weapon, only Adam, the front row and the Overlord counterattack.
- Before the level 10 weapon, with Counter Defense at 4★ or 5★, Adam gets the state twice: once for himself and once with the front row. **In the front row he can answer the same hit twice**, and each state has its own 1 s wait. In the back row he only has one.
- A counterattack deals 70% of an auto attack, 85% from 2★ on Counter Defense and 100% at 5★.
- Armor Break Counter fires the moment the sixth counterattack is **launched**; the Overlord's counterattacks count too. It flies at half the usual speed, about 2.3 s to the front row, and its 6% starts on impact. The 6% never applies to Tactics.
- Front-row **Missile** heroes take another 14% less damage during Counter Defense.

**How counterattacks work**
- A unit that is hit answers with its own auto attack, **at its attacker**, at most once per second.
- A counterattack applies everything an auto attack does: Burn, Inductive Current, Fury, Weakness Detection...
- Both auto attacks and Tactics can trigger one.
- Nothing answers damage over time, a hit that stuns, or a hit that kills. A stunned unit doesn't answer.
- He is therefore strongest against enemies that hit often, with heroes whose auto attacks apply stacks.

### Fiona
*Physical damage. Auto attack every 1.35 s.*

| Skill | Effect |
|---|---|
| **Double Trajectory II** | 474.7% and 1 Radiation stack |
| **Atomic Blast II** (Tactics) | 836.6% on all enemies. Removes 2 hero buffs in total |
| **Ballistic Boost** | +32% physical damage |
| **DoT Exploitation** (weapon 30) | Atomic Blast II removes 1 more buff per 20 stacks of damage over time on the enemies, up to 5 more |

- **Radiation**: damage every second for 20 s, 10 stacks max. Unlike Tesla's and Swift's effects, the limit doesn't depend on the number of Missile heroes.
- Removing 2 buffs is a total for all enemies, not 2 each. Only buffs applied **by heroes** count.
- The removal comes 0.7 s after the cast, one stack at a time.
- She first removes what protects **against physical damage**: Murphy's Ironclad Barrier, Williams' Iron Will, Defense bonuses. Attack, speed and critical buffs come next. Protection against energy damage goes last, if at all (**expected**).
- **DoT Exploitation** counts the stacks of all standing enemies together, whoever applied them: Inductive Current, Burn and Radiation.
- Her Tactics hits everyone, so it loses value as enemies fall.

---

## Awakened heroes

Awakening adds one skill to a hero. The values below are for the highest awakening level.

### Tesla: Vortex Resonance

- One lightning bolt per battle, 15 s after the start (13.6 s with Super Sensing).
- It hits the closest enemy, then bounces to another random enemy, **7 hits** in total. It never hits the same enemy twice in a row, but it can come back later.
- Each hit deals 855.5% of Attack, +5.32% per skill level [⚠](Game-Text-Errors.md), can be critical on its own, and adds 2 stacks of Inductive Current.
- The bolt keeps bouncing even if its target falls before it lands. With **a single enemy left it stops**: that enemy takes one hit, with no bounce.

### DVA: Starred Ace

- Once per battle, 13 s after the start (11.8 s with Super Sensing), DVA takes off for **5 s**.
- **Ace Boost**: +30% attack speed and +5% Attack **per Aircraft hero** in the squad, herself included, 5 at most.
- During the flight, each auto attack also fires a missile: 368.9% of Attack, +2.36% per skill level, on a random back-row enemy, or front row once the back row is empty.
- With 5 Aircraft heroes she fires 2.5 times faster. The boost is worth far less in a mixed squad.

### Kimberly: Priceless Resolve

- Once per battle, 15 s after the start.
- She fires **10 rockets, plus 4 per Energy Amplification stack** (3 per stack below the highest awakening level), each on a random enemy. The first one leaves at once, the others follow 0.47 s later, 20 ms apart.
- Each rocket deals 194.8% of Attack, +1.25% per skill level, and can be critical on its own.
- For the first 20 s, she also gets +10% critical rate, −10% Defense, and **2 more Energy Amplification stacks** than her usual limit. This breaks the maximum number of rockets written in the text [⚠](Game-Text-Errors.md).
- Stacks come from critical auto attacks, so critical rate decides how strong the barrage is.

---

## Exclusive weapon milestones

| Weapon level | Effect |
|---|---|
| 1 | Improves one of the hero's base skills, usually the auto attack |
| 10 | Improves another skill, usually the Tactics |
| 20 | Type Specialist: +7.5% HP, Attack and Defense for all your heroes of that type |
| 30 | A new effect or a major upgrade |

What the first two milestones add:

| Hero | Level 1 | Level 10 |
|---|---|---|
| Murphy | Mitigation every 2 auto attacks | Mitigation on 3 allies |
| Williams | Overwhelm every 2 auto attacks | Fire Lockdown |
| Marshall | Attacks the opposite enemy, Weakness Detection | Critical rate bonus, focus order |
| Kimberly | Energy Amplification | 1 more rocket per stack |
| Stetmann | Damage against shields | EM Charge |
| DVA | Vortex Overload | Storm Surge |
| Carlie | −12% enemy auto-attack damage | Second strike |
| Lucius | Small shields, Shield Breaker | Shield on the whole squad |
| Schuyler | Disruption on auto attacks | Disruption when the stun fails |
| Morrison | Devastation Shell every 5 auto attacks | Devastation Shell after the barrage |
| Tesla | Inductive Current on auto attacks | Inductive Current on the Tactics |
| Swift | Burn on auto attacks | Burn on the Tactics, −5% damage taken |
| McGregor | Fury on auto attacks | Taunts the back row first, Fury |
| Adam | +6% counterattack damage | Whole squad counterattacks, Defense bonus |
| Fiona | Radiation | Removes enemy buffs |
