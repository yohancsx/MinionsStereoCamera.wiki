# Raspberry Pi Zero Code
The [code](https://github.com/yohancsx/MinionsStereoCamera/tree/main/RaspiCode) should be very self explanatory (its also commented).
It basically sets an output pin to HIGH on the leader, which the follower takes as input to start recording. Then, both cameras captures image streams to the SD card, and turn on the light during recording so a frame synchronization can occur. The camera video settings can be tuned in the code. The cameras will then turn off and save the video file with a timestamp to the raspberry pi desktop. Finally, the leader will stop sending a HIGH signal to the follower, after which the follower will output a signal to the power system, turning the entire system off. Optionally the leader can also connect to the power system to shut things off if the follower malfunctions. 
Videos should be able to be synchronized in post processing by viewing when the light system has turned on, and generally looking at the order of the videos. Double check the pin numbers and delay times before running the code.
The only caveat is having the raspberry pi systems immediately run the code upon startup. To set this up, a guide can be found at:

https://www.dexterindustries.com/howto/run-a-program-on-your-raspberry-pi-at-startup/
or
https://www.instructables.com/Raspberry-Pi-Launch-Python-script-on-startup/
