These are 3.3v Adafruit Trinket devices, with an SR04 ultrasonic sensor connected. 

Hardwired into the main timer to cut down on latency, etc. They will still be battery powered locally, but on trigger the output will go low to send a signal to the timer. The signal will stay low for a few seconds, then the gate will reset. This is to make it more reliable and debounce the circuit. 

