Note: some cvars use bitflagged value, it means you can combine options by making the sum of their related flags.

## Game physics

**physics** _value_: changes game physics according to the given **bitflagged** _value_. Default value is 255.

<pre>Availabe flags for physics:

0 - vanilla ET

1 - Flat jumping

2 - No fall damage

4 - Ramp bounce

8 - Air control

16 - No overbounce mode

32 - Upmove bug fix

64 - Double jump

128 - Slick control</pre>

Sticky values for physics:

<table>
  <tr>
    <th>Physics</th><th>Value</th>
  </tr>
  <tr>
    <td>AP (no overbounce)</td><td>255</td>
  </tr>
  <tr>
    <td>AP (with overbounce)</td><td>239</td>
  </tr>
  <tr>
    <td>vQ3 (no overbounce)</td><td>19</td>
  </tr>
  <tr>
    <td>vQ3 (with overbounce)</td><td>3</td>
  </tr>
  <tr>
    <td>vET</td><td>0</td>
  </tr>
</table>

## Security

* **g_floodProtect** _0|1_: disable/enable flood protection. Default value is 1.
* **g_floodThreshold** _value_: limit of sent commands allowed. Default value is 8.
* **g_floodWait** _value_: time interval between 2 commands. Default value is 768.

* **g_maxConnsPerIP** _value_: maximum connections from a same IP address. Default value is 3.

* **g_maxNameChanges** _value_: maximum name changes allowed by map. Use -1 to disable. Default value is 3.

## Timeruns.net API
* **g_useAPI** _0|1_: disable/enable use of API module. Default value is 0.
* **g_APImoduleName** _value_: name of API module (the module must be located in fs_homepath or fs_basepath). Default value is "timeruns.mod".
* **g_cupMode** _0|1_: disable/enable cup mode. Default value is 0.
* **g_cupKey** _value_: access key to be used while server is in cup mode and to send records for an event on timeruns.net. Default value is "".

## Custom mapscripts
* **g_mapScriptDirectory** _value_: name of custom mapscripts directory. Default value is "custommapscripts".

## Timelimit
* **timelimit** _value_: amount of time before a random map gets loaded. Default value is 0 (no timelimit). Requires API.

## GeoIP
* **g_useGeoIP** _0|1_: disable/enable use of GeoIP. Default value is 1.
* **g_geoIPDbPath** _value_: Path to GeoIP database inside etrun directory. Default value is "GeoIP.dat".

## Logging
* **g_chatLog** _0|1_: disable/enable separate player chat file logging (chat.log). Default value is 1. Introduced in 1.2.0.

## Misc
* **g_enableMapEntities** _value_: enable entities according to the given **bitflagged** _value_. Default value is 31.

<pre>Availabe flags for g_enableMapEntities:

0 - Classic settings

1 - Force kill entities to work

2 - Force hurt entities to work

4 - Jumppads (trigger_push)

8 - Velocity jumppads (trigger_push_velocity)

16 - Location jumppads (using target_location)

32 - Disable hurt entities</pre>

* **g_forceTimerReset** _0|1_: turn off/on bypass "wait 9999" on start triggers preventing timer to reset. Default value is 1.

* **g_holdDoorsOpen** _0|1_: disable/enable doors staying open once open. Default value is 1.

* **g_disableDrowning** _0|1_: disable/enable drowning. Default value is 1.

* **g_debugLog** _0|1_: disable/enable debug logging. Default value is 0.

* **g_strictSaveLoad** _0|1_: disable/enable [strict save/load mode](https://github.com/boutetnico/ETrun/issues/41). Default value is 0.