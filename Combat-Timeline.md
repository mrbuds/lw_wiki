# Combat timeline

## Cooldowns

- **Auto attacks** follow their own interval (1 s to 1.6 s for most heroes). Cooldown bonuses don't affect it. Only *attack speed* does.
- **Tactics** cooldown = base ÷ (1 + cooldown bonus). With Super Sensing (+10%), a 10 s skill fires every **9.09 s**.
- Most heroes fire their first auto attack after one full interval. Two exceptions: **DVA** starts at 1.65 s, then fires every 1.35 s; **Scarlett** starts at 1 s, then fires every 4 s.
- The first Tactics skill also waits for its cooldown: nobody opens with a Tactics at 0 s.
- **Attack speed buffs** speed up auto attacks only.

When several units act at the same instant, Schuyler goes first and Murphy last. Everyone else goes in slot order, attacker before defender.

## Positions

```
        front:   1     2
        back:  3    4    5
```

A normal auto attack hits the **closest living enemy**. When that enemy falls, the next closest is chosen. Slots 1 and 2 therefore take most of the damage, but many skills ignore this rule: see [Hero mechanics](Heroes.md).

Who shoots whom, when nothing diverts the shot (same slot numbers on both sides):

| Shooter's slot | Front row standing | Only the back row left |
|---|---|---|
| 1 | 1 | 3 |
| 2 | 2 | **5** |
| 3 | 1 | 3 |
| 4 | **1** | **3** |
| 5 | 2 | 5 |

- Slot 4 aims as if it stood behind slot 1: it picks slot 1, then slot 3, never the enemy facing it while slot 3 stands.
- Once the front row has fallen, slots 1 and 2 are at equal distance from two back slots. They pick the one on the **outside** (3 or 5). No auto attack goes to slot 4 as long as slots 3 and 5 are standing.

## Flight time

- Projectiles take about 0.9 s to 1.4 s to land, depending on distance and projectile speed.
- A few attacks, such as Tesla's Lightning Chain, are close to instant (0.2 s).
- Team buffs also travel before they land. The flight is measured to **one random ally** among those who receive the buff, the caster included, and everyone gets it at that moment: 0 to 0.4 s after launch between heroes.
- A hit already in the air is lost if its target dies first.
- Skills that fire one shot after another (Kimberly, Morrison) choose each target when that shot leaves.
- It is also lost if the **shooter** dies before impact. Damage over time already applied keeps ticking.

## Shields

- Shields absorb damage before HP.
- With several shields, the one closest to expiring is used first.
- Your drone's **shield chip** only protects the heroes of its own type (Tank, Missile or Aircraft) and your Overlord.
- Season 5 monsters have a drone with a **shield chip**. It shields the whole enemy squad, Overlord included, for 9 s at the start of the battle, then again every 90 s.

| Shield per enemy hero | Little zombie, from level | Doom Elite, from level |
|---|---|---|
| 280,000 | 1 | 1 |
| 480,000 | 14 | 12 |
| 680,000 | 18 | 16 |
| 880,000 | 38 | 26 |
| 1,080,000 | 105 | 46 |
| 1,280,000 | | 66 |
| 1,480,000 | | 106 |

- Shields above 680,000 (little zombies) and 880,000 (Doom Elites) are **expected** values.
- The Doom Walker at level 260 has the same chip: 880,000 per enemy.

## End of the battle

- The battle stops **the instant** the last unit of one side falls. Hits still in the air are lost.
- A double knockout therefore doesn't happen: one side always has a survivor.
- An Overlord left alone keeps fighting until it falls.

## Damage in the battle report

- Damage absorbed by a shield **counts** as damage dealt.
- The excess of the killing hit **doesn't count**: a 900k hit on an enemy with 200k HP left adds only 200k. On short fights, heroes with big hits therefore look weaker than they are.

## Control effects

| Effect | Auto attacks | Tactics | Counterattacks |
|---|---|---|---|
| **Stun** (Schuyler, season missile vehicles) | Blocked | **Fails and goes back on cooldown** | Blocked |
| **Auto-attack lock** (Williams) | Blocked | Works | Works |
| **Disruption** (Schuyler) | Works | Works | Works |

- A stun lasts 2 s. A support Tactics already launched still takes effect: only the moment of launch counts.
- Schuyler acts first, so when her Tactics and a support Tactics are ready at the same instant, her stun **cancels** that support: no buff, no shield, until the next cooldown.
- **The missile vehicle in season monster squads stuns almost every time** (over 90% of its Tactics hits). It aims at one unit of your front row, Overlord included, about every 8 to 9 s. The stun starts when the missile lands, a little over 1 s after launch.
- Disruption cancels the next stat buff the target would receive.
- Taunt (McGregor) redirects auto attacks, not Tactics. A hero following Marshall's target ignores it.

## Combat drone

- The drone fires every 9 s.
- It hits the front row first, then **random** enemies in the back row.
- It picks its targets **2 s before the shot lands** (at 7 s, 16 s, 25 s…). A target that dies in between is missed: the drone doesn't pick another one.
- Its shots land before any skill cast at the same moment. If the drone kills an enemy at 9 s, a Tactics skill fired at 9 s picks another target and isn't wasted.
- Its shot also makes the targets take **25% more damage for 4 s** (less for a drone below level 110, see [Drone](Formulas.md#12-drone)).
- Chips with no cooldown of their own trigger with each drone shot.
- The shield chip's second effect (the whole squad takes less damage) is cast at 9 s, but takes **0 to 0.47 s** to arrive, at random. The enemy drone's first shot usually lands before it, so it isn't reduced.
- The shield itself also arrives 0.19 to 0.47 s after the start of the battle.

## Battle duration

| Mode | Limit |
|---|---|
| Season monsters, rallies, Zombie Boss, Giant Sandworm | 180 s |
| Code Boss, Rampage Bosses | 90 s |
| Crystal Boss | 30 s |
| PvP | 180 s (**expected**). Longer than 90 s: some fights last over 150 s |
