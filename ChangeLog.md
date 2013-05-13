## 1.1.0 (13/05/2013)

* new: cvar cg_loadWeapon to restore weapon with /load and position autoloading [#25](https://github.com/boutetnico/ETrun/issues/25)
* new: added custom map scripts to remove secrets on some maps [#18](https://github.com/boutetnico/ETrun/issues/18)
* new: added GeoIP support [#29](https://github.com/boutetnico/ETrun/issues/29)
* new: cup mode support [#31](https://github.com/boutetnico/ETrun/issues/31)
* new: added specific map settings [#28](https://github.com/boutetnico/ETrun/issues/28)
* new: removed save2/load2 and added a strict save/load mode
* new: draw beginning of players IP & max FPS in /players command [#40](https://github.com/boutetnico/ETrun/issues/40)
* fix: doublejump loss issue [#9](https://github.com/boutetnico/ETrun/issues/9)
* fix: increased crosshair names detection area [#22](https://github.com/boutetnico/ETrun/issues/22)
* fix: saving demo with special characters in run names failed [#37](https://github.com/boutetnico/ETrun/issues/37)
* fix: binocular bug introduced in 1.0.2  [#26](https://github.com/boutetnico/ETrun/issues/26)
* fix: timer bug. Best time of session when you spec somebody doing a faster time becomes your best time  [#27](https://github.com/boutetnico/ETrun/issues/27)

## 1.0.2 (20/03/2013)

* fix: trigger exploit with map restart / match reset
* fix: exploit when falling to death in VET (timer wouldn't restart)

## 1.0.1 (25/02/2013)

* fix: 2 bugs that were causing server crash
* new: added a new server cvar g_debugLog
* change: replaced autotools by CMake
* change: better test scripts for Linux / OSX
* change: many useless and dead code removed (4k+ lines)

## 1.0.0 (26/01/2013)

* new: added a legend for scoreboard in Echap menu
* new: added new gamemode with a timelimit and a random map change when the timelimit is reached
* new: added server crash log
* change: enlarged demo list layout in main ET menu "Replay"
* change: /rank so that it prints top10 when requester does not have records
* change: /rank now displays number of records aka "rec count"
* change: in info panel, colorize jump speeds in red if jump n is slower than jump n - 1
* fix: don't load checkpoints when spectator
* fix: don't allow bad player names
* fix: crosshair names were displayed wrongly

## Beta 11 (23/11/2012)

* added an info panel on HUD (3 new cvars, cf [ETrun cvars](https://github.com/boutetnico/ETrun/wiki/ETrun-cvars))
* /loadCheckpoints can now load checkpoints from other players (cf [ETrun client commands](https://github.com/boutetnico/ETrun/wiki/ETrun-client-commands))
* added a new cvar (cg_keepAllDemos) to control how to keep demos
* added a new cvar (cg_specLock) for persistant specLock 
* added a new cvar (cg_autoLoadChecpoints) to automatically load your PB checkpoints 
* did many small fixes

## Beta 10 (02/10/2012)

* bring back Windows XP compatibility
* fixed [spectators voice chat issue](https://github.com/boutetnico/ETrun/issues/6)
* fixed crash on map change bug

## Beta 9 (19/09/2012)

* added popups control cvars
* added /rank command
* added /h command

## Beta 8 (15/08/2012)

* added new defrag-like drawkeys keyset (cg_drawKeys 3)
* added missing CGaz from TJMod (cg_drawCGaz 1,3 4)
* fixed [aircontrol bug](https://github.com/boutetnico/ETrun/issues/3) reported by Stealth
* added new [hurt&gib sounds](http://forum.timeruns.net/viewtopic.php?f=6&t=141) 
* ingame scoreboard now shows max speed of run currently played (the run where you set your best time)
* fixed [run max speed issue](https://github.com/boutetnico/ETrun/issues/4) reported by Stealth
* fixed map voting exploit after vote pass
* fixed some random bugs, please report any crash/bug on forum!

## Beta 7 (26/07/2012)

* VET: fixed cushion 'bug'
* VET: when killed, your timer was reset, now only self kill resets your timer
* VQ3: removed ramp bounce
* added save2/load2 (cf [ETrun client commands](https://github.com/boutetnico/ETrun/wiki/ETrun-client-commands))
* added delete script command (cf [Custom map scripts](https://github.com/boutetnico/ETrun/wiki/Custom-map-scripts))

## Beta 6 (22/07/2012)

* fixed VQ3 & VET accels
* allowed save while proning/crouching/in the air for VET
* disabled Q3-teleporters style for VET

## Beta 5 (18/07/2012)

* removed delay between hurts on hurt triggers to prevent bypass of them
* added hideme feature (cg_hideMe)
* added spec(un)lock, spec(un)invite commands
* enabled aircontrol for non logged players
* added private message command /m
* added autodemo (cg_autoDemo)
* added custom mapscripts support + colored start/stop entities
* when players set a new PB, it is now visible for all players in the console
* when you tie the server record it now says "has tied <player>"
* added banners printing to all players for SB updates
* small changes & fixes

## Beta 4 (17/06/2012)

* added a new cvar cg_viewLog to view ET Console outside of the game
* fixed scoreboard bug in "Status" field (Issue #1)
* added "Speed" field for spectators on scoreboard
* some bugfixes

## Beta 3 (14/06/2012)

* fixed map change delay bug
* login system
* /records command
* record streaming system
* force cl_maxpackets >= 30
* changed scoreboard "status" field, show login (L), CGaz (C), Running (R)
* added PB checkpoints loading (loadCheckpoints command)
* disabled drowning (g_disableDrowning cvar)
* added "/callvote randommap"

## Beta 2 (27/05/2012)

* spectators can now vote/callvote (thanks to Zero)
* added map existence check on callvote
* map change is now delayed by 15sec only if there is at least one active run
* fixed prone bug (view was acting weird while proning)
* cg_drawfps was working only for spectators, it's now fixed
* made ingame scoreboard bigger
* followed client while spectating was randomly changed, it's now fixed
* added the ability (cg_loadViewAngles) to disable loading view angles when using /load
* added class command from TJMod
* added a sound when you get killed by an ingame entity
* added pressed keys from TJMod (cf [ETrun cvars](https://github.com/boutetnico/ETrun/wiki/ETrun-cvars))
* made hurt triggers slower (1sec delay between hurts)
* scoreboard now displays your best time of the last/current run played
* added an option (cg_autoLoad) to automatically load your saved position when you get killed
* added a new physics flag (128) to enable slick control

## Beta 1 (20/05/2012)

* started from ET-GPL
* removed bots support
* replaced scons by GNU autotools (see README for compiling)
* clean code (removed warnings)
* did many bugfixes
* fixed callvote exploit
* removed multiview
* removed many unused (in timeruns context) etmain commands & cvars
* added instant spawn
* removed timelimit & endgame
* removed warmup
* removed intermission & debriefing
* unlimited stamina
* removed weapon stats, player stats, XP, medals, ranks, skills & rewards
* removed gametypes
* hardcoded g_speed & g_gravity in order to avoid cheating
* removed artillery & airstrikes
* updated weaponbank: removed dynamite, ammopacks, heavy weapons (kept panzer), added binoculars to every class
* removed mines
* disabled damages between players
* removed knockback (except for ourself at panzerfaust)
* removed blood related
* added userinfo checks to prevent exploits
* introduced g_maxConnsPerIP (cf [ETrun cvars](https://github.com/boutetnico/ETrun/wiki/ETrun-cvars)) cvar to set a limit to connections from a same IP
* removed corpses, dropped weapons, dropped helmets
* added physics cvar (cf [ETrun cvars](https://github.com/boutetnico/ETrun/wiki/ETrun-cvars))
* added flat jumping, doublejump, no falldamage, aircontrol (with +forward turning)
* forced pmove_fixed 1 for team players
* added speed meter cvar (cf [ETrun cvars](https://github.com/boutetnico/ETrun/wiki/ETrun-cvars))
* removed spawnshield
* introduced a new cvar (g_enableMapEntities) to enable hurt and kill entities
* added a new cvar (g_forceTimerReset) to fix timer who wouldn't reset on some maps
* removed player collisions (ghost players)
* added g_enableMapEntities flag 4 to add jumppads support (cf [ETrun cvars](https://github.com/boutetnico/ETrun/wiki/ETrun-cvars))
* added timer/checkpoints support
* added velocity jumppads support (g_enableMapEntities flag 8) (cf [ETrun cvars](https://github.com/boutetnico/ETrun/wiki/ETrun-cvars))
* forced clients to remove fog & foliage
* forced clients to have com_maxfps > 40
* updated limbo menu
* updated HUD
* display player names ingame even for enemies
* removed obituary messages
* added a flood protection system (cf [ETrun cvars](https://github.com/boutetnico/ETrun/wiki/ETrun-cvars))
* added a limit on name changes, with g_maxNameChanges (cf [ETrun cvars](https://github.com/boutetnico/ETrun/wiki/ETrun-cvars))
* added support of location jumppads (g_enableMapEntities flag 16) (cf [ETrun cvars](https://github.com/boutetnico/ETrun/wiki/ETrun-cvars))
* added a new scoreboard with flexible layout
* added save/load commands
* made teleporters Q3-like3
* players are moved to spectators after time of inactivity (g_inactivity)
* added a new cvar cg_drawOB to enable/disable OB detector (cf [ETrun cvars](https://github.com/boutetnico/ETrun/wiki/ETrun-cvars))
* added a new physics flag (16) to disable overbounce (cf [ETrun cvars](https://github.com/boutetnico/ETrun/wiki/ETrun-cvars))
* made cross-team fireteams
* fixed team switch passvote exploit + added delayed map change
* added players hiding (cg_hideOthers & cg_hideRange, cf [ETrun cvars](https://github.com/boutetnico/ETrun/wiki/ETrun-cvars))
* added a new physics flag (32) for upmove bug fix (cf [ETrun cvars](https://github.com/boutetnico/ETrun/wiki/ETrun-cvars))
* added CGaz 2 from TJMod (cf [ETrun cvars](https://github.com/boutetnico/ETrun/wiki/ETrun-cvars))
* fixed locked doors + added a new cvar (g_holdDoorsOpen) to hold doors open (cf [ETrun cvars](https://github.com/boutetnico/ETrun/wiki/ETrun-cvars))
* added Quoted-Printable encoding to ingame chat (allows using accents and special characters)
* added player times sent in server status (times can be seen in xfire for example)
* increased spectators speed (800 -> 1000)
* created an ingame menu