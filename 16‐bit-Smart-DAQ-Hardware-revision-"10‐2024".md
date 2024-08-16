**Navigation** | [AeonLabs Main Index](https://github.com/aeonSolutions/aeonSolutions/blob/main/aeonSolutions-Main-Index.md)  >>   [Open Hardware Electronics]()  >>  [Smart DAQ to Upload Live Experimental Data to a Data Repository](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository)  >>  [Wiki](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki)  >> [Smart DAQ Specifications](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Smart-DAQ-Specifications) >>
[16-bit Smart DAQ Hardware Specifications](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/16‐bit-Smart-DAQ-Hardware-Specifications) >> 16-bit Hardware revision 10-2024

<p align="right">
 <a href="https://github-com.translate.goog/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=en&_x_tr_pto=wapp">Change Language</a> <br>
Last update: 11-08-2024
</p>

<p align="center">
 <img src="https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/blob/main/media/revision_10_2024_16bit.jpg" height="300">
 <img src="https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/blob/main/media/revision_10_2024_16bit_lcd.jpg" height="300">
</p>

This page describes all hardware specifications for the 16-bit 10-2024 revision. To go to the 16-bit Smart DAQ repository where the KiCad Files are, click [here](https://github.com/aeonSolutions/PCB-Prototyping-Catalogue/blob/main/Smart%20DAQ/16-bit/readme.md).

- QFN 56 Dual Xtensa LX7 Core Processors running up to 240MHz
  - RISC V ultra-low power co-processor
  - 512Kb RAM
  - 16MB WSON-8 SPI PSRAM

<br>

- Onboard Storage:
  - 16Mb WSON-8 NOR SPI Flash Memory (max 1 Gbit)

<br>

- Authentication & Security:
  - UDFN-8 ATSHA204A SHA-256 high-security hardware authentication IC for secure and unique experimental data exchange

<br>

- Time and Date Management
  - RV-1805-C3 Extreme Low Power Real Time Clock / Calendar Module

<br>

- Power management
  - DFN-6 AUR9718/ST1S09 high efficiency step-down 3.3V 1.5A DC converter;
  - CN3065 4.2V Lipo Battery Management System
  - LFCSP-10 ADP5304 Ultralow Power Step-Down Regulator
  - USB-C connection for 5.0V 1.0A power supply from any power charger for smartphones or tablets.
  - JST SH 2 pin 1.0mm for specific power supply applications (3.3V to 5.0V 1.0A DC)    

<br>

- Onboard sensors for hashing a data record with a Unique Data Fingerprint Identification (U.D.F.ID.)
  - BMP280 Atmospheric Pressure Sensor
  - ENS160 TrueVOC sensor;
  - LFSP-8 AD5683 nano DAC for 16-bit data acquisition;
  - DFN-8 AHT20; temperature sensor with a precision of 0.1 C;
  - DFN-8 AHT20 humidity sensor;
  - LGA-14 LSM6DS3 a 6-axis accelerometer and gyroscope;
  - TEMT6000 Luminosity Sensor;
  - SOT 23-3 reference voltage sensor;
  - Hard reset of all onboard sensors and also all external sensors connected
  - MSOP-10 ADS1115 - Electromagnetic Activity & monitoring of the surrounding environment during an experiment ( V/m and Joules )

<br>

- Connectivity
  - 1x independent 2.4GHz antenna for WIFI
  - 1x independent Bluetooth & BLE antenna 
  - USB-C serial communication
  - Serial UART connector

<br>

- External connectivity for up to 118 sensors using I2C, 1x 16-bit ADC with onboard reference voltage analyzer with temperature compensation and automatic ADC calibration:
  -  1x channel for I2C fully compatible with [Sparkfun QWIIC connector](https://www.sparkfun.com/qwiic) 4-pin / JST SH 1.0mm pitch
  -  1x channel for ADC with 16-bit resolution (plus oversampling & digitization) fully compatible with [Sparkfun QWIIC connector](https://www.sparkfun.com/qwiic) 3-pin / JST SH 1.0mm pitch
  -  onboard Ohmmeter with 16-bit resolution (plus oversampling & digitization) with programmable scale selection via firmware
 
<br>

## Display
  - 1.69" TFT LCD Display with a resolution of 320x280 px 

<br>


ToDo ===================
### Channel 1 & 2
- Connector Power: MCU IO ??
- Voltage Reference: MCU IO ??
  
- Channel 1 ADC: MCU IO ??
  - 3 pins JST SH 1.0mm connector: 3.31V DC , GND, ADC

- Channel 2 I2C: MCU IO 8 (SDA); MCU IO 9 (SCK)
  - 4 pins JST SH 1.0mm connector : SDA, SCK, 3.31V DC, GND

<br>

### Power Source

#### Battery
- Battery Level : MCU IO ??

- 2x 2-pin battery JST SH 1.0mm connector
  - Max input 5.0V DC

#### USB-C connector
standard 5.0V DC USB-C connector, max 1A