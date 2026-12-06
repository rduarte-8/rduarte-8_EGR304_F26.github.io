---
title: Hardware V2.0
---

# Hardware V2.0

## Overview

The final pressure-pad subsystem successfully performs its required functions, but several improvements could be made in a second hardware version. These changes would focus on simplifying the PCB, improving reliability, and making the subsystem easier to assemble and test.

## Proposed Improvements

### Smaller PCB Layout

A second version could reduce the overall PCB size by placing components closer together and removing unused board space. A smaller PCB would require less material and make the subsystem easier to integrate into the final project.

### Improved Component Placement

The locations of the connectors, test points, pushbutton, and LED could be improved to make them easier to access. Components could also be arranged to shorten traces and make the board easier to assemble and troubleshoot.

### Improved Power Supply Design

The current design uses an MC7805CTG linear regulator to convert the 9 V input to 5 V. A future version could use a more efficient voltage regulator to reduce the amount of power dissipated as heat.

### Improved Sensor Connection

The pressure-sensor connection could be improved by using a more secure connector instead of relying on a basic connection to the PCB. This would make sensor replacement easier and reduce the chance of a loose connection.

### Simplified Final Design

During development, the subsystem included additional hardware for motor control that was later removed from the final design. A second PCB revision could be designed entirely around the final pressure-sensor requirements from the beginning. This would allow the PCB layout and component placement to be optimized specifically for the final subsystem.

## Conclusion

A second hardware revision would maintain the same pressure-sensing functionality while making the subsystem smaller, simpler, more efficient, and easier to assemble and maintain. The experience gained from designing, assembling, and testing the first PCB would be used to improve the overall layout and reliability of the next version.