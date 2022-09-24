## Project Summary

To provide novel measurements of particle sinking rates, marine snow fluxes and particle densities, the minion stereo-camera system is proposed. The stereo camera system consists of two raspberry-pi cameras, lights and raspberry-pi zero control boards which are mounted in pressure housings on the outside of the minion float system. The system will be capable of taking stereo images of marine particle fields for the purpose of stereo-measurement. Stereo-measurements of these particle fields will allow for the determination of particle sizes and densities. Because the system is mounted on an isopychnal float, the camera system will also be able to take videos (at low frame rates) to determine the sinking rates of the particles. The current system design is a prototype of the camera and light system, with a focus on creating a housing system to keep the hardware working up to 500m. 

## BOM
| Item | Number Needed | Purpose | Cost (each) | Link | 
| :---         |     :---:      |     :---:      |    :---:      |          ---: |
| Ras Pi Zero   | 2     | Main camera control boards    | $10 (?)     | [LINK](https://www.raspberrypi.com/products/raspberry-pi-zero/)    |
| Cree LED Red   | 2      | Lights      | $4      | [LINK](https://www.ledsupply.com/leds/cree-xlamp-xpe-high-power-led-star) |
| Carclo spot lens medium   | 2       | Light lens      | $1  | [LINK](https://www.ledsupply.com/led-optics/10417-carclo-lens-medium-spot-led-optic) |
| IMX477 raspi camera| 2| Camera | $74|[LINK](https://www.arducam.com/product/arducam-12mp-imx477-mini-high-quality-camera-module-for-raspberry-pi/) |
| Cree LED driver  | 2 | LED driver | $12 | [LINK](https://www.luxeonstar.com/500ma-externally-dimmable-buckpuck-dc-driver-leads)|
| Arducam CSI to HDMI module  | 4 | Convert between HDMI and CSI     | $14    | [LINK](https://a.co/d/4s9PVtp)|
| Arducam 15 pin to 22 pin cable   | 4      | Convert between camera and CSI adapter     | $5     | [LINK](https://a.co/d/2W3J4da) |
| M2 screws 20mm  | --       | --     | --    | --   |
| M3 screws 25mm  | --       | --      | --     | --    |
| JST 1.25mm female connector  | 1       | For battery     | $10 (?)| -- |
| Arducam M12 Mount 6mm height  | 2      | For camera lens spacing      | $5 | [LINK](https://a.co/d/i6ilOcy) |
| Adafruit Featherwing  | 1       | Component Wiring      | $5    | [LINK](https://www.adafruit.com/product/2884) |
| Adafruit Feather | 1       | Controller board     | $25     | [LINK](https://www.adafruit.com/product/5399) |
| Zip Ties 5cm length, 9mm width  | ~3      | Attachment to main body      | --     | -- |
| rubber sheeting/band  | --       | friction to help attachment      | --     | -- |
| 3.7V 2000mah Lipo  | 2 (?)| Battery      | $15    | [LINK](https://a.co/d/1BpCWAs) |
| Adafruit Powerboost 1000C  | 1       | Power distribution      | $25    | [LINK](https://www.adafruit.com/product/2465) |
| Bluerobotics 2 inch locking housing 150mm  | 1 | Housing| $52| [LINK](https://bluerobotics.com/product-category/watertight-enclosures/) |
| Bluerobotics 2 inch locking cap blank  | 1| Housing bottom | $34    | [LINK](https://bluerobotics.com/product-category/watertight-enclosures/)|
| Bluerobotics 2 inch locking cap 4 holes  | 1  | Housing top | $34 | [LINK](https://bluerobotics.com/product-category/watertight-enclosures/) |
| Bluerobotics WLP-M10-8.5 mm penetrator  | ~4  | Penetrators | $50 | [LINK](https://bluerobotics.com/product-category/watertight-enclosures/) |
| 3ft HDMI cable  | 2  | Camera Connectors | $10 (?)     | [LINK](https://a.co/d/26DMSbZ) |
| Buna O-ring (Part no 9262K617)  | 4     | Sealing     | $2     | [LINK](https://www.mcmaster.com/catalog/128/3872) |
| Borosilicate glass disc (Part no 8477K21)  | 4       | Viewports      | $10    | [LINK](https://www.mcmaster.com/catalog/128/4035) |
| Metal Retaining ring (Part no 98455A717)  | 4       | Sealing      | $2     | [LINK](https://www.mcmaster.com/catalog/128/3619) |
| IMX477 Lens  | 2 | Camera lens| $80| [LINK](https://www.edmundoptics.com/p/f8-6mm-focal-length-green-series-m12-mu-videotrade-imaging-lens/27049/) |

Total Cost (for a stereo-camera system): less than $500 (probably??)

## Engineering Component Notes/Prep

Most of the hardware items can be purchased from McMaster except for the bluerobotics housing components. These can be purchased from their website, bust make sure to order the correct diameter penetrators. The bluerobotics components come with tools such as O ring picks to install them, but the other components do require tools to be assembled. The most important tool is a set of pliers to squeeze the retaining ring with when it is placed inside the housing. Additional tools would be the basic tools required for resin filling (cups, paper towels, gloves) and the basic tools required for screwing and unscrewing things and a soldering iron for the electronics. Finally, a good FDM and resin printer are both needed for the printing of the components. 
