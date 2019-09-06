# Overview of System

This system automates the recording of runs, and will also ease the setup by making everything wireless to get rid of the miles of cable that the original had. 

A central main hub running on a Raspberry Pi runs the python code in this repository. That code will render webpages to display the current run information, results, etc. This central hub may or may not have a monitor hooked up to it.

Other monitors with a Pi Zero attached can be configured for extra displays, connecting to the hub wifi network.

An [[RFID Reader]] will allow a driver to scan in his droid. Each droid will be assigned an RFID tag containing the name of the droid, id number, name of the driver, and their id number. Once the tag is scanned, the droid and driver will be displayed on the main scoreboard screen and they will be ready to start a run. 

[[Bump Sensors]] around the course are all wifi enabled and connect to the main hub. When triggered they will send a signal (HTTP call) to the main hub to record any penalties. 

[[Timing Gates]] have replaced the old microswitch gates and connect directly into the main clock and when triggered will send an HTTP call to the main hub.

The large [[Course Clock]] over the center of the course shows clock time of the run (actual seconds) and also holds an Arduino that receives the connections from the [[Timing Gates]]

<a href=images/overview.jpg><img src="images/overview.jpg" width="750" ></a>
