# Things to be done

## ETrun

### 1.0.0

* add a cvar to autoload checkpoints
* add a cvar for permanent speclock (cg_speclock)
* add a cvar for settings about keeping demos (cg_keepDemos), only PB, all...
* add an option to /loadCheckpoints command to load checkpoints from other players
* clean demos name (map/run) before saving it
* increase noclip speed
* see the delta between old and new rec when it gets improved
* make some infos available to players (draw jumps speed, start/stop speed)
* check g_sendscore func (https://github.com/etlegacy/etlegacy/commit/2226767ca557a979b2f60b9d4cac77fe6527a9b8)
* increase by 1 character field "Time" on scoreboard

### Later or never

* add /currentRecords <runName> : It should show records of all players on the server from current round only. (lock & Wut)
* autoload restores current weapon
* Handle specific map settings (physics, save/load, drowning, hold doors open)
* improve OB detector (below OB)
* do #todo's and fix #fixme's, remove #removeme's in source :p
* add the ability to know the current speed/run time at checkpoints
* fix conerbug/wallbug (possible ?)
* add CP comparison with specced player when spec
* add rocketruns support
* add ingame commands like !top
* fix API module using on OSX (bus error when creating a new thread)
* improve ingame chat, you see the last 10 messages like in CSS
* add a last chance after vote pass, check Warsow and think about a way to set a timeout to prevent player to delay map changes
* add server side demos

## Site

* make a tutorial on how to run a server
* make a map database