# 2.9
Features added:
- Error trackers in the menu
- Error dump in the menu
- Drop Cycle tracker
- Eye Glow Leak for buried and origins
- Active zones display
- Generator kills tracker in total and this round
- Resonator kills average
- Turbine battery dislplay
- Button for giving all perman perks to the player in the map tab

Fixes:
- Resonator kills will be displayed on all players
- Loadouts can now be used when playing nopower
- Players will not get mulekick's starting weapon if they activate mulekick after the start
- Respawner timer no longer flickers in the blackencreen
- Zone display no longer flickers when changing zone (while beeing disabled)
- Box hits not updating

Changes:
- The STRAT TESTER menu is now on the main pause menu, instead of inside the options menu.
- The START TESTER menu is now inaccessible from the main menu.
- Averages now round to 2 decimals, sph included
- On buried, all brarricades will be destroyed except the two located next to the armory
- On Buried, the fountains will be broken
- Golden shovel and helmet will be given to all players since players now use pause_hard
- The `!remaining` has a new alias: `!rem`

# 2.8 - Buildable refactor
Features added:
- Buildables in Buried can now be toggled inside the menu.
- Buildables models now appear in the benches.
- Removed base game triggers for adding pieces since they sometimes overlapped with the new ones and prevented players from picking up buildables.
- Display the overheat % of Jetgun and Paralyzer, idea by [Santos](https://www.twitch.tv/santoilsignore_), implementation from [BO2 Reimagined](https://github.com/Jbleezy/BO2-Reimagined/commit/6337a23ad93c10d6b7dfd384863d1f3ce0916491)

Fixes:
- Fixed Leroy not spawning after a `fast_restart` inside the initial spawn delay.
- Leroy will no longer spawn dead.

Changes:
- Leroy will now start walking without the player giving him the initial booze.

# 2.7.1
- Uncap rounds
- Fix elevators not activiating by power
- Fix changing round not working in round transitions

# 2.7
Features added:
- Wind and Ice Staff timer
- Sliquifire timer
- Zombies in sight counter
- Zombies too far from the player
- Lock elevators on die rise
- Diner depart time picker

Fixes:
- Staff clip ammo is now filled with max ammos
- Minijug perman perk will be awarded by `!perma` after round 15
- Bus timer
- `!remaining` now resets the SPH meter.

Changes:
- All timers will stack under the others
- The despawner option will not show on survival maps as they dont have distance tracking
- In Origins, the air strike special grenade will be given instead of monkeys
- The new `Developer` will display the spawner locations, master spawner and the distance rings related to the master spawner, the `Despawners` option will only add the HUD stats

# 2.6.1
Fixes:
- HUD counters not updating

Features:
- Despawners timer

Changes
- the `developer` dvar is no longer changed when switching the despawner settings

# 2.6
Features added:
- !remaining command to set the zombies left in the round
- Boxhits and raygun average display toggle
- Origins mooving walls toggle
- Players can have independant HUD from the host
- Players now also get claymores and galvaknuckles on nuketown

Fixes:
- Strat Tester welcome is only printed once
- Zone location overlapping between players
- Trade average
- Perk menu on depot
- HUD desapears when in pause menu
- Shield hint string

# 2.5.1
- Fixed not getting the mulekick weapon back
- Force the revive trigger radious to be the default one


# 2.5.0
Features added:
- Localized HUD elements
- On NukeTown the map will automatically restart untill the Pack A Punch is in the green house
- The walls inside the crazy place on origins will not fall

Fixes:
- Fixed some of the menus

# 2.4
Fixes:
- Fixed special rounds on Origins and MOTD
- Fixed infinite afterlife lives

Features added:
- Added !points command to set the player's score
- Added an anchor leak counter on the HUD

Changes:
- Removed the anchor leak counter print

# 2.3.3
Improvements
- The Game, Map and Perks menu tabs are now only displayed during gameplay.
- Improved tab navigation and selection when switching between the main menu and gameplay.

Fixes
- Fixed an issue where the menu could attempt to open a tab that was no longer available.
- Removed the Perks option from Start Settings.
- Adjusted the Despawners option to only be available during gameplay.

Unfortunatly I did not keep track of the changes before this point.