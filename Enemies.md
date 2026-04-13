**Dungeon enemies** are all monsters in [dungeons](https://github.com/maucon/MCEndgame-fabric/wiki/Dungeons). They are vanilla mobs (zombies, skeletons, strays, husks, and similar) that are equipped with strong equipment, buffed by status effects and affected by additional modifiers.

This page does not cover [bosses](https://github.com/maucon/MCEndgame-fabric/wiki/Bosses).

---

## Types and Weights

| Entity | Ranged | Nether | Stronghold |
|--------|-------|-------|-------|
| **Zombie** | X | 30 | 45 |
| **Husk** | X | 25 | 18 |
| **Skeleton** | ✓ | 15 | 15 |
| **Skeleton** | X | 20 | 18 |
| **Stray** | ✓ | - | 8 |
| **Bogged** | ✓ | 8 | 8 |
| **Parched** | ✓ | 15 | 8 |
| **Wither Skeleton** | X | 5 | 3 |

---

## Difficulty and Scaling

All Enemies are scaled by the dungeon level.

Enemies in higher levels have higher chances to wear better equipment.<br>
This means they are for example more likely to wear diamond and netherite armor.<br>
It also means that the random rolled [attributes](https://github.com/maucon/MCEndgame-fabric/wiki/Custom-Attributes) on the equipment are better on average.

Enemies are also scaled using status effects.<br>
Higher levels result in more effects and higher amplifiers.

The highest scaling impact lies in the generic attributes that enemies gain based on the dungeon level.<br>
These can be seen in the right panel of the [dungeon device](https://github.com/maucon/MCEndgame-fabric/wiki/Dungeon-Device) and add attributes like attack damage.

Some aspects can be used to further scale the difficulty in exchange for more rewards.

<img src="https://raw.githubusercontent.com/maucon/MCEndgame-fabric/refs/heads/master/assets/images/difficulty.png" alt="Difficulty Scaling" width="600"> 

---

## Special Enemies

Loot goblins and elites can both be randomly encountered in dungeons.<br>
They can also be guaranteed by aspects.

### Loot Goblins

Loot goblins are the same as normal enemies but are guaranteed to drop their equipment.<br>
They can be identified by their armor trims.

### Elites

Elites are stronger and larger enemies with red skull particles.<br>
They are guaranteed to drop an aspect item.

---

## Totem Encounter

Totem statues can sometimes be randomly encountered in dungeons.<br>
They can also be guaranteed by an aspect.

Activating a totem encounter spawns a group of monsters matching the dungeon level.<br>
Deafeating all spawned monsters completes the encounter and rewards a totem item.
