---
title: Component Selection
---

# Major Component Selection

## Final Major Components

The following table summarizes the major components selected for the final pressure-pad subsystem.

| **Component** | **Selected Part** | **Manufacturer** | **Purpose** |
| --- | --- | --- | --- |
| Pressure Sensor | FSR01CE | Ohmite | Detects applied pressure and provides a resistance change based on the applied force. |
| Operational Amplifier | MCP6004-I/P | Microchip Technology | Conditions the pressure-sensor signal before it is measured by the microcontroller. |
| Microcontroller | PIC18F57Q43 Curiosity Nano | Microchip Technology | Processes the pressure-sensor signal and controls subsystem communication and I/O. |
| 5 V Voltage Regulator | MC7805CTG | onsemi | Regulates the 9 V input supply to the 5 V rail used by the subsystem electronics. |
| DC Barrel Jack | PJ-202A | Same Sky | Provides the physical connection between the external power adapter and PCB. |
| AC/DC Wall Adapter | 16-00134 | Tensility | Supplies 9 V DC power to the subsystem. |

## Pressure Sensor

*Table 1: Pressure Sensor Selection*

| **Solution** | **Pros** | **Cons** |
| --- | --- | --- |
| ![](FSR01CE.png)<br>**Option 1**<br>FSR01CE<br>Ohmite Force Sensing Resistor<br>[DigiKey Product Page](https://www.digikey.com/en/products/detail/ohmite/FSR01CE/9178296) | * Large sensing area<br>* Thin and flexible<br>* Simple voltage-divider circuit<br>* Requires little supporting circuitry<br>* Easy analog interface | * Nonlinear response<br>* Less accurate than precision force sensors<br>* Output varies with force distribution<br>* Requires calibration |
| ![](FSR02CE.png)<br>**Option 2**<br>FSR02CE<br>Ohmite Force Sensing Resistor<br>[DigiKey Product Page](https://www.digikey.com/en/products/detail/ohmite/FSR02CE/9178297) | * Compact size<br>* Thin and flexible<br>* Simple analog interface<br>* Requires few supporting components | * Smaller sensing area<br>* Force must be concentrated over a smaller area<br>* Nonlinear response<br>* Requires calibration |
| ![](FSR03CE.png)<br>**Option 3**<br>FSR03CE<br>Ohmite Force Sensing Resistor<br>[DigiKey Product Page](https://www.digikey.com/en/products/detail/ohmite/FSR03CE/9178298) | * Larger sensing area than FSR02CE<br>* Thin construction<br>* Simple analog interface<br>* Requires few supporting components | * Smaller sensing area than FSR01CE<br>* Nonlinear response<br>* Requires calibration<br>* Output varies with force distribution |

**Choice:** Option 1: FSR01CE

**Rationale:** The FSR01CE was selected because its larger sensing area is better suited for the pressure-pad subsystem. Its resistance-based output can be converted into a voltage using a simple voltage divider and conditioned before being measured by the microcontroller. The subsystem primarily needs to detect changes in applied pressure rather than make precision force measurements, making the FSR01CE a suitable combination of sensing area, simple interfacing, and mechanical integration.

---

## Operational Amplifier

*Table 2: Operational Amplifier Selection*

| **Solution** | **Pros** | **Cons** |
| --- | --- | --- |
| ![](MCP6004-I/P.png)<br>**Option 1**<br>MCP6004-I/P<br>Microchip Technology<br>Quad Operational Amplifier<br>14-PDIP Through-Hole<br>[DigiKey Product Page](https://www.digikey.com/en/products/detail/microchip-technology/MCP6004-I-P/523060) | * Compatible with 5 V rail<br>* Rail-to-rail output<br>* Four amplifier channels<br>* Low power consumption<br>* Through-hole package | * 1 MHz bandwidth<br>* More channels than currently required<br>* Larger 14-pin package<br>* Maximum supply of 6 V |
| ![](MCP6002-I/P.png)<br>**Option 2**<br>MCP6002-I/P<br>Microchip Technology<br>Dual Operational Amplifier<br>8-PDIP Through-Hole<br>[DigiKey Product Page](https://www.digikey.com/en/products/detail/microchip-technology/MCP6002-I-P/500875) | * Compatible with 5 V rail<br>* Rail-to-rail output<br>* Smaller 8-pin package<br>* Low power consumption<br>* Through-hole package | * Only two amplifier channels<br>* Less room for expansion<br>* 1 MHz bandwidth<br>* May require another IC for expansion |
| ![](TLV2464IN.png)<br>**Option 3**<br>TLV2464IN<br>Texas Instruments<br>Quad Operational Amplifier<br>14-PDIP Through-Hole<br>[DigiKey Product Page](https://www.digikey.com/en/products/detail/texas-instruments/TLV2464IN/374297) | * Four amplifier channels<br>* Compatible with 5 V rail<br>* Rail-to-rail output<br>* Higher 6.4 MHz bandwidth<br>* Through-hole package | * More expensive<br>* Higher power consumption<br>* Extra bandwidth is unnecessary<br>* Large 14-pin package |

**Choice:** Option 1: MCP6004-I/P

**Rationale:** The MCP6004-I/P was selected because it provides four operational amplifiers, rail-to-rail output, low power consumption, and direct compatibility with the 5 V power rail. The MCP6002-I/P requires less PCB space but only provides two amplifier channels. The TLV2464IN provides greater bandwidth, but this additional performance is unnecessary for the relatively slow pressure-pad signal. The MCP6004-I/P therefore provides the required performance while also providing additional amplifier channels for future signal-conditioning requirements.

---

## 5 V Voltage Regulator

*Table 3: Voltage Regulator Selection*

| **Solution** | **Pros** | **Cons** |
| --- | --- | --- |
| ![](MC7805CTG.png)<br>**Option 1**<br>MC7805CTG<br>onsemi<br>5 V Linear Voltage Regulator<br>TO-220 Through-Hole<br>[DigiKey Product Page](https://www.digikey.com/en/products/detail/onsemi/MC7805CTG/919333) | * Regulated 5 V output<br>* Through-hole package<br>* High current capability<br>* Simple implementation<br>* Internal protection | * Dissipates excess voltage as heat<br>* Requires input above 5 V<br>* Lower efficiency than switching regulators<br>* May require thermal management |
| ![](UA7805CKCS.png)<br>**Option 2**<br>UA7805CKCS<br>Texas Instruments<br>5 V Linear Voltage Regulator<br>TO-220 Through-Hole<br>[DigiKey Product Page](https://www.digikey.com/en/products/detail/texas-instruments/UA7805CKCS/521612) | * Regulated 5 V output<br>* High current capability<br>* Thermal protection<br>* Current limiting<br>* Through-hole package | * Dissipates excess voltage as heat<br>* Requires input above 5 V<br>* More current capacity than required<br>* Lower efficiency than switching regulators |
| ![](docs/02-Component-Selection/LM2931T-5.0/NOPB.png)<br>**Option 3**<br>LM2931T-5.0/NOPB<br>Texas Instruments<br>5 V Low-Dropout Linear Regulator<br>TO-220 Through-Hole<br>[DigiKey Product Page](https://www.digikey.com/en/products/detail/texas-instruments/LM2931T-5-0-NOPB/28104) | * Regulated 5 V output<br>* Low-dropout design<br>* Through-hole package<br>* Can operate with lower input voltage | * Lower maximum output current<br>* Less current margin<br>* Still dissipates heat<br>* Current capability must be considered |

**Choice:** Option 1: MC7805CTG

**Rationale:** The MC7805CTG was selected because it provides the required regulated 5 V output and sufficient current capacity for the pressure-pad subsystem while maintaining additional current margin. Its through-hole TO-220 package is appropriate for manual PCB assembly. The LM2931 provides lower dropout but has less output-current capability, while the UA7805CKCS provides more current capability than the subsystem requires. The MC7805CTG therefore provides a simple and robust solution when paired with an appropriate external DC supply.

---

## DC Barrel Jack

*Table 4: DC Barrel Jack Selection*

| **Solution** | **Pros** | **Cons** |
| --- | --- | --- |
| ![](PJ-202A.png)<br>**Option 1**<br>PJ-202A<br>Same Sky<br>5.5 mm OD / 2.1 mm ID<br>Through-Hole DC Barrel Jack<br>[DigiKey Product Page](https://www.digikey.com/en/products/detail/same-sky-formerly-cui-devices/PJ-202A/252007) | * Strong through-hole mounting<br>* Common 5.5 mm × 2.1 mm size<br>* Right-angle orientation<br>* High electrical rating<br>* Integrated switching contact | * Uses PCB-edge space<br>* Mechanical force is applied to PCB<br>* Requires compatible plug<br>* No incorrect-voltage protection |
| ![](PJ-102A.png)<br>**Option 2**<br>PJ-102A<br>Same Sky<br>5.5 mm OD / 2.0 mm ID<br>Through-Hole DC Barrel Jack<br>[DigiKey Product Page](https://www.digikey.com/en/products/detail/same-sky-formerly-cui-devices/PJ-102A/275425) | * Strong through-hole mounting<br>* Right-angle orientation<br>* High electrical rating<br>* Integrated switching contact | * 2.0 mm center pin<br>* Requires matching adapter<br>* Uses PCB-edge space<br>* No incorrect-voltage protection |
| ![](PJ-002A.png)<br>**Option 3**<br>PJ-002A<br>Same Sky<br>5.5 mm OD / 2.0 mm ID<br>Through-Hole DC Barrel Jack<br>[DigiKey Product Page](https://www.digikey.com/en/products/detail/same-sky-formerly-cui-devices/PJ-002A/96962) | * Strong through-hole mounting<br>* High electrical rating<br>* Right-angle orientation<br>* Simple integration | * 2.0 mm center pin<br>* Less compatible with common 2.1 mm plugs<br>* Uses PCB-edge space<br>* No incorrect-voltage protection |

**Choice:** Option 1: PJ-202A

**Rationale:** The PJ-202A was selected because its through-hole construction provides a strong mechanical connection to the PCB and its right-angle orientation allows convenient access from the edge of the board. Its 5.5 mm outer diameter and 2.1 mm center-pin configuration provides a practical connection for an external DC power adapter. Its electrical ratings also provide substantial margin over the requirements of the pressure-pad subsystem. Compared with the other two options, the PJ-202A provides the preferred 2.1 mm center-pin connection for the planned external power supply.

---

## AC/DC Wall Adapter

*Table 5: AC/DC Wall Adapter Selection*

| **Solution** | **Pros** | **Cons** |
| --- | --- | --- |
| ![](16-00138.png)<br>**Option 1**<br>16-00138<br>Tensility<br>9 V / 2 A AC/DC Wall Adapter<br>18 W<br>5.5 mm OD / 2.1 mm ID Right-Angle Barrel Plug<br>[DigiKey Product Page](https://www.digikey.com/en/products/detail/tensility/16-00138/10324427) | * 9 V DC output<br>* 2 A current capacity<br>* Matches PJ-202A barrel jack<br>* Center-positive polarity<br>* Right-angle plug<br>* Universal AC input | * More current than required<br>* Right-angle plug may limit placement<br>* Slightly more expensive |
| ![](16-00134.png)<br>**Option 2**<br>16-00134<br>Tensility<br>9 V / 2 A AC/DC Wall Adapter<br>18 W<br>5.5 mm OD / 2.1 mm ID Straight Barrel Plug<br>[DigiKey Product Page](https://www.digikey.com/en/products/detail/tensility/16-00134/10324425) | * 9 V DC output<br>* 2 A current capacity<br>* Matches PJ-202A barrel jack<br>* Center-positive polarity<br>* Straight barrel plug<br>* Universal AC input<br>* Lower cost than Option 1 | * Plug extends farther outward<br>* More current than required<br>* Adds to overall system cost |
| ![](WSU090-2000.png)<br>**Option 3**<br>WSU090-2000<br>Triad Magnetics<br>9 V / 2 A AC/DC Wall Adapter<br>18 W<br>5.5 mm OD / 2.1 mm ID Barrel Plug<br>[DigiKey Product Page](https://www.digikey.com/en/products/detail/triad-magnetics/WSU090-2000/3094951) | * 9 V DC output<br>* 2 A current capacity<br>* Matches PJ-202A barrel jack<br>* Center-positive polarity<br>* Wide AC input range<br>* Longer output cable | * More expensive<br>* No significant electrical advantage<br>* Longer cable may be unnecessary<br>* More current than required |

**Choice:** Option 2: Tensility 16-00134

**Rationale:** The Tensility 16-00134 was selected because it provides the required 9 V DC output and sufficient current for the subsystem. Its 5.5 mm outer diameter and 2.1 mm inner diameter connector directly matches the selected PJ-202A DC barrel jack. The straight barrel plug provides a simple and secure connection to the system. Compared with the other options, the 16-00134 provides the required electrical performance, connector compatibility, availability, and reasonable cost without adding unnecessary power capacity.

## Custom Pinout

## MCC Configuration / Pinout

The PIC18F57Q43 Curiosity Nano was configured using MPLAB Code Configurator (MCC). The table below summarizes the microcontroller pins and peripherals used in the final subsystem configuration.

| **PIC Pin** | **MCC Module** | **Function** | **Direction** | **Purpose** |
| --- | --- | --- | --- | --- |
| RF0 | UART3 | TX3 | Output | UART communication output |
| RC6 | UART1 | TX1 | Output | UART communication output |
| RB1 | ADCC | ANx | Input | Reads the analog pressure-sensor signal |
| RA1 | Pins | GPIO | Input | Reads the push-button input |
| RA0 | Pins | GPIO | Output | Controls the subsystem LED |
