#Xavier PAC Lighting Network
The network at xavier allows for many universes of control, and multi console setups. It uses sACN/ETC NET 3 to communicate. 

## The network
Lighting consoles can plug into the network at terminals in the booth, or SL. SL only has one port, while the booth has two. There are also ports up on the dimmer mez. The ports all go to a cisco switch on the dimmer mez. This switch also connects to the SENSOR racks on the dimmer mez, and the sACN to dmx units. The dimmers take up universe 1. The rest of the universe are used for dmx controlled lights. Currently, we have support for 10 universes of control.

## Universe layout
* 1 - dimmers
* 2 - Elect 3
* 3 - Elect 2
* 4 - Elect 1
* 5 - Cat 1
* 6 - Cat 2
* 7 - BB HL
* 8 - BB HR
* 9 - Front apron
* 10 - High sides



