**Loot Goblins** are not a separate creature type. The game marks certain **dungeon enemies** as Loot Goblins: they roll **special gear**, and their **drops** follow different rules. Any dungeon mob that supports the flag can become one (see [which enemies](#which-enemies-can-be-loot-goblins)).

---

## How they appear

### Random chance

Whenever a normal dungeon enemy is generated, it has a **0.3%** chance (`0.003`) to spawn as a Loot Goblin (`EnemyGenerationSettings.LOOT_GOBLIN_CHANCE`). That roll is independent of other modifiers unless an aspect forces extra goblins (below).

### Aspect of Greed

If the dungeon run includes **Aspect of Greed**, each stack of that aspect adds **2 extra** Loot Goblin spawns. Those use positions taken from the dungeon’s spawn list (shuffled), so **extra goblins can share a spawn point with a regular enemy**. This logic does **not** apply to **encounter** waves (`isEncounter`).

### Forced vs random

- **Forced** Loot Goblins come from Greed’s extra spawn list or similar pipeline (`isForcedLootGoblin`).
- Otherwise the **random** roll above applies.

---

## Which enemies can be Loot Goblins?

Only enemy types that **can wear armor** (`canHaveArmor`) are eligible when the Loot Goblin roll succeeds. That avoids rolling a “Loot Goblin” on mobs that cannot display the full equipment rules.

---

## Equipment: trims and “lucky” rolls

### Armor trims

Loot Goblins always get a random **armor trim** (material + pattern) applied to their armor. Trims are chosen from weighted pools (`LOOT_GOBLIN_ARMOR_TRIM_MATERIALS` / `LOOT_GOBLIN_ARMOR_TRIM_PATTERNS`), favouring rarer materials and patterns at lower weights (for example **Netherite** material and **Silence** pattern are the rarest entries in those lists).

### Aspect of Fortune — lucky attributes

If the run has **Aspect of Fortune**, Loot Goblin gear uses **lucky attribute** generation: for each piece, the mod **rolls attributes twice** and keeps the **better** result. “Better” prefers **higher attribute tiers** (sum of `5 - tier`), and if those match, **higher average roll quality** within the tier.

Without Fortune, Loot Goblins still get trims and normal rolling; they do **not** get this double-roll comparison unless Fortune is active.

---

## Drops

Dungeon enemies normally use **per-slot drop chances** (and tags like diamond/netherite gear). For Loot Goblins, **each equipped piece** uses a **100% base drop chance** (`LootService`: “loot goblins should always drop all equipment”), except items tagged to **never** drop in dungeons (`CustomTags.DUNGEON_DROP_DISABLED`), which stay at **0%**.

The final chance is still multiplied by the killer’s **magic find** and the victim’s **custom attribute loot multipliers**, so bonuses can push effective chance above the base curve.

**Uniques** already always drop for non–Loot-Goblin rules; Loot Goblins extend that “always drop” behaviour to **all** eligible equipped gear.

---

## Elites and other flags

Loot Goblins are rolled **before** the **elite** roll. A mob can be **both** a Loot Goblin and an **elite** (extra health, scale, status effect, and elite death loot such as a bonus aspect drop) when those rolls succeed independently.

---

## Persistence

The Loot Goblin flag is stored on the entity (`isLootGoblin` NBT). It is not a client-only label; it affects generation and loot as described above.

---

## Summary

| Topic | Behaviour |
|--------|-----------|
| Identity | Flag on a dungeon enemy, not a new mob ID |
| Natural rate | **~0.3%** per normal spawn |
| **Aspect of Greed** | **+2** extra Loot Goblins per stack (not in encounters) |
| **Aspect of Fortune** | Loot Goblins’ gear uses **lucky** (double pick best) custom attributes |
| Equipment | **Armor trims**; full rules in `EquipmentGenerationService` + settings |
| Drops | **Guaranteed** roll for each equipped slot (subject to dungeon drop tags and multipliers) |

For aspect item wording in-game, see the **Aspect of Greed** and **Aspect of Fortune** descriptions in `en_us.json`.
