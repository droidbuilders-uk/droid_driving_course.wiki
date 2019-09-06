## Bump Sensors

The bump sensor board is the same for both the bump stop and slalom gates. 

<a href=images/bump_stop.jpg><img src="images/bump_stop.jpg" width="200" ></a>

* At the top of the board is a connector to go to a string of 9 neopixels arranged in a grid.
* The main board is a Wemos D1 Mini.
* To the right is a set of 4 DIP switches to program the address (1-15) of the sensor.
* Along the bottom are 4 connectors for simple switches. Two that trigger a pass, and two that trigger a fail.
* Finally, at the bottom right is a connection to a push button to reset the board.

Code for the Wemos D1 Mini can be found in this repository under the Arduino directory.

Each sensor is wifi enabled and connects to the private wifi hotspot on the main hub. On a pass/fail trigger, the sensor will send an HTTP request to the main hub containing the pass/fail, and the address of the sensor given by the position of the DIP switches. 

A pass will result in the neopixels turning green for 10 seconds, whilst a fail will turn them red for the same amount of time. After that the sensor resets, ready for the next run.

On powerup, the lights will pulse red whilst searching and connecting to the wireless access point. Once connected they will flash briefly through the rainbow and are then ready. If connection fails then they will flash red. If this happens, the sensor will still work to show the results of a pass or fail, but won't record this automatically. 

Power is supplied by a standard USB cable, so single 18650 cell powerbanks can be used. 

Power consumption:

* Waiting: 80mA
* Pass Lights: 100mA
* Fail Lights: 100mA

So, a 3000mAh capacity powerbank should last 25 hours between charges. Of course, real world usage and losses would reduce that, but 16+ hours should be fine.
