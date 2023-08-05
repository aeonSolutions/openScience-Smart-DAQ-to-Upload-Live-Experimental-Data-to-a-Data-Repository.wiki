[index](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Validation-of-Experimental-Data-Origins:-A-Swarm-of-DAQ-devices-able-to-Deliver-Unique-Experimental-Data-using-Blockchain‐like-Fingerprint-ID-to-a-Data-Repository)  >> Proposed PCB electronics hardware for Live Data Acquisition

<br>

<div align="justify"> 

[*] Structural smart, carbon fiber-based, composites can be utilized for automation of Structural Health Monitoring and structural self-repair [19][20]. Connected with hardware electronics capable of running more complex tasks beyond the simple ability of automatic sensing and calibration enhance further autonomous sensing ability of this type of structural composite materials.
For this research work, was designed in KiCad and prototyped hardware electronics (figure 4) capable of local edge server computing tasks such as machine learning and artificial intelligence modeling of live data, collected onboard plus live data being relayed over the structural monitoring network. It also has the ability to store data locally and perform autonomous real-time decision-making in regards to structural health & serviceability.
Proposed hardware electronics (figures 4, 5) is powered by Dual Xtensa LX7 Core Processors clocked to a maximum of 240MHz with a maximum of 1Gb of NOR Flash storage and a maximum of 1Gb of PSRAM according to specific structural monitoring needs. 
Network connectivity on the hardware is possible through a CAN V2.0B, a TSSOP-20 MCP2515 IC from Microchip, connected with a 1.0 Mbit high-speed transceiver, a SOP-8 TJA1050 from Philips, fully compatible with ISO 11898, able to operate at low DC voltages. CAN connectivity enables simple installation without requiring changes or downtime on the structural monitoring network. Is a fully decentralized network architecture where multiple devices can be configured to perform server tasks on the network, this is important when considering damage to any electronic components that require replacement, without affecting serviceability of the structure. Hardware electronics also include connectivity using ISM bands available at 2.4GHz with the purpose to enable connection and provide useful data about the structure, to any unknown mobile device passing nearby. 
 
<br>

<p align="center">
  <img src="https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/blob/main/media/image_2023-07-27_154042878.png" width="45%">
  <img src="https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/blob/main/media/image_2023-07-27_154218338.png" width="45%">
  <br>
  Figure 9.1 - Hardware Electronics Prototyped for "live" acquisition of experimental data
</p>

The hardware has cryptographic capabilities, a SOIC-8 ATSHA204A IC from Microchip, to provide secure data communications (SHA-256), and more importantly, to provide unique sensor data measurements to the network in real-time. This is a mandatory component that serves the purpose of delivering a unique hash signature on any individual sensor data measurements made, including from the smart structural composites it connects, while providing information about the relative location of live (time) sensor measurements and also the electronics itself that did the measurements. 
Onboard hardware sensor components include a MEMS sensor, the LSM6DS3 from ST Microelectronics, for 3-axis digital accelerometer and 3-axis digital gyroscope measurements. It has an output data rate (ODR) up to 1.6 kHz and 8 Kbyte FIFO with dynamic allocation of significant data. A CMOS sensor, the SHT3.x from Sensirion, fully calibrated, linearized, and temperature compensated digital measurements with accuracies of ±1.5 % RH for humidity measurements and ±0.2°C for temperature measurements. These sensors allow hardware electronics to do self-compensation and self-calibration on measurements made on any of the smart structural composites connected.
To power this hardware electronics is an 85-220V AC to 5V 1000mA DC rectifier managed by a high-performance primary sensing regulator (PSR) and monolithic switch power controller, the SOP-5 HT2812H from HotChip. This is the main provider of energy to the electronics and also to the CAN BUS Network, set up to operate at ±5V DC. 
Power management on the electronics includes safety fuses, two AC fuses, and one DC fuse for overvoltage and overcurrent protection. For emergency situations, electronics can be powered by any 4.2V DC Lithium Polymer Battery connected to a constant frequency current 5.0V 2000mA DC converter, the SOT23-6 

[*] the text below is from a previous published paper and requires rewriting to avoid "plagiarism" 

<br>

