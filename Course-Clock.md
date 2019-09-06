## Course Clock

The course clock is a large five digit RGB LED 8 segment display. It also houses the main Raspberry Pi Hub. 

The clock has five inputs, four from the course gates (start, pause, resume, stop) and one from a reset button. The reset button will zero the clock and wipe any entrants from the current run, ready for someone else to register. 

When pause or stop are triggered, the clock will transmit the time to the main hub for recording of the results. This makes the clock the master for the time, and as the gate sensors are hard wired it should be the most accurate due to no API lag. 

The clock will also accept UDP broadcasts over the wireless network. 

### reset
This will do a reset on the clock and put all run details back to zero

### rainbow
This will make the clock pulse like a rainbow. 
