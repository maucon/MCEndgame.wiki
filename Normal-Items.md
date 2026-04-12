Most dungeon loot is **ordinary Minecraft gear**—iron swords, diamond chestplates, bows, shields, and so on—with **extra stat lines** added on top. Those lines are **custom attributes**: the mod’s “magic” system. This page is about that **non-unique** gear. For **orange-named chase items**, see [Unique equipment](Unique-Equipment.md).

---

## What you see on an item

When a piece has custom attributes, the tooltip lists them in **blue** above the usual vanilla text.

- **Quick view** — Default tooltip shows the **final values** that matter in combat (damage, armor, dodge, weird rules, etc.).
- **Details** — Hold **Shift** to expand: you can read **roll ranges**, **tier** (shown as a small Roman-style marker on each line), and extra nuance when the stat has **enhancements**.

Attributes can be **good or bad** depending on your build—read the wording carefully (some lines use “more”, “increased”, “less”, and similar keywords on purpose).

---

## How gear gets those stats

Dungeon enemies are **outfitted randomly** when the map is built:

- **Base item** — Material tier matters: leather versus iron versus diamond versus netherite changes the **baseline** before affixes.
- **Enchantments** — Vanilla-style enchantments can roll on top.
- **Custom attributes** — Several affix lines can appear. **Higher dungeon levels** tend to roll **more lines** and **higher tiers** of stats.
- **Uniques** — Sometimes the roll is replaced entirely by a **unique** item instead; that is a different pipeline ([Unique equipment](Unique-Equipment.md)).

So “magic gear” is normal gear that happened to roll a good combination—not a separate item ID for every sword.

---

## Getting it from fights

When you kill a dungeon enemy:

- **Chance to drop** — Regular equipment uses **normal drop rules** (rarer than guaranteed unique drops). **Better base materials** (for example diamond or netherite) are **harder** to see on the ground than iron or leather.
- **Magic find** — Stats with **magic find** on *your* gear make **more** of that equipment actually appear when something would drop (and similar bonuses exist with conditions—check your tooltips).
- **Condition** — Dropped pieces usually have **random durability wear**—they are not always fresh from a crafting table.
- **Filter** — Your [dungeon filter](Dungeon-Device.md) can block specific **items** you list; be careful not to blacklist a base item you still want.

---

## Building your character

- **Stack synergies** — Many attributes care about your **health**, **status effects**, **positioning**, or **weapon type**. A line that looks weak alone can be strong in a full set.
- **Magic find** — If you want more loot on the ground, dedicate some slots to magic find—then swap back to damage or defense for hard bosses.
- **Defense layers** — Armor, **ward**, **dodge**, and “take less damage” style lines combine; you rarely solve everything with one stat.

---

## Improving items (Crystal Forge)

At home, use the **Crystal Forge** with **crystals** from boss kills and progression. Different crystals do different jobs—roughly:

- **Tune rolls** — Adjust numbers on existing affixes (when the crystal allows it).
- **Shuffle or swap pieces** of an item’s rolls (when requirements are met).
- **Risk/reward** — Some effects add **corruption** or unpredictable changes; **corrupted** gear is **locked out** of most forge actions until you deal with that state (the UI tells you).

**Reforge crystals** that target **uniques** will **not** work on normal magic gear. Conversely, some effects that need **several affixes** or **non-unique** rules will **not** work on uniques. Match the crystal to the item class.

Read each **crystal tooltip** and any **error message** if a forge fails.

---

## Compared to uniques

| | **Magic (normal) gear** | **Uniques** |
|--|-------------------------|-------------|
| **Base item** | Random vanilla tiers | Fixed named items |
| **Name color** | Vanilla (unless enchanted glow, etc.) | **Orange** chase names |
| **Affixes** | Rolled from large pools | Designed around the item’s theme |
| **Chase feeling** | Great combos, perfect tiers | Specific build-defining effects |

You will often wear a **mix**: a unique weapon with **magic** armor, or the reverse.

---

## Summary

| Topic | Takeaway |
|--------|-----------|
| **Identity** | Vanilla items + **custom attribute** lines |
| **Tooltip** | Blue text; **Shift** for tiers and roll detail |
| **Source** | Mostly **enemy drops**; odds shaped by **material tier** and **magic find** |
| **Power** | More and better affixes as **dungeon level** rises |
| **Crafting** | **Crystals** at the forge—pick the right crystal for **magic vs unique** items |

For the overall loot loop, see [Gameplay](Gameplay.md). For enemies that wear this gear, see [Dungeon Enemies](Dungeon-Enemies.md).
