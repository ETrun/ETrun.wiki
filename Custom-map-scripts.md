## List of supported maps

* adlernest
* braundorf_b4
* bremen_b3
* frostbite
* fueldump
* goldrush
* oasis
* radar
* railgun
* sp_delivery_te
* supply
* lnatrickjump
* chocojump1_3
* quakejump
* kj
* ldtj_b1
* tutorialjump
* battery

## Adding timerun entities to an existing map script

Take the map script, located in map pk3 in maps fodler.
Look for this block:
<pre>
game_manager
{
	spawn
	{
</pre>
We put timerun entities in `spawn` block, so that they are placed in the map when the map is loaded.

### Starting & ending points

Here is an example of a starting point:

<pre>
// Trigger multiple
create
{
	origin "340 -3104 1516" // x y z coordinates of entity position
	mins "-28 -24 -20"
	maxs "28 24 20"
	classname "trigger_multiple"
	target "starttimer1"
	contents "1073741824"
}
// Start timer
create
{
	origin "340 -3104 1516" // x y z coordinates of entity position
	classname "target_startTimer"
	targetname "starttimer1"
	name "East to truck" // Run name
}
// Colored start_1 entity
create
{
	origin "380 -3140 1600" // x y z coordinates of entity position
	classname "misc_gamemodel"
	mins "-90 -90 -25"
	maxs "90 90 25"
	model "models/mapobjects/timerun/start_1.md3"
	fps "12"
	frames "26"
	start "0"
	spawnflags "2"
}
</pre>

Basically, you can copy/paste these entities and change `origin` to coordinates where you want to put start of run in the map. You must put a run name too.

To get coordinates you can use ingame command `/viewpos`.

Then make the same for stop entity, and make sure to:
- use the same run `name` (e.g. name "East to truck")
- replace `start_` with `stop_` (e.g. target_startTimer -> target_stopTimer, )
- change `target` & `targetname` (e.g. targetname "starttimer1" -> targetname "stoptimer1")

Here is an example of stopping point:

<pre>
// Trigger multiple
create
{
	origin "340 -500 600" // x y z coordinates of entity position
	mins "-28 -24 -20"
	maxs "28 24 20"
	classname "trigger_multiple"
	target "stoptimer1" // *changed to stop
	contents "1073741824"
}
// Start timer
create
{
	origin "340 -500 600" // x y z coordinates of entity position
	classname "target_stopTimer"  // *changed to stop
	targetname "stoptimer1" // *changed to stop
	name "East to truck" // Run name
}
// Colored stop_1 entity
create
{
	origin "340 -500 600" // x y z coordinates of entity position
	classname "misc_gamemodel"
	mins "-90 -90 -25"
	maxs "90 90 25"
	model "models/mapobjects/timerun/stop_1.md3" // *changed to stop
	fps "12"
	frames "26"
	start "0"
	spawnflags "2"
}
</pre>

If you are making more running paths, be sure to use sequenced numbers:

PATH1: "starttimer1", "stoptimer1", "...timerun/start_1.md3", "timerun/stop_1.md3"

PATH2: "starttimer2", "stoptimer2", "...timerun/start_2.md3", "timerun/stop_2.md3"
etc.

### Checkpoints

Example of checkpoint:
<pre>
create
{
	origin "1520 -4080 368"
	mins "-272 -16 -208"
	maxs "272 16 208"
	classname "trigger_multiple"
	target "check2"
	contents "1073741824"
}

create
{
	origin "1520 -4080 368"
	classname "target_checkpoint"
	targetname "check2"
	name "Allies left to flag"
}
</pre>

You can make an amount of checkpoints mandatory, by adding `mincheckpoints "<number_of_required_checkpoints>"` on `target_stopTimer` entity, for example if you want to force player to trigger 2 checkpoints, use `mincheckpoints "2"`.

For example:

<pre>
create
{
	origin "3456 -2280 320"
	classname "target_stopTimer"
	targetname "stoptimerx"
	name "Allies right to flag"
	mincheckpoints "2"
}
</pre>


### Testing

Save your script and put it in `etrun/custommapscripts/` then you can test it by loading the map (`/map map_name`).

You will find example of scripts [there](https://github.com/boutetnico/ETrun/tree/master/etrun/custommapscripts).

## Deleting entities in an existing map

You can delete entities by `target` or by `targetname`. 
Here is an example how to delete by `target`:
<pre>
delete
{
  target "t76889"
}
</pre>

## Misc

func_fakebrush for just creating a brush, need to set contents.
e.g. contents 1 = clip => will make it a clip brush..
Trigger: 1073741824
		
Origin is the absolute center of the brush.
To get mins\maxs, just get the distance from the origin to a corner,
and set that as -x -y -z and x y z and you got a brush.
scriptname is like an "identifier" kinda, can be ignored\not used I guess
some more info: http://wolfwiki.anime.net/index.php/Map_scripting

Delete command doesn't work, you gotta use setstate <scriptname> invisible
or do remove in the spawn {} of the thingie:P