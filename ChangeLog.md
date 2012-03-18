## What have been done before release :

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
* introduced g_maxConnsPerIP cvar to set a limit to connections from a same IP
* removed corpses, dropped weapons, dropped helmets
