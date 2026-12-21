# OpenApolloV2
Repository for OpenApollo V2

The OpenApollo Project strives to lower the barrier of entry for beginners into the world of amateur rocketry and aviaton, by supplying an open-sourced platform, which solves the hardest and most intimidating parts of designing a fast, reliable and redundant circuit.

Designing the flight controller of a rocket is often the most intimidating parts of such a project, as it needs to be absolutely foolproof. It requires in-depth knowledge to make a high-speed servo-gyro feedback loop for flight stabilization, implement redundancy and failure handling, and have it be able to work in harsh conditions.

OpenApollo V2 provides a pre-built, open-sourced platform to make one of the most difficult parts of amateur rocketry more tolerable. Designing low-level control is incredibly difficult for beginners, and OpenApollo solves this by doing that for you, while also providing a Raspberry Pi CM5, which communicates directly with the low-level hardware, making it possible to control an entire flight with easy, high-level code written on the CM5 (such as with Python). This separation keeps time-critical control on the microcontroller while allowing complex navigation, and algorithms/ML/MV to run on a powerful Linux computer 

![3D](./Circuit/PCB/3D_render.png)


# **Upgrades**
V2 upgrades the following from V1:
 - Smaller PCB size.
 - Faster sensor feedback loops, due to low-level control.
 - Easier connectivity for optional external sensors.
 - More seperation between high-level and low-level parts, making it easier for beginners.


# **General architecture**
V2 features the following parts:
 - I3G4250DTR Gyroscope (Orientation)
 - H3LIS200DLTR Accelerometer (Acceleration)
 - MS561101BA03-50 Barometer and temperature sensor (Air pressure and temperature)
 - STM32L412KBT6 as the Servo Feedback Controller [SFC]: Communicates with gyroscope and controls servo motors
 - STM32F745VET6 as the Master Peripheral Controller [MPC]: Communicates with GPS, Barometer, Accelerometer, SFC, Raspberry Pi CM5, and operates 4 high-power MOSFET switches
 - STM32G030F6P6 as a Flight Termination Controller [FTC]: Listens for heartbeats (signals) from both STM32s, and the CM5, and can reboot both STMs, or trigger emergency protocols, icnluding controlling 3 MOSFET switches
 - Raspberry Pi CM5 running Linux
 - HC-12 for telemetry (range can be increased greatly with an optimal 1/4th wavelength antenna)


oshwlab: https://oshwlab.com/ttomiz/project_hppayogv


