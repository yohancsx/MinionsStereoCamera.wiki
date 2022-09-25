# Raspberry Pi Zero Code
The code written (in this repository) should be very self explanatory (and well commented).
It basically sets an output pin to high, waits for an input pin to be set high, then captures image streams to the SD card.
Videos should be able to be synchronized in post processing by viewing when the light system has turned on, and generally looking at the order of the videos. Double check the pin numbers and delay times before running the code!
The only caveat is having the raspberry pi systems immediately run the code upon startup. To set this up, a guide can be found at:

https://www.dexterindustries.com/howto/run-a-program-on-your-raspberry-pi-at-startup/
or
https://www.instructables.com/Raspberry-Pi-Launch-Python-script-on-startup/

Also the code is basically organized into the leader and follower code, one goes on each raspberry pi.