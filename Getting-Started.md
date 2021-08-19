This page is here to help you install and configure the plugin.

### Overview
---

- [Requirements](#requirements)
- [Installation](#installation)
- [Config](#config)

---

## Requirements
StatsSB and StatsSBPremium runs on the Java edition of Minecraft for servers.

**Tested Versions and Types**
- 1.8 -> 1.17.1
- Spigot, Paper

This plugin does not require any plugins to run, but can be expanded upon with some plugins.

Addon Plugins:
- PlaceholderAPI
- HolographicDisplays
- WorldGuard
- SuperVanish
- Vault

---

## Installation
Once you’ve set up your Bukkit-based server (instructions can be found on the respective Paper/Spigot sites), download StatsSB or StatsSBPremium.

In your server folder, create a “plugins” folder if one does not yet exist. (It should be created when you first run the server).
Copy the StatsSB.jar file into the plugins folder.
Start your server.
Check your server log for errors. If you encounter errors, see the [FAQ]() page.

---

## Config

```yaml
##################################################################
#                 Stats Scoreboard Config                        #
#                  Color Codes Supported                         #
##################################################################

MainOptions:
# Update Checker will check if there's an update and notify the console and players with the permission statssb.admin
  updateChecker: true
  ignoreSpawnerMobs: false



# Disable Certain World Stats, You can disable specific worlds from tracking stats.
  disableCertainWorldStats: false
  enabledWorlds:
  - world
  - pvp

# Kill Streaks track how many kills in a row a player has. (Will display on the /stats, and Scoreboard)
  KillStreaks:
    enabled: true

# Premium Only
# Combat Tags, Place fighting players into a state that locks the players from escaping from the aggressor.
CombatTags:
  enabled: false
  tagTime: 10
  disableFlight: true
  disableCommands: true
  healKiller: false
  disabled:
    - "fly"
    - "spawn"
    - "hub"
    - "home"

# Scoreboard Settings, Self explanatory.
Scoreboard:
  enabled: true
  toggledByDefault: true
  dateTimeZone: PST
  dateFormat: "MM/dd/yyyy"
  defaultScoreboard: default
  Economy:
    enabled: true

#Stats Command Settings. Added %passive-mob-kills% and %hostile-mob-kills%
StatsCommand:
  enabled: true
  enable-permission: false
  customMessage: false
  message:
  - "&9&l&m----------------------"
  - "&3User: &7%user%"
  - "&3Kills Rank: &7%rank%"
  - "&3Kills: &7%kills%"
  - "&3Deaths: &7%deaths%"
  - "&3KD: &7%kd%"
  - "&3Streak: &7%streak%"
  - "&r"
  - "&3Passive: &7%passive_mob_kills% "
  - "&3Hostile: &7%hostile_mob_kills% "
  - "&3Arrows Shot: &7%arrows_shot% "
  - "&3Arrows Hit: &7%arrows_hit% "
  - "&3Damage Dealt: &7%damage_dealt% "
  - "&3Damage Taken: &7%damage_taken% "
  - "&9&l&m----------------------"


# Leaderboard Settings. Custom Message supported.
Leaderboard:
  number-of-players-to-show: 10
  playerFormat: "&7  #&f%rank% &3%player% &f- &7%amount%"
  killsTitle: "Kills Leaderboard"
  deathsTitle: "Deaths Leaderboard"
  mobsTitle: "Mob Kill Leaderboard"
  message:
  - "&8   &l&m                              "
  - " "
  - "&b&l   %title%"
  - " "
  - "%players%"
  - " "
  - "&8   &l&m                              "

# Premium Only
# Could Result in slower load speeds.
MobTracking:
  enabled: false

database:
  # There's two database types
  # SQLITE
  # MYSQL
  type: sqlite

  # <<< If you're using SQLITE you should ignore under >>>
  database: "data"
  hostname: 127.0.0.1
  port: 3306
  username: "root"
  password: "1234"
  bungee: false


#Hologram Settings
Holograms:
  number-of-players-to-show: 10
  killsTitle: "&e&lKills Leaderboard"
  deathsTitle: "&e&lDeaths Leaderboard"

# Premium Only
  killStreakTitle: "&e&lKill Streak Leaderboard"
  mobKillsTitle: "&e&lAll Mob Kills Leaderboard"
  passiveKillsTitle: "&e&lPassive Mob Kills Leaderboard"
  hostileKillsTitle: "&e&lHostile Mob Kills Leaderboard"
  arrowsShotTitle: "&e&lArrows Shot Leaderboard"
  arrowsHitTitle: "&e&lArrows Hit Leaderboard"
  damageDealtTitle: "&e&lDamage Dealt Leaderboard"
  damageTakenTitle: "&e&lDamage Taken Leaderboard"

  playerFormat: "&7  #&f%rank% &3%player% &f- &7%amount%"

```