Table 9.1 - [Hardware Specifications](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Hardware-revision-04-2023) of the Smart Data Acquisition Device Prototyped

- QFN 56 Dual Xtensa LX7 Core Processors running up to 240MHz
  -	RISC V ultra-low power co-processor
  - 512Kb RAM (PSRAM max 1 Gb);
  - 16Mb SOIC 8 NOR SPI Flash Memory (max 1Gb);
  - 2.4GHz ISM wireless connectivity;
  - Up to 118 12bit ADC Multiplexed DAQ channels;


- Onboard Storage:
  - 2x SPI Flash WSON-8 Chips for local storage upwards of 4Gbytes. 


- Authentication & Security:
  - SOIC-8 ATSHA204A SHA-256 high-security hardware authentication IC for secure and unique experimental data exchange


- Power management
  - DFN-6 AUR9718/ST1S09 high efficiency step-down 3.3V 1.5A DC converter;
  - CN3065 4.2V Lipo Battery Management System
  - USB-C connection for 5.0V 1.0A power supply from any power charger found on smartphones or tablets.
  - JST SH 2 pin 1.0mm for specific power supply applications (3.3V to 5.0V 1.0A DC)    


- Onboard sensors:
  - DFN-8 AHT20; temperature sensor with a precision of 0.1 C;
  - DFN-8 AHT20 humidity sensor;
  - LGA-14 LSM6DS3 a 6-axis accelerometer and gyroscope;
  - TEMT6000 Luminosity Sensor;
  - SOT 23-3 reference voltage sensor;


- Connectivity
  - 2.4GHz WIFI
  - Bluetooth & BLE
  - USB-C serial communication
  - Serial UART connector


- External connectivity for up to 118 sensors 12 to 16bit with onboard voltage reference analyzer with temperature compensation and automatic ADC calibration:
  -  1x I2C pin terminal connector (4 pin)
  -  1x ADC 12 to 16bit (with oversampling & digitization) digital terminal connector (3 pin)
  -  1x ADC Ohmmeter connection with 12 to 16bit (with oversampling & digitization) with manual scale selection via dip switch
 
- Display
  - 1.69" TFT LCD Display with a resolution of 320x280 px 

- Channel 1 & 2
  - Connector Power: MCU IO ??
  - Voltage Reference: MCU IO ??
  
- Channel 1 ADC: MCU IO ??
  - 3 pins JST SH 1.0mm connector: 3.31V DC , GND, ADC

- Channel 2 I2C: MCU IO 8 (SDA); MCU IO 9 (SCK)
  - 4 pins JST SH 1.0mm connector : SDA, SCK, 3.31V DC, GND

- Power Source
  - Battery Level : MCU IO ??
  - 2x 2-pin battery JST SH 1.0mm connector with a Max input 5.0V DC
  - USB-C connector: standard 5.0V DC USB-C connector, max 1A

<br>


<p align="center">
  <img src="https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/blob/main/media/image_2023-07-27_153114419.png"> <br>
Figure 9.2 – hardware electronics design layout. To the Left: top side of the hardware electronics; to the right: bottom side of the hardware electronics 
</p>

<br>

In summary, this hardware is capable of performing the following computing tasks:
-	connect to all kinds of 3.3V digital sensors;
-	connect to all kinds of sensors compatible with the I2C protocol. (max 118 sensors simultaneously)
-	measure voltage in the range of [0;3.3V]
-	measure electrical resistance [0; 10^6] Ohm
-	do temperature and humidity compensation on all measurements
-	has a voltage reference sensor for improved accuracy on ADC measurements
-	has a motion sensor to know if anyone moved a specimen during an experiment
-	can be powered using 4.2V LiPo batteries


PCB design was made to fit any universal ABS box with dimensions of 54x46mm. On figure 5 the proposed PCB is installed on an OEM IP55 water-resistant universal ABS box.

<br>

# 
<div align="center">

[Swarm Intelligence](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Swarm-Intelligence)  <<  **Proposed PCB electronics hardware for Live Data Acquisition**  >>  [Time Dependency when Automating Data Collection](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Time-Dependency-when-Automating-Data-Collection)
</div>

#

<br>

</div>