# **Bill of materials**
(Parts can be bought from standard electronics retailers, such as Mouser, Digikey, LCSC, or even Amazon):
|Item name                                       |Qty               |Price (total) (USD)|Item link                                                                                                                                |Notes                                                                                                                                                                                        |
|------------------------------------------------|------------------|-------------------|-----------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|HDR-F-2.54_1x2                                  |4                 |1.2                |https://www.hestore.hu/prod_10032960.html                                                                                                |Just use whatever kind of input you want for these, but here’s one I like. You can even just solder wires to it.                                                                             |
|B2B-PH-K-S                                      |1                 |0.165              |https://www.hestore.hu/prod_10038523.html                                                                                                |                                                                                                                                                                                             |
|10nF C0805 SMD Ceramic capacitor                |1                 |0.6                |https://eu.mouser.com/en/ProductDetail/Vishay-Vitramon/VJ0805Y103JXAPW1BC?qs=%2FO0IClMifaE%2F4A0RnkNsNQ%3D%3D                            |Note for all SMD capacitors and resistors: Just buy a set off amazon. It’s easier, cheaper and good enough (except for the shunt resistors)                                                  |
|100nF C0805 SMD Ceramic capacitor               |24                |2.76               |https://eu.mouser.com/en/ProductDetail/KYOCERA-AVX/KAF21BR71H104JM?qs=Jm2GQyTW%2FbjLJnSOuM%2FLDw%3D%3D                                   |                                                                                                                                                                                             |
|100nF C1206 SMD Ceramic capacitor               |1                 |0.19               |https://eu.mouser.com/en/ProductDetail/KYOCERA-AVX/KAF21BR71H104JM?qs=Jm2GQyTW%2FbjLJnSOuM%2FLDw%3D%3D                                   |This was a mistake during design. You can use a 0805                                                                                                                                         |
|470nF C0805 SMD Ceramic capacitor               |1                 |0.33               |https://eu.mouser.com/en/ProductDetail/TAIYO-YUDEN/HMK212C7474MGHTE?qs=VWNNG7jHlrK5af11H6t9ug%3D%3D                                      |                                                                                                                                                                                             |
|1uF C0805 SMD Ceramic capacitor                 |2                 |1                  |https://eu.mouser.com/en/ProductDetail/KYOCERA-AVX/KAF21KR71E105KL?qs=Jm2GQyTW%2FbjzDmXmrHnoLQ%3D%3D                                     |                                                                                                                                                                                             |
|2.2uF C0805 Low-ESR SMD Ceramic capacitor       |2                 |2.2                |https://eu.mouser.com/en/ProductDetail/TAIYO-YUDEN/MCJCT21GCB7225MTPA1J?qs=tlsG%2FOw5FFibxYyppCjHtg%3D%3D                                |Do use some good quality capacitors for this one                                                                                                                                             |
|10uF C0805 SMD Ceramic capacitor                |5                 |2                  |https://eu.mouser.com/en/ProductDetail/TAIYO-YUDEN/TMK212BBJ106MG8T?qs=DPoM0jnrROXxfR9G6OSxXw%3D%3D                                      |                                                                                                                                                                                             |
|22uF C0805 SMD Ceramic capacitor                |2                 |0.8                |https://eu.mouser.com/en/ProductDetail/Murata-Electronics/GXT21BR61C226ME13L?qs=d0WKAl%252BL4Kb74FO4906dbA%3D%3D                         |                                                                                                                                                                                             |
|10uF 5mm diameter Electrolytic capacitor        |5                 |1.17               |https://www.hestore.hu/prod_10052464.html                                                                                                |                                                                                                                                                                                             |
|47uF 4mm diameter Electrolytic capacitor        |1                 |0.25               |https://www.hestore.hu/prod_10052396.html                                                                                                |                                                                                                                                                                                             |
|100uF 5mm diameter Electrolytic capacitor       |1                 |0.13               |https://www.hestore.hu/prod_10039018.html                                                                                                |                                                                                                                                                                                             |
|22pF RAD0.1 THT ceramic capacitor               |2                 |0.25               |https://www.hestore.hu/prod_10025995.html                                                                                                |                                                                                                                                                                                             |
|1N5819HW-7-F                                    |4                 |1.2                |https://eu.mouser.com/en/ProductDetail/Diodes-Incorporated/1N5819HW-7-F?qs=NQ47qNm99eDyWTEd07miYA%3D%3D                                  |                                                                                                                                                                                             |
|ES3G                                            |2                 |2                  |https://eu.mouser.com/en/ProductDetail/Diotec-Semiconductor/ES3G?qs=OlC7AqGiEDmh7xOVCL7fCA%3D%3D                                         |                                                                                                                                                                                             |
|ZL262-2SG                                       |22                |2.76               |https://www.hestore.hu/prod_10039070.html                                                                                                |Standard GPIO header. Just use what you want,                                                                                                                                                |
|ZL262-4SG                                       |2                 |0.3                |https://www.hestore.hu/prod_10038441.html                                                                                                |You technically only need one of these, I just used this part for its footprint. If you plan to solder the GPS module, you need just one. If you want it to be replacable for testing, get 2.|
|PM254-1-05-W-8.5                                |3                 |0.3                |https://www.hestore.hu/prod_10028056.html                                                                                                |The part here and the one on the website is different, but use the one on the website.You don’t need one for the HC-12                                                                       |
|ZL262-10DG                                      |6                 |1.1                |https://www.hestore.hu/prod_10028059.html                                                                                                |                                                                                                                                                                                             |
|HDR-M-2.54_1x1                                  |1                 |                   |                                                                                                                                         |Can’t really give a link nor price here. You don’t even need a pin here, but you CAN use one if you want. Again, standard 1x GPIO pin                                                        |
|Green 0805 SMD LED                              |1                 |0.6                |https://eu.mouser.com/en/ProductDetail/Kingbright/AP2012MGC?qs=sGAEpiMZZMvVL5Kk7ZYykQxTVQJz%252BUpcTlKW5qap7lo%3D                        |                                                                                                                                                                                             |
|Red 0805 SMD LED                                |1                 |0.27               |https://eu.mouser.com/en/ProductDetail/ams-OSRAM/LSR976-NR-1-0-20-R18?qs=sGAEpiMZZMvVL5Kk7ZYykfR0dfvFIxRB9ESQ17H%252BDTdCJSAvUCTAHw%3D%3D|                                                                                                                                                                                             |
|6x6mm Tactile button (K4-6×6_TH)                |1                 |0.15               |https://www.hestore.hu/prod_10033750.html                                                                                                |                                                                                                                                                                                             |
|AO3400A                                         |3                 |1.5                |https://www.digikey.com/en/products/detail/alpha-omega-semiconductor-inc/AO3400A/1855772?s=N4IgTCBcDaIIIHkDMAWADGuIC6BfIA                |                                                                                                                                                                                             |
|IRL530NPBF                                      |4                 |6                  |https://www.hestore.hu/prod_10029146.html                                                                                                |This MOSFET is supposedly end of life. You can use any logic-level, N-CH MOSFET with a high enough current rating                                                                            |
|IRLL110TRPBF                                    |3                 |3.3                |https://eu.mouser.com/en/ProductDetail/Vishay-Semiconductors/IRLL110TRPBF?qs=I1ZA2VTqfvSAkec28ehGDQ%3D%3D                                |                                                                                                                                                                                             |
|0R 0805 SMD resistor                            |7                 |0.7                |https://eu.mouser.com/en/ProductDetail/Kamaya/RMC20JPTP?qs=sGAEpiMZZMtlubZbdhIBIOD4JJV6RvedL3V209HKy90%3D                                |You can just solder between the pads tbh                                                                                                                                                     |
|47R 0805 SMD resistor                           |10                |1.2                |https://eu.mouser.com/en/ProductDetail/KOA-Speer/RK73B2ATTD470G?qs=sGAEpiMZZMtlubZbdhIBIGXrh%2FtoJxi%252Bw3XYkuqxsjI%3D                  |                                                                                                                                                                                             |
|100R 0805 SMD resistor                          |3                 |0.6                |https://eu.mouser.com/en/ProductDetail/KOA-Speer/RK73H2ALTD1000F?qs=sGAEpiMZZMtlubZbdhIBIACw5nXnbbu%2FQF3zRUeha%2FY%3D                   |                                                                                                                                                                                             |
|220R 0805 SMD resistor                          |8                 |1                  |https://eu.mouser.com/en/ProductDetail/KOA-Speer/RK73B2ATTD221G?qs=sGAEpiMZZMtlubZbdhIBIF3tu7NV9mhCx%252BzS7MR2SWo%3D                    |                                                                                                                                                                                             |
|1K 0805 SMD resistor                            |2                 |0.5                |https://eu.mouser.com/en/ProductDetail/Panasonic-Industry/ERJ-PC6B1001V?qs=sGAEpiMZZMtlubZbdhIBIPXD5i6KoCViJ59cfngur8g%3D                |                                                                                                                                                                                             |
|4.7K 0805 SMD resistor                          |6                 |0.6                |https://eu.mouser.com/en/ProductDetail/Vishay/CRCW08054K70FKEA?qs=sGAEpiMZZMtlubZbdhIBIGv9EycWg%2Fv41oDnZ791nqo%3D                       |                                                                                                                                                                                             |
|10K 0805 SMD resistor                           |14                |4.2                |https://eu.mouser.com/en/ProductDetail/KOA-Speer/RK73H2ARTTD1002D?qs=sGAEpiMZZMtlubZbdhIBIDGqe%252BoPTqWyz7MfXCt8wRw%3D                  |                                                                                                                                                                                             |
|15K 0805 SMD resistor                           |1                 |0.1                |https://eu.mouser.com/en/ProductDetail/YAGEO/RC0805JR-7W15KL?qs=sGAEpiMZZMtlubZbdhIBINhe0vL5TjR%2FTj3wwsH9C3g%3D                         |                                                                                                                                                                                             |
|1M 0805 SMD resistor                            |1                 |0.4                |https://eu.mouser.com/en/ProductDetail/YAGEO/AT0805BRD071ML?qs=sGAEpiMZZMtlubZbdhIBINhe0vL5TjR%2FxgKlN2Xa%2FFU%3D                        |                                                                                                                                                                                             |
|0.1-0.22R 1mm max diameter high-wattage resistor|2                 |1                  |https://www.hestore.hu/prod_10023478.html                                                                                                |Something like this. Use whatever resistance you like, the higher wattage the better, with a maximum lead diameter of 1mm.                                                                   |
|ZL262-3SG                                       |8                 |1.7                |https://www.hestore.hu/prod_10032915.html                                                                                                |                                                                                                                                                                                             |
|HDMI-SMD_HX-HDMI-19PIN                          |1                 |0.8                |https://www.hestore.hu/prod_10030399.html                                                                                                |                                                                                                                                                                                             |
|DS1095-05-LNR0                                  |1                 |0.8                |https://www.hestore.hu/prod_10040772.html                                                                                                |                                                                                                                                                                                             |
|STM32G030F6P6                                   |1                 |2                  |eu.mouser.com/en/ProductDetail/STMicroelectronics/STM32G030F6P6?qs=uwxL4vQweFOQRcVHghCbHA%3D%3D                                          |                                                                                                                                                                                             |
|AP22653W6-7                                     |1                 |0.4                |eu.mouser.com/en/ProductDetail/Diodes-Incorporated/AP22653W6-7?qs=rkhjVJ6%2F3ELFrpB7eThLLg%3D%3D                                         |                                                                                                                                                                                             |
|RT9742SNGV_C3235509                             |1                 |0.4                |eu.mouser.com/en/ProductDetail/Richtek/RT9742SNGV?qs=amGC7iS6iy9IuhGfX55LJA%3D%3D                                                        |                                                                                                                                                                                             |
|STM32F745VET6                                   |1                 |16                 |eu.mouser.com/en/ProductDetail/STMicroelectronics/STM32F745VET6?qs=k5OWtXsTJarZI5ihK9UpUQ%3D%3D                                          |                                                                                                                                                                                             |
|I3G4250DTR_C2970002                             |1                 |9                  |eu.mouser.com/en/ProductDetail/STMicroelectronics/I3G4250DTR?qs=v3MacVxtdDJPIS9io4RmPA%3D%3D                                             |                                                                                                                                                                                             |
|H3LIS200DLTR                                    |1                 |7.5                |eu.mouser.com/en/ProductDetail/STMicroelectronics/H3LIS200DLTR?qs=v3MacVxtdDIi8KjLXp352A%3D%3D                                           |                                                                                                                                                                                             |
|AZ1084CD-3.3TRG1                                |1                 |0.4                |eu.mouser.com/en/ProductDetail/Diodes-Incorporated/AZ1084CD-3.3TRG1?qs=FKu9oBikfSkIi2fxMEvJQA%3D%3D                                      |                                                                                                                                                                                             |
|STM32L412KBT6                                   |1                 |4.1                |eu.mouser.com/en/ProductDetail/STMicroelectronics/STM32L412KBT6?qs=%252BEew9%252B0nqrD6o08jV%2F00TA%3D%3D                                |                                                                                                                                                                                             |
|MS561101BA03-50                                 |1                 |11                 |eu.mouser.com/en/ProductDetail/TE-Connectivity-Measurement-Specialties/MS561101BA03-50?qs=%252BgKeJhng5iV%252BnCz6Qd5iDw%3D%3D           |                                                                                                                                                                                             |
|TYPE-C 16PIN 2MD(073)                           |1                 |0.4                |https://www.hestore.hu/prod_10046970.html                                                                                                |                                                                                                                                                                                             |
|NCP1117ST33T3G                                  |2                 |1.2                |https://eu.mouser.com/en/ProductDetail/onsemi/NCP1117ST33T3G?qs=Gev%252BmEvV0iZb%2FE8ahUDx3w%3D%3D                                       |                                                                                                                                                                                             |
|8MHz                                            |1                 |0.4                |https://eu.mouser.com/en/ProductDetail/IQD/LFXTAL011557B?qs=4dK74SdgGtxtxiSJukljOw%3D%3D                                                 |Can be 16MHz or whatever if you change the software                                                                                                                                          |
|10164227-1001A1RLF                              |2                 |3                  |https://eu.mouser.com/en/ProductDetail/Amphenol-FCI/10164227-1001A1RLF?qs=MyNHzdoqoQIc%2Fqhi8q%2FTOw%3D%3D                               |These are also sold in 4mm height, but then you can’t use the plastic spacers you get with an Rpi CM5 heatsink                                                                               |
|                                                |Total price (USD):|101.925            |                                                                                                                                         |                                                                                                                                                                                             |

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
- **Power**
- 5V: Power the board using either the USB-C connector or the header labeled 5V.
- HV: High-voltage, high-current power bus used for servo motors and the MOSFET switches labeled HV.
- BAT: Battery connector for keeping the RTC (real-time clock) running on the Raspberry Pi CM5 and MPC when the main power is disconnected.
  - Uses a standard 3V coin-cell battery voltage. Do not use batteries with a rated voltage above 3V.
  - The battery can be disconnected during normal operation and only needs to be connected before disconnecting the main power.
