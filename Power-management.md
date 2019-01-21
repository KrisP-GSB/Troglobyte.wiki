# LED notifications

## Central setting

LED notification can be set using `setBlink`on `INP_input`.
Three states are possible: 
* 0: Always off
* 1: Off when not connected through USB
* 2: Always on

Not all LED notifications are set using setBlink. This behavior is by design. Following rules in general apply: 
* Initialisations and warnings are never turned off

## Individual setting

LED notifications for 'timed' activity can be turned off by commenting out the `Blink...()` actions (e.g. in `MSR_Measurer`. For this reason, each action calls a unique and dedicated 'Blink', instead of a generic instruction. 

## Technical remark

`setBlink` is a counter, which is increased when a USB connection is detected (and vice versa). This triggers different behavior by the `if (setBlink>1)` triggers. 
