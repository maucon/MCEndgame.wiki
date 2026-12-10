MCEndgame collects anonymous gameplay events to help us understand how the mod is being played and improve the experience.

## How to disable

Open `config/mcendgame.json` and set `sendAnalytics` to `false`:

```json
{
  "sendAnalytics": false
}
```

The file is created automatically on first launch. Changes take effect on the next game start.

## What is collected

Analytics are sent by the server only; clients do not transmit any data.
No personal data is collected. All data is tied to a randomly generated session ID that is discarded when the server/world closes.

| Event | Data |
|---|---|
| **Dungeon Join** | Dungeon data, gamemode, armor, hotbar, offhand, totems |
| **Player Death** | Dungeon data, armor, hotbar, offhand, totems, active effects, killer entity and equipment |
| **Dungeon Boss Killed** | Dungeon data, boss type, loadouts of all players present |
| **Loot Goblin Killed** | Dungeon data, enemy loadout |
| **Elite Killed** | Dungeon data, enemy loadout |
| **Totem Encounter Started** | Dungeon data |
| **Scarred One Selected** | Dungeon data, whether accepted, positive effects, negative effects |
| **Bandit Killed** | Dungeon data, bandit type |

**Dungeon data** includes the dungeon seed, dungeon level, dungeon aspects, dungeon tree and time since creation.

**Item data** (armor, hotbar, mainhand, offhand) includes the item ID, enchantments, and custom item attributes.

Every event also includes your mod version and a timestamp.

## Why

We use this data to:
- Balance dungeon difficulty based on real player loadouts
- Identify which mod versions are in use
- Understand common causes of deaths in dungeons
- Tune boss, elite, and loot goblin encounters
- Evaluate the Scarred One and totem encounter mechanics
- Understand how dungeon seeds and aspects affect gameplay

## Changelog

| Version | Change |
|---|---|
| < 1.4.0 | No analytics |
| 1.4.0 | Added Dungeon Join, Player Death |
| 1.6.1 | Added Dungeon Boss Killed, Loot Goblin Killed, Elite Killed, Totem Encounter Started, Scarred One Selected |
| 1.7.0 | Added Bandit Killed |

## Open Source

MCEndgame is open source. The full analytics implementation including the exact data being sent can be reviewed at [`src/main/kotlin/de/fuballer/mcendgame/main/component/analytics/AnalyticsService.kt`](https://github.com/maucon/MCEndgame/blob/master/src/main/kotlin/de/fuballer/mcendgame/main/component/analytics/AnalyticsService.kt).