- **Connectors and GPIO**
- IO: Headers such as RPIO0 and MPCIO1 provide access to the GPIO pins of their respective components.
- SET: The 2×5 header allows you to connect the following Raspberry Pi CM5 pins to GND. The pins are listed from top to bottom:
  1. OSB_OTG_ID
  2. WL_nDisable
  3. BT_nDisable
  4. nRPIBOOT
  5. PMIC_Enable
- HC: Soldering header for an HC-12 radio module.
- GPS: Soldering header for a u-blox-based GPS module.
- UART / I2C: Headers for connecting external sensors (I2C only) or debugging communication between components.
- **Raspberry Pi CM5**
- PWRB / PWR: The CM5 can be turned on or off using the PWRB button or by briefly connecting the PWR pins together.
- The CM5 automatically turns on when 5V power is connected.
- USB: The CM5's USB connector supports USB 2.0 speeds only.
- **Sensors**
- The gyroscope, accelerometer, and barometer communicate using I2C.
- Each sensor's I2C address can be changed by modifying its corresponding resistors.
- **Servo motors' current measurement**
- SHUNT0 / SHUNT1: These resistors measure servo current consumption in two groups of four servos (2×4).
- This is particularly useful for zeroing servos without limit switches.
- The shunt resistance determines the measurement accuracy and power loss:
  - Higher resistance: More accurate measurements, but more heat and power loss.
  - Lower resistance: Less accurate measurements, but less heat and power loss.
- A resistance between 0.1Ω and 0.25Ω is recommended. Choose the resistor's power rating based on your application.
- **Power Regulation**
- U9_VREG: A high-power (LDO) regulator that converts 5V to 3.3V.
- It powers the MPC, accelerometer, barometer, GPS module, and HC-12 radio module.
- VOUT: The 1×5 header provides access to the regulator's output:
  - Pins 1–2 and 4–5: 3.3V
  - Pin 3: GND
- The regulator supports a maximum current draw of 5A.

  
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
