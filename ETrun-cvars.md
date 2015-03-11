List of cvars introduced in ETrun:

Note: some cvars use bitflagged value, it means you can combine options by making the sum of their related flags.

## Server side

### Game physics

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

### Security

* **g_floodProtect** _0|1_: disable/enable flood protection. Default value is 1.
* **g_floodThreshold** _value_: limit of sent commands allowed. Default value is 8.
* **g_floodWait** _value_: time interval between 2 commands. Default value is 768.

* **g_maxConnsPerIP** _value_: maximum connections from a same IP address. Default value is 3.

* **g_maxNameChanges** _value_: maximum name changes allowed by map. Use -1 to disable. Default value is 3.

### Timeruns.net API
* **g_useAPI** _0|1_: disable/enable use of API module. Default value is 0.
* **g_APImoduleName** _value_: name of API module (the module must be located in fs_homepath or fs_basepath). Default value is "timeruns.mod".
* **g_cupMode** _0|1_: disable/enable cup mode. Default value is 0.
* **g_cupKey** _value_: access key to be used while server is in cup mode and to send records for an event on timeruns.net. Default value is "".

### Custom mapscripts
* **g_mapScriptDirectory** _value_: name of custom mapscripts directory. Default value is "custommapscripts".

### Timelimit
* **timelimit** _value_: amount of time before a random map gets loaded. Default value is 0 (no timelimit). Requires API.

### GeoIP
* **g_useGeoIP** _0|1_: disable/enable use of GeoIP. Default value is 1.
* **g_geoIPDbPath** _value_: Path to GeoIP database inside etrun directory. Default value is "GeoIP.dat".

### Misc
* **g_enableMapEntities** _value_: enable entities according to the given **bitflagged** _value_. Default value is 31.

### Logging
* ** g_chatLog** _0|1_: disable/enable separate player chat file logging (chat.log). Default value is 1. Introduced in 1.2.0.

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

## Client side

### Speed meter
* **cg_drawSpeedMeter** _0|1_: hide/show speed meter. Default value is 1.
* **cg_speedMeterX** _0-640_: speed meter horizontal position. Default value is 320.
* **cg_speedMeterY** _0-480_: speed meter vertical position. Default value is 220.

### CGaz
* **cg_drawCGaz** _0|1|2|3|4_: type of CGaz HUD. Use 0 to disable. Default value is 0.

### Timer
* **cg_drawTimer** _0|1_: hide/show timer. Default value is 1.
* **cg_timerX** _0-640_: timer horizontal position. Default value is 320.
* **cg_timerY** _0-480_: timer vertical position. Default value is 420.

### Checkpoints
* **cg_drawCheckPoints** _0|1_: hide/show checkpoints. Default value is 1.
* **cg_checkPointsX** _0-640_: checkpoints horizontal position. Default value is 320.
* **cg_checkPointsY** _0-480_: checkpoints vertical position. Default value is 435.
* **cg_maxCheckPoints** _value_: maximum number of checkpoints displayed. Default value is 5.
* **cg_autoLoadCheckpoints** _0|1_: automatically load your PB checkpoints. Default value is 0.

### Hide other players
* **cg_hideOthers** _0|1_: disable/enable other players hiding. Default value is 1.
* **cg_hideRange** _value_: range of units where you want others to be hidden. Default value is 128.

### Hide yourself from other players
* **cg_hideMe** _0|1_: disable/enable hiding from other players. Default value is 0.
* **cg_specLock** _0|1_: disable/enable spec lock. Default value is 0.

### Draw pressed keys
* **cg_drawKeys** _0|1|2|3_: type of pressed keys. Use 0 to disable. Default value is 1.
* **cg_keysX** _0-640_: keys horizontal position. Default value is 550.
* **cg_keysY** _0-480_: keys vertical position. Default value is 210.
* **cg_keysSize** _value_: size of displayed keys. Default value is 64.

### Authentification
* **cg_timerunsToken** _value_: store your timeruns.net authentification token. Default value is "".
* **cg_autoLogin** _0|1_: disable/enable auto login. Default value is 0.

### Popups
* **cg_numPopups** _value_: number of popups displayed on HUD. Default value is 5.
* **cg_popupTime** _value_: delay in msec between popups. Default value is 1000.
* **cg_popupStayTime** _value_: time in msecs that popup will stay before fading. Default value is 2000.
* **cg_popupFadeTime** _value_: time in msecs that popup takes to fade out. Default value is 2500.

### Info panel
* **cg_drawInfoPanel** _0|1_: hide/show info panel. Default value is 1.
* **cg_infoPanelX** _0-640_: info panel horizontal position. Default value is 537.
* **cg_infoPanelY** _0-480_: info panel vertical position. Default value is 2.

### Demos
* **cg_autoDemo** _0|1_: disable/enable recording demos automatically. Default value is 0.
* **cg_keepAllDemos** _0|1_: specify if only PB or all demos are kept. Default value is 1.

### Save/load related
* **cg_loadViewAngles** _0|1_: disable/enable restoring player view angles when loading its position. Default value is 1.
* **cg_loadWeapon** _0|1_: disable/enable restoring player weapon when loading its position. Default value is 1.
* **cg_autoLoad** _0|1_: disable/enable automatically restore player position when he gets killed. Default value is 1.

### Misc
* **cg_drawOB** _0|1_: hide/show OverBounce detector. Default value is 0.
* **cg_viewLog** _0|1_: disable/enable displaying the game console outside of the game. Default value is 0.

### Scoreboard
* **cg_countryFlags** _0|1_: disable/enable displaying country flags on scoreboard (server needs to support GeoIP). Default value is 0.