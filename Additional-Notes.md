# Camera and Light Calculations
The code for the camera and Light Calculations can be found in [here](https://github.com/yohancsx/MinionsStereoCamera/tree/main/InternshipFiles), in the matlab.mlx files. 
You will likely need at least matlab version 2019 to run the code, as well as the image processing toolbox.
Furthermore, additional information on how the calculations were made are available in the PowerPoints, 
but some relevant/important info is linked below:

# Experimental section
The experimental section has some additional housing designs (for a power boost board and for an esp32 based board with integrated camera), a general housing design, the initial housing designs, and the datasheets for some electronics components that could be used to create a better power board for the project. An integrated board would have a boost converter to take the lipo battery 3.7 volts up to 5v at 1A for the microcontroller, camera and lights and also have an integrated timer module. If the board also had a microprocessor chip (some kind of AVR or ESP based microprocessor) built in then it would reduce the need to purchase an extra component. This type of board would greatly reduce the size of future similar projects, and allow for the integration of several components onto a single board. 

# Conclusion
