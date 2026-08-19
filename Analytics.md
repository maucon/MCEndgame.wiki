
MCEndgame collects anonymous gameplay events to help us understand how the mod is being played and improve the experience.
 
## What is collected
 
Analytics are sent by the server only; clients do not transmit any data.
No personal data is collected. All data is tied to a randomly generated session ID that is discarded when the game closes.
 
| Event | Data |
|---|---|
| **Dungeon Join** | Dungeon level, gamemode, armor, hotbar, offhand |
| **Player Death** | Dungeon level, armor, hotbar, offhand, active effects, killer entity and equipment |
 
Every event also includes your mod version and a timestamp.
 
## Why
 
We use this data to:
- Balance dungeon difficulty based on real player loadouts
- Identify which mod versions are in use
- Understand common causes of deaths in dungeons

## How to disable
 
Open `config/mcendgame.json` and set `sendAnalytics` to `false`:
 
```json
{
  "sendAnalytics": false
}
```
 
The file is created automatically on first launch. Changes take effect on the next game start.
 
## Open Source
 
MCEndgame is open source. The full analytics implementation including the exact data being sent can be reviewed at [`src/main/kotlin/de/fuballer/mcendgame/main/component/analytics/AnalyticsService.kt`](https://github.com/maucon/MCEndgame/blob/master/src/main/kotlin/de/fuballer/mcendgame/main/component/analytics/AnalyticsService.kt).
