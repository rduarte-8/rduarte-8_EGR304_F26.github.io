# Schematic

## Overview

This schematic shows the final design of the pressure-pad subsystem for the interactive cat toy. The FSR01CE pressure sensor detects applied pressure and produces a variable resistance that is converted into an analog voltage. The MCP6004 operational amplifier conditions the sensor signal before it is sent to the RB1 analog input of the PIC18F57Q43 Curiosity Nano.

The subsystem receives a 9 V DC input and uses the MC7805CTG linear voltage regulator to provide a regulated 5 V supply. The schematic also includes an indicator LED, pushbutton, test points, extra header connections, and a ribbon connector for interfacing with the other subsystems.

![Pressure Pad Subsystem Schematic](Screenshot.png)
{style width:"700" height:"auto"}

**Figure 1:** Pressure pad subsystem schematic.Schematic is here

## Resources

The schematic as a PDF download is available [here](Individual%20subsystem.pdf), and the ZIP folder of the KiCad project is available [here](Individual%20subsystem.zip).