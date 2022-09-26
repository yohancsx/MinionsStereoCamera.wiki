## CAD file instructions
The CAD files are located in [this](https://github.com/yohancsx/MinionsStereoCamera/tree/main/CAD/Fusion360%20CAD) folder. The final assembly file contains the entire assembly, whereas the sub files such as the camera and housing mounts contain the other relevant CAD sub files.

## 3d Printing Instructions
Below are the 3D printing instructions for all the 3D printed parts in the project, divided by material type. The print material used for the FDM prints is PLA (brand varies), the print material for resin is Black V4 (formlabs), but a stronger resin such as tough 2000 could be used as well. It is recommended to use a high quality 3D printer as supports can sometimes be difficult to remove.

### FDM
List of FDM parts (can be found [here](https://github.com/yohancsx/MinionsStereoCamera/tree/main/CAD/Print%20Files)
* Full Camera Mount.3mf
* HDMI Spacer.3mf
* M3 Mount Piece Camera.3mf
* Bottom Battery Holder.3mf
* CSI Holder.3mf
* Full Housing Mounting.3mf
* Carclo Spacer.3mf
* Full Light Mount.3mf
* Mount M3 Light.3mf

Print Orientations for M3 Mounts:

![](https://github.com/yohancsx/MinionsStereoCamera/blob/main/Images/print_orientation_M3_mounts.PNG)

Print Orientation for Housing Mount:

![](https://github.com/yohancsx/MinionsStereoCamera/blob/main/Images/print_orientation_housing_mount.PNG)

Print Orientation for Inner Mounts:

![](https://github.com/yohancsx/MinionsStereoCamera/blob/main/Images/print_orientation_housings.PNG)

Print Orientation for Camera and Light Mounts:

![](https://github.com/yohancsx/MinionsStereoCamera/blob/main/Images/print_orientation_mounts.PNG)


### Resin
List of resin parts (can be found [here](https://github.com/yohancsx/MinionsStereoCamera/tree/main/CAD/Print%20Files)):
* Camera Base.mf
* Front Housing Camera.3mf
* HDMI Top.3mf
* Front Housing.3mf (this is for the light housing)
* Rear Light Housing.3mf

Print Orientations for camera components:

![](https://github.com/yohancsx/MinionsStereoCamera/blob/main/Images/print_orientation_camera.PNG)

Print Orientations for Light Components: 

![](https://github.com/yohancsx/MinionsStereoCamera/blob/main/Images/print_orientation_light.PNG)

Additionally notes for the resin prints: it is important to remove the supports promptly (before drying or post-print curing) so that the resin is not chipped or damaged while removing supports. It is also very important to remove all excess resin (using a stiff brush or pick) before drying so that excess resin does not interfere with the tight tolerances on the o-ring and retaining ring seal. Also, for larger components (such as the camera housing base), drying slowly is best to avoid print warping. Printing with the smallest layer level is also recommended to help with the tight tolerances.



## Assembly of housings

### Camera Lens Mounting
Due to the way that the camera and lens are manufactures, in order for the lens to focus properly on the camera sensor, the spacer, or lens mount between the camera PCB with the sensor and the lens needs to be changed. To do this, unscrew the two screws holding the camera lens mount onto the PCB. Carefully place the 3D printed spacer on the PCB and screw it in so that it remains in place. Then, use the additional camera mount (Arducam M12 Mount 6mm height, the smallest lens mount) and install it on top of the camera lens spacer. Make sure that the lens spacer and lens mount are tightened tightly to the camera PCB to prevent resin leakage during the filling step.

![](https://github.com/yohancsx/MinionsStereoCamera/blob/main/Images/arducamScrews.PNG)

### Viewport Assembly
Viewport assembly is fairly straightforward, it is recommended to assemble the viewport before resin filling, in case the front of the housing becomes damaged and needs to be replaced. First place the O-ring inside the groove, making sure the groove is clean. Then slide in the glass disc vertically, making sure it compresses the O-ring. Finally, use a set of needle nose pliers or other tool to compress the retaining ring and slide it into the retaining ring slot. Here it helps to have a tool (such as the rear end of a screwdriver) to press the glass disc onto the O-ring and leave room for the retaining ring to slide into the slot. To remove the retaining ring, perform the same process in reverse. Note that compression of the retaining ring does store a lot of energy, and it can fly off dangerously if the pliers lose their grip.

![](https://github.com/yohancsx/MinionsStereoCamera/blob/main/Images/housingDiagram.PNG)

#### Camera
The camera (part inside the housing), should be assembled as shown below. Using a short CSI cable allows the cable to loop around the CSI to HDMI adapter and around the rear of the camera. Folding the CSI cable (gently) allows it to fit nicely inside the housing and helps keep the camera stable during resin filling.

Top View:

<img src="https://github.com/yohancsx/MinionsStereoCamera/blob/main/Images/PXL_20220526_020410349.jpg" width="500">


Side View:

<img src="https://github.com/yohancsx/MinionsStereoCamera/blob/main/Images/PXL_20220526_020418973.jpg " width="500">

Once the camera is assembled as shown above, place the camera inside its housing (the base) and you can easily plug in the HDMI cable through the lower rectangular slot in the base of the housing., this completes the housing side of the camera wiring.

For the HDMI cable wiring, the idea is that the HDMI cable coming out of the camera housing needs to be routed out of the camera housing and into the bluerobotics housing. This is not possible due to the size of the HDMI terminator, so the idea is to cut the HDMI cable, pass it through the penetrator, and then reconnect it back together. You can use any HDMI cable, but make sure to remove the outside rubber casing on a large section to expose the wires, and then cut them at different lengths so that the solder joints overlap. After this, you can pass the cable through the penetrator. Then (starting with the smallest wires) you can re-solder the wires together, making sure to use electrical tape  when finished to wrap the bundle together. This will look pretty messy, but it works quite well. See the figure below.  

#### Lights
For the light wiring, first assemble the light and the light lens. To do this, a small amount of superglue can be used to simply glue the lens to the light PCB board. Then, the PCB can be wired by soldering wires to the (+) and (-) pads on the light PCB board. These wires can be terminated with female header pins for easier testing and connection to the light driver. Choice of wire does not especially matter. 
Once the lights are wired, they can be plugged into the light driver as shown. 

Image of the wires on the light driver

![](https://github.com/yohancsx/MinionsStereoCamera/blob/main/Images/powerGroundDriver.PNG)



Image of the light plugged into the driver with short wires


![](https://github.com/yohancsx/MinionsStereoCamera/blob/main/Images/lightWiring.PNG)


The light driver should be connected as shown in the wiring diagram.

#### Housing
Below are the images of the housing 3d printed mounts, both inside and outside the blue robotics housing. The best way to mount parts in the housing is to firs connect all of the CSI cables, then slide the CSI to HDMI adapters into place. Then the raspberry pi boards (with bent headers attached) can be placed on the mount (they should slide onto the pegs). The CSI cables can then be folded and taped to the bottom of the housing  to keep them out of the way. The batteries can then be attached and wired through, and the all the other wires can be routed. The entire assembly can then be taped together (taping the wires down to avoid snagging) and slid into the housing after being turned on. Finally, the HDMI cables can be plugged in and everything can be screwed in to place including the top of the housing and the penetrators. The most difficult part of the process is keeping the batteries in place and routing all the wiring in such a way that it does not cause snags (this could use some improvement).

![](https://github.com/yohancsx/MinionsStereoCamera/blob/main/Images/electronicsAssembly.PNG)

![](https://github.com/yohancsx/MinionsStereoCamera/blob/main/Images/electronicsInHousing.PNG)

## Resin Filling
To resin fill the housings, first mix at least one cup of resin for each housing, this will ensure that you have enough resin even accounting for spillage. Mix the two part resin and put the resin cup under a vacuum chamber for a short period of time (a few minutes) to allow the bubbles to out-gas. A thinner/less viscous resin will improve this step and lead to less bubbles. Remove the resin from the vacuum chamber and carefully pour it into the housings. the camera housing should be filled up until the bottom of the lens mount. The light housing should be filled until the base of the light PCB. This is more difficult, as the light PCB is very thin and not always level with the base of the housing. It helps to fill the resin slowly, by filling a small amount at a time, shaking the housing slightly to let the resin settle, then filling a bit more resin. It also helps to use a brush or toothpick to coat the mating surface of the housing with resin (the place where the top of the housing bonds to the bottom) to allow the housing to bond together better (you can also use a bit of superglue on parts to hold them in place while the resin fills. After the housings are filled, press the top of the housing onto the bottom and wipe off the excess resin. Images of the resin filling are below.

![](https://github.com/yohancsx/MinionsStereoCamera/blob/main/Images/lightFilling.PNG)

![](https://github.com/yohancsx/MinionsStereoCamera/blob/main/Images/cameraFilling.PNG)

Note that the resin filled housings should be clamped while they dry to ensure proper filling.

## Wiring Diagrams
The wiring diagrams are mostly self-explanatory. The leader schematic is for the leader camera, and the follower for the follower (based on the code).
The main power board is the power-boost board from adafruit, which handles charging and conversion of the 3.7V to 5V. This can be regulated by either a microcontroller which switches the power on and off intermittently to the raspberry pi and lights (using a FET), or by using the timer board (the better solution), this is shown by the two schematics below. In this case, the power lines are indicated with the red plus, and the ground by the black minus signs. All the wiring can be done with male and female header pins and ~20 awg wire, but the power and ground connections are easiest to make using the proto board connections. Finally, the leader and follower boards can both be connected to the DONE pin (on either the timer or the microcontroller), but only one is needed for the system to work (this is described in the code section). 

The leader schematic

![](https://github.com/yohancsx/MinionsStereoCamera/blob/main/Images/leaderSchematic.PNG)

The follower schematic

![](https://github.com/yohancsx/MinionsStereoCamera/blob/main/Images/followerSchematic.PNG)

The first power setup

![](https://github.com/yohancsx/MinionsStereoCamera/blob/main/Images/powerSetup1.PNG)

The second power setup

![](https://github.com/yohancsx/MinionsStereoCamera/blob/main/Images/powerSetup2.PNG)

