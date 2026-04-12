**Elites** are dungeon enemies with a **stronger stat package**, a **fixed size boost**, a **permanent Raid Omen** effect, and a guaranteed **bonus aspect item** on death. Like [Loot Goblins](Loot-Goblins.md), elite is a **flag** on a normal dungeon mob, not a separate mob type.

---

## How they spawn

### Random chance

Each generated dungeon enemy has a **0.75%** chance (`0.0075`, `EnemyGenerationSettings.ELITE_PROBABILITY`) to spawn as an elite, unless a spawn is **forced** (below).

### Aspect of Tyranny

If the run includes **Aspect of Tyranny**, each stack of that aspect adds **2 extra** elite spawns. Positions are taken from the dungeon spawn list (shuffled), same pattern as extra Loot Goblins—**extra elites can overlap** a spawn used by a normal enemy. This does **not** apply to **encounter** waves (`isEncounter`).

### Interaction with Loot Goblins

Loot Goblin and elite are decided **independently** in `spawnEnemy`: first the Loot Goblin roll (or forced goblin), then the elite roll (or forced elite). A mob can be **both** elite and a Loot Goblin when both apply.

---

## Combat modifiers

When an enemy becomes elite, the mod:

| Effect | Value / behaviour |
|--------|-------------------|
| **Max health** | Multiplied by **2.5×** (`ELITE_HEALTH_FACTOR`) on the entity’s max-health attribute |
| **Scale** | Set to **1.35** (`ELITE_SCALE`) instead of the usual small random variance (`getRandomScale`) |
| **Status** | **Raid Omen** with infinite duration (`getEliteStatusEffect`) — used as the elite marker in-game |

After that, the enemy is fully healed (`heal(1000F)`) like other dungeon spawns.

---

## Death loot

When a **non-boss** dungeon enemy dies:

1. If it was **elite**, it drops **one** extra item: an **aspect** chosen from a **weighted list** (`LootSettings.ASPECTS`).
2. Then normal dungeon equipment drops run (including Loot Goblin rules if applicable).

**Aspect of Ghosts** is intentionally **not** in that weighted drop table (see comment in `LootSettings`).

Weights are not equal—for example **Aspect of Hordes** and **Aspect of Impatience** have higher weights than **Aspect of Eminence**. For the exact table and items, see `LootSettings.ASPECTS` in the mod sources.

---

## Persistence

The elite flag is saved on the entity as **`isElite`** in NBT (`LivingEntityEliteMixin`).

---

## Summary

| Topic | Behaviour |
|--------|-----------|
| Identity | Flag on a dungeon enemy (`isElite` NBT) |
| Natural rate | **~0.75%** per spawn (`ELITE_PROBABILITY`) |
| **Aspect of Tyranny** | **+2** extra elites per stack (not in encounters) |
| Stats | **2.5×** max health, **1.35×** scale |
| Effect | **Raid Omen** (infinite) |
| Extra drop | **One random aspect** (weighted; bosses excluded from this enemy path) |
| Stacking | Can combine with **Loot Goblin** and other dungeon modifiers |

For the in-game description of Tyranny, see **Aspect of Tyranny** in `en_us.json` (“Dungeon contains %s additional Elites”).
