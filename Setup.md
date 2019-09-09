# Setup

## Build Course
First step is to build the physical course.

## Power up Main Hub
Once the course is built (or whilst its being built) power up the main hub. This can be placed anywhere in the vicinity of the course, somewhere where there is handy power. Range shouldn't be a problem for most components of the course.

## Clock
With the main hub powered up, attach the clock to the cross beam with the screws included. Wire up the timing gate cables (make sure the correct cable goes to the correct gate, they are specific and should be labelled). Also wire in the reset button. Then, run a power cable to the clock and power it up. It should flash through a rainbow of colours after a few seconds once it connects to the wireless access point running on the main hub. 

## Bump Sensors
Attach the bump sensors in place on the course frame, and screw down. As you place each one, take a power bank from the case and plug it in. The lights will pulse red until a wireless connection is made at which point they will flash through a rainbow of colours. Repeat for all sensors.

## Screens
Power up any screens that are being used. As a minimum you should at least use the scoreboard screen. If a large monitor/tv is available it is probably best to plug this into that instead of one of the small screens. They take a while to power up as they are based on a Raspberry Pi Zero so don't really have much processing power. Once booted they should automatically display the correct screen.

## RFID Reader
This can just be powered from a power bank (eventually it will have its own batteries). Once powered up it will connect to the wifi. 

## Laptop
At any point after the main hub is powered you can connect a laptop up to run the admin. Connect to the wifi hotspot called 'r2course'. Once connected you can access the admin screen using any browser at the url: http://192.168.43.1:5000/admin

