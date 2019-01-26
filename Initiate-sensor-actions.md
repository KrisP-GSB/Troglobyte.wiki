# Location and Purpose of code

Code forms part of `setup()`.
It sets action to true for all sensors that are present and activated (i.e. defined in `enum` list, and `tmr.countMax` not zero) before entering the main `loop()`, so that an initial measurement occurs at time 0. 

# Code snippet

Taken on 26/01/2019.

```C++
//..|....|....|....|....|....|....|....|....|....|....|....|....|....|....|....|
  //. Set Action to true
      for (int s = 16; s > sensBase;  s--) {                                    // Flagging all sensors for action before entering loop
        tmr.action & tmr.countMax[s];                                           // Wiki is needed to document what this loop does
        tmr.action <<= 1;
      }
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

