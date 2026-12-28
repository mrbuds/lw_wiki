# PvP and multi-squad battles

The [damage formula](Damage-Formula.md) is the same as against monsters, with a few differences.

## What changes in PvP

- **Doesn't count:** every bonus "against monsters", including damage reduction from monsters.
- **Exception, hero trials** (preset squads of lent heroes): there, your heroes' bonuses **against monsters do count** (damage reduction from monsters and damage to monsters), as if the enemy heroes were monsters. This includes those given during the battle, such as Elsa's Armor Boost.
- Computer-controlled bases that look like a player's base follow this rule too: "against monsters" bonuses do nothing there.
- **Attacking and defending use different bonuses.** Some Attack and Defense bonuses only work when you attack, others only when you defend. The same squad is not equally strong in both roles.
- Rally bonuses only work in rallies.
- [Morale](Morale-and-Troops.md) compares both sides, Overlord troops included.
- The Overlord loses its ×1.75 bonus.

## Rallies and chained battles

- The winning squad **stays** and faces the next one with its surviving troops only.
- Its HP, Attack and Defense from troops drop accordingly, and so does its morale.
- Buffs, shields and cooldowns restart from zero each round.
- If time runs out with both sides standing, the attacker leaves and the defender stays damaged. This was always the case against monsters, and is **expected** in PvP.

A squad that loses can still be useful: every troop it kills weakens the winner for the next round.

## Arena

**Best of three (3v3)**
- Your opponent can put their weakest squad against your strongest and win the other two duels.
- Three balanced squads are often safer than one very strong squad and two weak ones.
- Your defense should hold against any order of the opponent's squads.

**Storm Arena**
- Squads are chained, so the winner continues with its survivors.
- Surviving troops matter as much as the win itself.

The morale bonus from tactics cards doesn't count in the Arena, for either side.

In both formats, the game saves your formation but **not your gear**. Moving gear to another hero also changes your arena defense.

## Desert Storm and Winter Storm

- One Desert Storm building gives your heroes **+15%** base Attack and Defense. Another gives enemy heroes **-15%**. These percentages add up with your other base Attack and Defense bonuses, so each one changes damage by only about 3%.
- If the same side holds both buildings, its squads hit harder and take less. If each side holds one, your heroes can get both effects, and they cancel out.
- A squad defending a building can get **+1% to +5% damage**, in Desert Storm and in Winter Storm. It adds up with the other damage bonuses. It doesn't come from the building: it is **Team Strike**, the Warlord skill that raises the damage of a whole rally, and it also counts for a building's defenders. Attacking the building alone doesn't give it. **Expected:** as in a rally, one defender who has it is enough for every squad in the building, and it doesn't stack.

## Attacking or reinforcing a base

- The base owner's squads use the "hero Attack and Defense when defending the city" bonuses. An **ally reinforcing the base doesn't**: they use a separate garrison bonus, the same one as when defending a Desert Storm or Winter Storm building.
- **War Fever** counts for both sides in ordinary base attacks and in [fights on the map](#fighting-on-the-map-away-from-a-base): +5% base Attack, and +6% in the sum of damage bonuses.
- Each player also uses one of two Warlord Attack bonuses, depending on **where their own base stands**: the "inside your Warzone" bonus if it is in their home Warzone, the "outside your Warzone" bonus if it has moved to another one. They never add up. In a cross-server fight, the two sides can use different ones.
- **War Flags** count for both sides: each one adds +2% base Attack and +3% base Defense.
- The Warlord garrison bonus (up to **+5%** Attack, Defense and HP for the squads reinforcing an ally's base) isn't always active. **Unknown:** what turns it off. **Expected:** it needs more than one squad in the garrison.
- Rally members also get their rally Attack and Defense bonus. It does nothing in a solo attack.

## Fighting on the map, away from a base

- Same War Fever, War Flag and Warzone Attack bonuses as in a base attack.
- The "striking a base", "defending the city" and garrison bonuses **don't count**. Neither does the Arena bonus.
- Each side still uses its own "attacking" or "defending" hero Attack and Defense.

## Defending the throne

- The defender counts as a **garrison**: "attacking" bonuses for one side, "defending" and garrison bonuses for the other, as when reinforcing an ally's base.
- War Fever, War Flags and the inside / outside your Warzone bonus count, as in a base attack.
- The "striking a base" and "defending the city" bonuses don't.

## Trucks

- Attacking and defending a truck each have their own bonus. It adds to base Attack **and** base Defense.

## Alliance trains

- Neither side gets its arena bonus. The attacker uses the "attacking" bonuses, the defender the "defending" ones.
- **Expected:** the Warlord train protection bonus helps the defender only, once in base Attack and **twice** in base Defense. At rank 5, that is +5% Attack and +10% Defense.

## Which Warlord bonuses count where

Most of these skills have five ranks. Values are for rank 1 to rank 5.

| Bonus | Value | Where it counts |
|---|---|---|
| Tank, Missile or Aircraft coordination (I and II) | 2% to 10% each: Attack, Defense, HP | Everywhere |
| Morale | 2% to 10% | Everywhere |
| Damage reduction | 1% to 5% | Everywhere |
| Lower chance of taking a critical hit | 1% to 5% | Everywhere |
| Less critical damage taken | 2% to 10% | Everywhere |
| Holding the base | 1% to 5%: Attack, Defense, HP | Defending your own base |
| Striking a base (I and II) | 1% to 5% each: Attack, Defense, HP | Attacking a base |
| Garrison boost | 1% to 5%: Attack, Defense, HP | Reinforcing an ally's base, defending the throne |
| Team Strike (rally damage) | 1% to 5% damage | Rallies, defending a Desert Storm or Winter Storm building |
| Inside / outside your Warzone | 1% to 5% Attack | Base attacks, the throne and fights on the map, one or the other |
| Battlefield warrior (I and II) | 1% to 5% Attack, 1% to 5% damage | Desert Storm and Winter Storm |
| Arena expert | 1% to 5% Attack | Arena only |
| Train protection | 1% to 5% | Defending a truck or a train |

Several other Warlord skills only change **troop losses** after the battle, not damage: tactical garrison, rally guard, rally vanguard and mobile medical support.

## Common traps

- **Displayed power is not battle strength.** Counters, reduction caps and morale aren't visible in it.
- **Winning isn't the only measure.** Two winning teams can have very different [losses](Troop-Losses.md).
- **Reduction caps at 75%.** If your team is already there, invest in HP or Attack.

## Still unknown

- Whether the season 6 Warlord bonuses for fighting on your own or enemy faction territory work as described.
- How the tactics cards that raise damage or lower damage taken on counters add up in PvP.
