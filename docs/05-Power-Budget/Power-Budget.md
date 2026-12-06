---
title: Power Budget
---

## Overview

A power budget was created for the pressure-pad subsystem to determine the maximum current required by the electrical components. The subsystem uses a Tensility 16-00134 AC/DC wall adapter that provides 9 V DC with a maximum output current of 2 A.

The power budget includes the PIC18F57Q43 microcontroller, MCP6004 operational amplifier, FSR01CE pressure sensor, and indicator LED. The components require an estimated 271.18 mA before the safety margin. A 25% safety margin was included to ensure sufficient current is available for the subsystem, resulting in an estimated worst-case requirement of 338.98 mA.

![Power Budget 1](PowerBudget1.png){style width:"900"}

![Power Budget 2](PowerBudget2.png){style width:"900"}

![Power Budget 3](PowerBudget3.png){style width:"900"}

## Conclusions

The completed power budget shows that the final pressure-pad subsystem requires approximately 338.98 mA under worst-case conditions, including the 25% safety margin. The MC7805CTG 5 V regulator can provide up to 1 A, which is sufficient for the calculated load. The Tensility 16-00134 external power adapter provides 9 V DC at up to 2 A, leaving approximately 1661.02 mA of available current beyond the estimated subsystem requirement. Therefore, the selected power supply and voltage regulator provide sufficient current capacity for the final subsystem.

## Resources

The completed power budget is available as a [PDF document](PowerBudget.pdf) and as a [Microsoft Excel spreadsheet](PowerBudget.xlsx).