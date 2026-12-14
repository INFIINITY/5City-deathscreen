# 💀 5City Death Screen

![Lua](https://img.shields.io/badge/Lua-2C2D72?style=flat-square&logo=lua&logoColor=white)
![FiveM](https://img.shields.io/badge/FiveM-F40552?style=flat-square&logo=fivem&logoColor=white)
![ESX](https://img.shields.io/badge/framework-ESX-1a1b27?style=flat-square)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

Custom death screen and respawn flow for **FiveM** roleplay servers running **ESX** — my original script made for the 5City server.
It replaces the default GTA V death with a roleplay-friendly "downed" state that survives reconnects, and comes with a matching `esx_ambulancejob`.

## ✨ Features

- **Reload_Death** — custom death handling:
  - player goes into a downed state with an animation instead of the default death
  - death state saved in the database (`users.is_dead`) — leaving the server does not skip death
  - controls locked while dead, except a few keys kept for roleplay (e.g. chat)
  - revive events for medics and admins, plus an RP revive variant
- **esx_ambulancejob** — the ambulance job adapted to work with Reload_Death (8 locales, including Polish)

## 📁 Structure

```
5City-deathscreen/
├── Reload_Death/
│   ├── fxmanifest.lua
│   ├── reload_death.sql      # adds users.is_dead
│   ├── client/               # death state, animations, revive
│   └── server/               # saving and loading the death state
└── esx_ambulancejob/         # ambulance job working with Reload_Death
```

## 📦 Installation

1. Import the SQL file:
   ```sql
   ALTER TABLE users ADD COLUMN is_dead bool DEFAULT 0;
   ```
2. Copy `Reload_Death` and `esx_ambulancejob` to your `resources` directory.
3. Add to `server.cfg` (after `es_extended` and `mysql-async`):
   ```cfg
   ensure Reload_Death
   ensure esx_ambulancejob
   ```

## 🔌 Events

| Event | Side | Description |
|---|---|---|
| `reload_death:revive` | client | Revives the player |
| `reload_death:reviveRPDeath` | client | Revive used in roleplay scenarios |
| `reload_death:onPlayerDeath` | client | Fired when the player goes down |
| `reload_death:onPlayerRevive` | client | Fired after a revive |
| `reload_death:setDead` | server | Saves the death state in the database |

## 🧩 Requirements

- [FiveM](https://fivem.net/) server
- [ESX](https://github.com/esx-framework/esx_core) (`es_extended`)
- [mysql-async](https://github.com/brouznouf/fivem-mysql-async)

---

<sub>Part of the 5City script collection by [Patrixon](https://github.com/INFIINITY).</sub>
