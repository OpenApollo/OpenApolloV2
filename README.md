# OpenApolloV2
Repository for OpenApollo V2

The OpenApollo Project strives to lower the barrier of entry for beginners into the world of amateur rocketry and aviaton, by supplying an open-sourced platform, which solves the hardest and most intimidating parts of designing a fast, reliable and redundant circuit.

Designing the flight controller of a rocket is often the most intimidating parts of such a project, as it needs to be absolutely foolproof. It requires in-depth knowledge to make a high-speed servo-gyro feedback loop for flight stabilization, implement redundancy and failure handling, and have it be able to work in harsh conditions.

OpenApollo V2 provides a pre-built, open-sourced platform to make one of the most difficult parts of amateur rocketry more tolerable. Designing low-level control is incredibly difficult for beginners, and OpenApollo solves this by doing that for you, while also providing a Raspberry Pi CM5, which communicates directly with the low-level hardware, making it possible to control an entire flight with easy, high-level code written on the CM5. This separation keeps time-critical control on the microcontroller while allowing complex guidance, navigation, telemetry, or complex algorithms/ML/MV to run on a powerful Linux computer 

![3D](./Circuit/PCB/3D_render.png)


# **Upgrades**
V2 upgrades the following from V1:
 - Smaller PCB size
 - Faster sensor feedback loops, due to low-level control
 - Easier connectivity for optional external sensors
 - More seperation between high-level and low-level parts, so beginners have to look into low-level parts as little as possible


# **General architecture**
V2 features the following parts:
 - I3G4250DTR Gyroscope
 - H3LIS200DLTR Accelerometer
 - MS561101BA03-50 Barometer and temperature sensor
 - STM32L412KBT6 as the Servo Feedback Controller [SFC]: Communicates with gyroscope and controls servo motors
 - STM32F745VET6 as the Master Peripheral Controller [MPC]: Communicates with GPS, Barometer, Accelerometer, SFC, Raspberry Pi CM5, and operates 4 high-power MOSFET switches
 - STM32G030F6P6 as a Flight Termination Controller [FTC]: Listens for heartbeats from both STMs, and the CM5, and can reboot both STMs, or trigger emergency protocols, icnluding controlling 3 MOSFET switches
 - Raspberry Pi CM5 running Linux, which can be used for resource-intensive calculations, and to set a flight path or protocols with easy, high-level code
 - HC-12 for telemetry (range can be increased greatly with an optimal 1/4th wavelength antenna)


oshwlab (has not been approved yet, though I'm not sure whether that's even needed):
https://oshwlab.com/ttomiz/project_hppayogv


# **Bill of materials**
(Parts can be bought from standard electronics retailers, such as Mouser, Digikey, LCSC, or even Amazon):

![BOM](./Circuit/BOM/BOM_OpenApolloV2.csv)
--------------------------------------------------------------------------------------------------------------

![Schematic](./Circuit/Schematic/Schematic_OpenApolloV2.svg)
![PCB](./Circuit/PCB/PCB_OpenApolloV2.svg)

# **Special assembly instructions**:
- Soldering the LGA parts is best done with a stencil and hot plate, or at least a stencil and heat gun. Your mileage may vary.

# **Detailed description**
Terminology:
- MPC: Master Peripheral Controller (STM32F745VET6)
- SFC: Servo Feedback Controller (STM32L412KBT6)
- FTC: Flight Termination Controller (STM32G030F6P6)
- RPi CM5: Raspberry Pi Compute Module 5

Basic usage instructions:
- 5V input can be provided from the USB-C or header labeled "5V"
- The header labeled "HV" is a high-voltage and high-current bus for powering servo motors, and MOSFET switches, also labeled with "HV"
- Connectors labeled "IO" (such as "RPIO0", "MPCIO1") are for accessing GPIOs of their respective parts
- The 2x5 GPIO labeled "SET" is for setting (tying to GND) the following on the RPi CM5 (from top to bottom):
   - OSB_OTG_ID
   - WL_nDisable
   - BT_nDisable
   - nRPIBOOT
   - PMIC_Enable
- All 3 sensors using I2C (Gyroscope, Accelerometer, Barometer) can have their addresses changed with their respective resistors
- The RPi CM5's power state can be changed by pressing the button labeled "PWRB" or by shorting the pins labeled "PWR" The RPi CM5 also turns on by default on connecting 5V power
- The LiPo header labeled "BAT" is for powering the RTC of the RPi CM5 and MPC. This can be disconnected during usage, and connected before removing power to keep the RTC running without needing a coin cell holder. **Uses standard 3V coin-cell battery voltage. Do not use battery with a rated voltage above 3V**
- Pins labeled "HC" are for soldering an HC-12 radio module.
- Pins labeled "GPS" are for soldering a U-blox based GPS module
- Pins labeled with "UART" or "I2C" are for connecting external sensors (only applicable to I2C), or for debugging communication issues on a hardware level
- Resistors labeled "SHUNT0" and "SHUNT1" are for measuring the current being used by the servos in 2x4 groups. This is useful for zeroing servos without limit switches. A shunt resistor with a higher resistance will produce more accurate current measurements, but will also waste more power and generate more heat. On the contrary; a shunt resistor with a lower resistance will produce a less accurate current measurement, but will waste less power and generate less heat. It is recommended for the shunt resistor to stay within a range of 0.1R-0.25R. Wattage can be selected for your specific usage.
- The power regulator labeled "U9_VREG" is a high-power LDO (5V --> 3.3V). This powers the MPC, the accelerometer, the barometer, the GPS module, and the HC-12 RF module. 1x5 header labeled "VOUT" can be used to draw power from this regulator's bus. Pins 1-2 and 4-5 are the regulator voltage, while pin 3 is GND. The regulator can handle up to 5A of current draw.
- Pins labeled "MPCHV0" and "MPCHV1" are high-current MOSFET switches (IRL530NPBF) controlled by the MPC. These draw power form the HV line and feature a 3A flyback diode. Pins labeled "MPC5V0" and "MPC5V1" are also high-current MOSFET switches, but powered from the 5V line. These do not use a flyback diode. This naming scheme applies to the FTC as well, except for "MPC" being replaced by "FTC"
- The 2x5 header labeled "LINK0" is for programming the MPC and SFC with an ST-Link V2
- The 1x5 header labaled "LINK1" is for programming the FTC with an ST-Link V2.
- The USB connector of the RPi CM5 is only capable of USB 2.0 communication speeds
- Headers labeled "RST" are for resetting their respective STMs, while headers labeled "BOOT" are for changing the boot mode of their respective STMs


# **Licensing**

## Definitions

a) "OpenApolloV2 repository" refers to the repository containing the files available at https://github.com/OpenApollo/OpenApolloV2.

------


Unless otherwise specified:

All files within the `Circuit/` directory of the OpenApolloV2 repository are licensed under the **CERN Open Hardware Licence Version 2 - Weakly Reciprocal (CERN-OHL-W-2.0)** and are subject to its terms and conditions. The full license can be read [here](./Circuit/LICENSE).

All files within the `Software/` directory of the OpenApolloV2 repository are licensed under the **MIT License (MIT)** and are subject to its terms and conditions. The full license can be read [here](./Software/LICENSE).

Third-party materials, dependencies, and externally sourced files retain their respective licenses and are not automatically covered by the licenses specified above.

Please refer to the respective license texts located within their corresponding directories for the complete terms and conditions.

The current version of this Licensing section was established
on December 20, 2026, at 12:39 PM (CET).
