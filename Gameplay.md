# Gameplay
 
MCEndgame extends Minecraft's endgame with repeatable dungeon content, gear progression, and ARPG-style itemization. This page covers the core gameplay loop.
 
## Dungeon Device
 
The **Dungeon Device** is the entry point into dungeon content. Interacting with it opens a menu where players configure and launch a run.
 
From this menu, players can:
- Set their **dungeon level**, which controls difficulty and enemy scaling
- **Lock** their level to prevent it from resetting after a run
- Socket **Aspects** to modify the dungeon (extra bosses, increased enemy strength, higher loot/spawn rates)
- Launch a **training dungeon** for practice
- Access **Totems**, **Item Filter**, and **Killer** settings
Breaking the device drops its contents.
 
## Dungeons
 
Dungeons are procedurally generated using a room-based system, producing a different layout each run. They contain custom enemies, including special variants with unique mechanics and loot, and end in a boss fight.
 
**Bosses** use custom AI with distinct attack patterns and animations, requiring players to learn and adapt rather than relying on gear alone.
 
## Level Progression
 
Each player has a **dungeon level** that scales enemy difficulty and rewards. Level increases with **level progress**, gained by clearing dungeons.
 
- Raising the level increases difficulty and reward potential
- A **client-set level limit**, based on the player's highest level reached, caps how high the level can be set manually
- The level can be **locked** to prevent it from dropping after a run
- Progress and level can also be adjusted by moderators via `/dungeonlevel`
## Itemization
 
Gear is built around a custom **attribute system**, giving items unique stats and effects beyond vanilla equipment. This supports build variety across different playstyles.
 
- **Crystals**, used at the **Crystal Forge**, modify equipment: rerolling attributes, upgrading them, or corrupting items for higher-risk/higher-reward outcomes
- **Totems** provide bonuses while inside dungeons only, adding a separate power layer for endgame content without affecting vanilla balance
- **Aspects** are socketed into the Dungeon Device before entry to customize a run's risk and reward
## Core Loop
 
1. Configure level and Aspects at the Dungeon Device
2. Clear a procedurally generated dungeon and defeat the boss
3. Gain level progress and collect loot (gear, crystals, totems)
4. Improve gear via the Crystal Forge and equip totems
5. Increase dungeon level and repeat with higher difficulty and rewards
