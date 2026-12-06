# PCB Design

## Overview

The PCB was designed in KiCad for the pressure-pad subsystem. The board integrates the PIC18F57Q43 Curiosity Nano, FSR01CE pressure-sensor circuitry, MCP6004 operational amplifier, 5 V voltage regulation, debugging components, and subsystem connections.

The PCB uses both the front and back copper layers for routing. The bottom copper layer also contains an Earth ground plane. Power and ground traces were designed with increased trace widths to support the current requirements of the subsystem.

## Front PCB Layout

![Front PCB Layout](PCB_Front.png)

**Figure 1:** Front PCB layout.

## Back PCB Layout

![Back PCB Layout](PCB_Back.png)

**Figure 2:** Back PCB layout.

## Design Files

The complete KiCad PCB project is available [here](Individual%20subsystem.zip).

The Gerber and drill manufacturing files are available [here](Duarte203%20Gerber%20and%20Drill.zip).

## Physical PCB

### PCB Before Population

The images below show the front and back of the manufactured PCB before the components were installed and soldered.

![PCB before population - Front](Before%20Front.jpg)

*Figure 3: Front of the manufactured PCB before component installation.*

![PCB before population - Back](Before%20Back.jpg)

*Figure 4: Back of the manufactured PCB before component installation.*

### Final Assembled PCB

The images below show the front and back of the final PCB after the components were installed, soldered, and tested.

![Final assembled PCB - Front](After%20Front.jpg)

*Figure 5: Front of the final assembled PCB.*

![Final assembled PCB - Back](After%20Back.jpg)

*Figure 6: Back of the final assembled PCB.*