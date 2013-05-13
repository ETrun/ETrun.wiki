## Position

### Save/load

<pre>
/save [slot id]
</pre>
Saves your current position to the given slot id (0 by default).

<pre>
/load [slot id]
</pre>
Loads your saved slot id (0 by default) position, view angles if cg_loadViewAngles = 1 and weapon if cg_loadWeapon = 1.

## Timeruns.net related

<pre>
/login
</pre>
Performs a login on timeruns.net with cg_timerunsToken value.

<pre>
/logout
</pre>

<pre>
/records
</pre>
Request records of timeruns.net of every runs in the current map and print them.

<pre>
/loadCheckpoints [run name or id]
</pre>
Loads your PB record's checkpoints for the given run name or id (run #0 by default).

<pre>
/h [command]
</pre>
List ETrun commands or show help about given command if any.

<pre>
/rank [userName] [mapName] [runName] [physicsName]
</pre>
List from -5 to +5 records times & ranks.
When no option provided, this command will only work if requester if logged in, it will gives his rank on first run of current map with current physics settings. Otherwise, it will give output according to given options.

<pre>
/loadCheckpoints [userName] [runName or id]
</pre>
It will load PB checkpoints according to given options.

## Misc

Choose a class & weapon:
<pre>
/class class weapon [weapon2]
</pre>

## Speclock related

Prevent spectators to spectate you:
<pre>
/speclock
</pre>

Allow spectators to spectate you:
<pre>
/speunclock
</pre>

Invite a given spectator to spectate you:
<pre>
/specinvite 'player slot id'
</pre>

Uninvite a given spectator to spectate you:
<pre>
/specuninvite 'player slot id'
</pre>

## Chat

Send a private message to a player:
<pre>
/m 'player name or slot id'
</pre>