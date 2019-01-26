# Location and Purpose of code

Code forms part of `setup()`.
It sets action to true for all sensors that are present and activated (i.e. defined in `enum` list, and `tmr.countMax` not zero) before entering the main `loop()`, so that an initial measurement occurs at time 0. 

# Code snippet

Taken on 26/01/2019.

```C++
//..|....|....|....|....|....|....|....|....|....|....|....|....|....|....|....|
  //. Set Action to true
      for (int s = sensLed; s > sensBase;  s--) {                                    // Flagging all sensors for action before entering loop
        tmr.action |= (tmr.countMax[s] > 0) << s;
      }
      if (set.debug) {Serial.print (tmr.action, BIN);}
```

# Generic explanation

This code runs backwards through the `enum` list of sensors, to build up a list of 16 bits in which 1 indicates 'action', and 0 'no action'. 

Example: 

Assume a Niph with 2 sensors (e.g. T and RH), then `tmr.action` could read (not necessarily after initialisation):

    0b 0000 0000 0000 1010

The least significant bit (location 0) corresponds to `sensBase` (= 0), which is always `false` (= 0), and is not used.

Sensor 1 (`sens01_T`) is scheduled for action, sensor 2 (`sens02_RH`) isn't. 

Also `sensLed` is scheduled for action (place 4). 

The sensor flags are always bracketed between those of `sensBase` and `sensLed`.

# Analysing code

Consider the above two-sensor example. 
* The `for` loop iterates the `enum` defined sensors from `sensLed` to `sensBase`.
* `sensBase` is correctly skipped (`s > sensBase`), because it does not have a corresponding action (i.e. when the base counter reaches its maximum, immediate action is taken, it does not need to be flagged).
* The line `tmr.action |= (tmr.countMax[s] > 0) << s;` is composed of elements on https://stackoverflow.com/questions/47981/how-do-you-set-clear-and-toggle-a-single-bit
* This lines does the following: 
  * Check if the sensor is not disabled (i.e. `tmr.countMax[]` is not 0)
  * The result of this check is `true` (= 1) or `false` (= 0)
  * This result is shifted left to a position equal to the `sens00_X` enum value (note that 0 means no shift, so position 1, and so on)
  * This value (e.g. ...00100) is then bitwise `or` compared with the value of `tmr.action`
  * Overall, this will add a 1 in the correct position, if the sensor is not disabled. 

The `Serial.print` line is used to debug/test the code. 
