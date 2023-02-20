This page shows all Placeholders
### Overview
---
Note - The placeholders marked with ** only work with the premium version!

| Placeholder            	| Section                  	| What it does                              	|
|------------------------	|--------------------------	|-------------------------------------------	|
| %date%                 	| Scoreboard.layout        	| Displays the date in specified timeZone   	|
| %blank-1% -> %blank-6% 	|        -                 	| Blank line placeholders, 1-6              	|
| %kills%                	|        -                 	| Player kills                              	|
| %deaths%               	|        -                 	| Player deaths                             	|
| %kd%                   	|        -                 	| Player KD                                 	|
| %streak%               	|        -                 	| Player Streak                             	|
| %passive_mob_kills%          	|        -                 	| Player Passive Mob Kills                     	|
| %hostile_mob_kills%          	|        -                 	| Player Hostile Mob Kills                     	|
| %all_mob_kills%          	|        -                 	| Player All Mob Kills                     	|
| %money%               	|        -                 	| Player Economy Balance                       	|
| ---------------------  	| -----------------        	| ----------------------------------------- 	|
| %user%                 	| StatsCommand.message     	| Player name                               	|
| %rank%                 	|        -                 	| Kills Leaderboard Rank                    	|
| %kills%                	|        -                 	| Player kills                              	|
| %deaths%               	|        -                 	| Player deaths                             	|
| %kd%                   	|        -                 	| Player KD                                 	|
| %streak%               	|        -                 	| Player Streak                             	|
| %passive_mob_kills% **    	|        -                 	| Passive Mob kills                         	|
| %hostile_mob_kills% **   	|        -                 	| Hostile Mob kills                         	|
| %all_mob_kills% **         	|        -                 	| Player All Mob Kills                     	|
| %arrows_shot% **         	|        -                 	| Totals arrows shot by player                  |
| %arrows_hit% **               |        -                 	| Totals arrows hit by player                   |
| %damage_dealt% **             |        -                 	| Totals damage dealt by player                 |
| %damage_taken% **             |        -                 	| Totals damage taken by player                 |
| ---------------------  	| -----------------        	| ----------------------------------------- 	|
| %rank%                 	| Leaderboard.playerFormat 	| Leaderboard rank                          	|
| %kills_rank%              	|        -                 	| Player rank in kill leaderboard              	|
| %deaths_rank%            	|        -                 	| Player rank in death leaderboard              |
| %mob_kill_rank% **            |        -                 	| Player rank in mob kill leaderboard           |
| %arrows_shot_rank% **      	|        -                 	| Player rank in arrows shot leaderboard        |
| %arrows_hit_rank% **       	|        -                 	| Player rank in arrows hit leaderboard         |
| %damage_dealt_rank% **        |        -                 	| Player rank in damage dealt leaderboard       |
| %damage_taken_rank% **       	|        -                 	| Player rank in damage taken leaderboard       |
| %player%               	|        -                 	| Player name                               	|
| %amount%               	|        -                 	| Amount of leaderboard (type)              	|
| ---------------------  	| -----------------        	| ----------------------------------------- 	|
| %title%                	| Leaderboard.message      	| Title of leaderboard                      	|
| %players%              	|        -                 	| "playerFormat" layouts.                   	|
| ---------------------  	| -----------------        	| ----------------------------------------- 	|
| %rank%                 	| Holograms.playerFormat   	| Leaderboard rank                          	|
| %player%               	|        -                 	| Player name                               	|
| %amount%               	|        -                 	| Amount of leaderboard (type)              	|
| ---------------------  	| -----------------        	| ----------------------------------------- 	|
| %last_hitter%                	| Combat Log             	| The last tagged player                      	|
| %tag_time%               	|        -                 	| Time left in combat tag                    	|
| %amount%               	|        -                 	| Amount of leaderboard (type)              	|


--- 

### PlaceholderAPI Placeholders
Only works with Premium Version.


Special Leaderboard permissions are as followed:
`%statssb_leaderboard_(type)_(rank)_(name/amount)% ` 

ex: `%statssb_leaderboard_kill_1_name%` and `%statssb_leaderboard_kill_1_amount%`  would be for example  (Notch 500)

---

| Placeholder             	| What it does                  	           |
|-------------------------	|-------------------------------	           |
| %statssb_kills%         	| Returns Players Kills         	           |
| %statssb_deaths%        	| Returns Players Deaths        	           |
| %statssb_kd%          	| Returns Players KD            	           |
| %statssb_streak%        	| Returns Players Streak        	           |
| %statssb_kills_rank%    	| Returns Players Kills Rank    	           |
| %statssb_deaths_rank%   	| Returns Players Deaths Rank   	           |
| %statssb_all_mob_kills% 	| Returns All Players Mob Kills 	           |
| %statssb_total_rank%  	| Displays players rank out of playerset ex: 3 / 50|