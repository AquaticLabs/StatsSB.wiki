[discord]: https://discordapp.com/invite/kNs5DP7
[spigot]: https://www.spigotmc.org/resources/statssb-premium.77081/
[statistics]: https://bstats.org/plugin/bukkit/StatsSB

This page shows all commands, including with a detailed description of what every command does.

### Overview
---

- [/StatsSB](#statssb)
- [/Stats](#stats)
- [/Togglescoreboard](#togglescoreboard)
- [/Leaderboard](#leaderboard)
- [/DLeaderboard](#dleaderboard)
- [/MobLeaderboard](#mobleaderboard)<br/>

**Premium Only**
- [/CombatTags](#combattags)


---
#### `/StatsSB`
**Description:** <br/>
Main plugin command.

**Arguments:** <br/>
- `<none>` - shows help message
- `<reload>`<br/><br/> - reloads the configurations.

**Stats Modifying Args:**<br/>
- `<set> <name> <kills|deaths> <amount>` - sets the players stat type to <amount>.
- `<add> <name> <kills|deaths> <amount>` - adds <amount> to players stat type. 
- `<remove> <name> <kills|deaths> <amount>` - removes <amount> to players stat type. 
<br/><br/>
**Lite Only**
- `<createdisplay> <name> <kill|death>` - creates a hologram with the name <name>
- `<deletedisplay> <name>` - deletes a hologram with the name <name>
<br/><br/>
**Premium Only**
- `<hologram>`
  - `create <name> <kill|death|mob>` - creates a hologram with the name <name>
  - `delete <name>` - deletes a hologram with the name <name>
  - `purge <type>` - removes all stats of type.

**Permission:** <br/>
- `statssb.reload` - permission reload permission
- `statssb.admin` - permission for all modify stats commands hologram commands.

**Examples:** <br/>
```
/statssb set extremesnow kills 5
/statssb createdisplay SpawnKillsBoard kill
```

---
#### `/Stats`<br/>
**Description:** <br/>
Show's your or another players stats.

**Arguments:** <br/>
- `<player>` - Optional

**Permission:** <br/>
- `statssb.stats` - You can enable this permission in the config.
---
#### `/ToggleScoreboard`
**Description:** <br/>
Toggle's the players scoreboard

**Permission:** <br/>
- `statssb.togglescoreboard` - You can enable this permission in the config.
---
#### `/Leaderboard`
**Description:** <br/>
Display's the kill leaderboard to the player in chat.

**Alias:** <br/>
- `/lb`

**Permission:** <br/>
- `statssb.leaderboard`
---
#### `/DLeaderboard`
**Description:** <br/>
Display's the death leaderboard to the player in chat.

**Alias:** <br/>
- `/dlb`

**Permission:** <br/>
- `statssb.dleaderboard`
---
#### `/MobLeaderboard`
**Description:** <br/>
Display's the mob kills leaderboard to the player in chat.

**Alias:** <br/>
- `/mlb`

**Permission:** <br/>
- `statssb.mobleaderboard`
---
#### `/CombatTags`
**Description:** <br/>
Lock players into combat on damage for <x> amount of time. <br/>
*Premium plugin feature.*

**Arguments:** <br/>
- `<none>` - shows help message
- `<add> <player>` - "tag" a player in combat through command.
- `<remove> <player>` - remove a players "tag" shows help message

**Permission:** <br/>
- `statssb.combattags` - Access to add/remove players.
- `statssb.admin` - Access to add/remove players.
---
