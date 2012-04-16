List of cvars introduced in ETrun:

Note: some cvars use bitflagged value, it means you can combine options by making the sum of their related flags.

## Server side

### Game physics

**physics** _value_: changes game physics according to the given **bitflagged** _value_. Default value is 0.

<pre>Availabe flags for **physics**:

0 - Classic

1 - Flat jumping

2 - No fall damage

4 - Double jump

8 - Air control</pre>

### Misc
* **g_maxConnsPerIP** _value_: maximum connections from a same IP address. Default value is 3.

* **g_enableMapEntities** _value_: enable entities according to the given **bitflagged** _value_. Default value is 15.

<pre>Availabe flags for g_enableMapEntities:

0 - Classic

1 - Kill entities

2 - Hurt entities

4 - Jumppads (trigger_push)

8 - Velocity jumppads (trigger_push_velocity)</pre>

* **g_forceTimerReset** _0|1_: bypass "wait 9999" on start triggers preventing timer to reset. Default value is 1.

## Client side

### Speed meter
* **cg_drawSpeedMeter** _0|1_: show/hide speed meter. Default value is 1.
* **cg_speedMeterX** _0-640_: speed meter horizontal position. Default value is 340.
* **cg_speedMeterY** _0-480_: speed meter vertical position. Default value is 220.