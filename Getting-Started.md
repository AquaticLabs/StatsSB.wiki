This page is here to help you install and configure the plugin.

### Overview
---

- [Requirements](#requirements)
- [/Stats](#stats)
- [/Togglescoreboard](#togglescoreboard)
- [/Leaderboard](#leaderboard)
- [/Dleaderboard](#dleaderboard)<br/>

---

## Requirements
StatsSB and StatsSBPremium runs on the Java edition of Minecraft for servers.

**Tested Versions and Types**
- 1.8 -> 1.15.2
- Spigot, Paper

This plugin do not require any plugins to run, but can be expanded upon with some plugins.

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

# Disable Certain World Stats, You can disable specific worlds from tracking stats.
  disableCertainWorldStats: false
  enabledWorlds:
  - world
  - pvp

# Kill Streaks track how many kills in a row a player has. (Will display on the /stats, and Scoreboard)
  KillStreaks:
    enabled: true

# **PREMIUM ONLY**
# Combat Tags, Place fighting players into a state that locks the players from escaping from the aggressor.
CombatTags:
  enabled: false
  tagTime: 10
  disableFlight: true
  disableCommands: true
  disabled:
    - "fly"
    - "spawn"
    - "hub"
    - "home"

# Scoreboard Settings, Self explanatory.
Scoreboard:
  enabled: true
  dateTimeZone: PST
  Economy:
    enabled: true
  layout:
    - "&2StatsSB"
    - "&7%date%"
    - "%blank-1%"
    - "&fKills: &3%kills%"
    - "&fDeaths: &3%deaths%"
    - "&fKD: &3%kd%"
    - "&fStreak: &3%streak%"
    - "%blank-2%"
    - "&7&l&m-------------"

#Stats Command Settings. Added %passive-mob-kills% and %hostile-mob-kills%
StatsCommand:
  enabled: true
  enable-permission: false
  customMessage: false
  message:
  - "&9&l&m----------------------"
  - "&3User: &7%user%"
  - "&3Placement: &7%rank%"
  - "&3Kills: &7%kills%"
  - "&3Deaths: &7%deaths%"
  - "&3KD: &7%kd%"
  - "&3Streak: &7%streak%"
  - "&r"
  - "&3Passive: &7%passive-mob-kills% "
  - "&3Hostile: &7%hostile-mob-kills% "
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

# **PREMIUM ONLY**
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
  mobKillsTitle: "&e&lMob Kill Leaderboard"
  playerFormat: "&7  #&f%rank% &3%player% &f- &7%amount%"
```
