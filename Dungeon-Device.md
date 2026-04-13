The **Dungeon Device** is the main entry point for interacting with the mod.

Using this block the player can open portals to increasingly difficult [dungeons](https://github.com/maucon/MCEndgame-fabric/wiki/Dungeons) filled with [enemies](https://github.com/maucon/MCEndgame-fabric/wiki/Enemies), [bosses](https://github.com/maucon/MCEndgame-fabric/wiki/Bosses) and special encounters.

---
## Obtaining the Dungeon Device

The crafting recipe requires 1x Nether Star, 4x Netherite Ingot and 4x Obsidian.<br>
The recipe unlocks once the player acquires a nether star.

![alt](https://cdn.discordapp.com/attachments/1493256318449090734/1493256436434604092/dungeon_device_recipe.png?ex=69de4eed&is=69dcfd6d&hm=66ab15ab6a8a60d22aeb7a16b2f0ddfd12f99de6e1cd2a79b6321fe9a3a51acb&)

The mod focuses on late-game gear progression, which is why the dungeon device is gated behind defeating the wither and obtaining netherite.

---

## Using the Dungeon Device

Interacting with the block opens the dungeon device screen, where the player can access its features and useful information.

<img src="https://cdn.discordapp.com/attachments/1493256318449090734/1493259483965554708/dungeon_device_screen.png?ex=69de51c4&is=69dd0044&hm=8db8f3477df72cbec9333b997a59eb2d10449971a14fcd38f94459d4f5d62d06&" alt="Dungeon Device Screen" width="600">  

### "Open" Button

Pressing this button generates a new dungeon and opens six portals leading to it. Interact with a portal to enter.<br>
Any remaining portals to previous dungeons will close when a new one is created.

---

### Aspect Slots

The 2x2 slot grid allows players to place aspects that modify dungeons.<br>
Up to four aspects can be placed inside to apply their effects.<br>
For example, aspects can increase the number of enemies, improve loot or force special encounters.

![alt](https://cdn.discordapp.com/attachments/1493256318449090734/1493262673926946947/dungeon_device_aspects.png?ex=69de54bc&is=69dd033c&hm=9a6415855d052ccd08e0ef1baaff721856a84505c16b8e7cc3237f88a13fe419&)

When creating a dungeon, up to one item from each stack is consumed.<br>
Aspects are not removed if they are blocked by another aspect or exceed their types allowed limit.

---

### Command Shortcuts

The three icons on the left open useful screens, which can also be accessed via chat [commands](https://github.com/maucon/MCEndgame-fabric/wiki/Commands):

| Button | Command | Functionality |
|--------|---------|----------------|
| **Dungeon Totems** | /totems | Place collected totems inside to gain their effects in dungeons. |
| **Dungeon Filter** | /dungeonfilter | Configure a blacklist of items you don't want to pick up in dungeons. |
| **Latest Killer** | /killer | Inspect the gear and status effects of your last killer. |

---

### Dungeon Modifiers

On the right side is a tabbed panel that displays modifiers affecting the dungeon.<br>
These scale with the player's dungeon level.

Enemy [attributes](https://github.com/maucon/MCEndgame-fabric/wiki/Custom-Attributes) apply to all enemies in dungeons, including bosses.<br>
Boss attributes apply only to minibosses in the dead-end boss arenas.

