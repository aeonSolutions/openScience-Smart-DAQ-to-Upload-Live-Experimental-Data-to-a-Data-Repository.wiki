**Navigation** | [AeonLabs Main Index](https://github.com/aeonSolutions/aeonSolutions/blob/main/aeonSolutions-Main-Index.md)  >>  [Open Scientific Research](https://github.com/aeonSolutions/Open-Scientific-Research)  >>  [Real-time validation of Experimental Data Origins: A Swarm of DAQ devices able to Deliver Unique Experimental Data using Blockchain-like Fingerprint ID to a Data Repository](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository) >> [Wiki](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki)  >>   Development Status & Update History

<p align="right">
 <a href="https://github-com.translate.goog/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=en&_x_tr_pto=wapp">Change Language</a> <br>
Last update: 17-08-2024
</p>

### ![](https://github.com/aeonSolutions/AeonLabs-WIFI-BLE-RFID-NFC-Desk-Contacless-Reader-Writer/blob/main/designs/working_green.png) Status

See the hardware specifications on the Index below, to view a specific hardware revision operational status. <br>
Nowadays, I've been coding the firmware for the first public beta stable release.
  
  <p align="center">
    <img src="https://github.com/aeonSolutions/PCB-Prototyping-Catalogue/blob/main/media/testing_phase_alpha.jpg" height="300">
  </p>

#### To-do List
There's a lot of work to be done. To view the to-do list navigate [the following web address](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/ToDo-List).

<br>

### Update History
🟡 **10-2024** <br>
I'm designing the hardware revision "10-2024" for the 16-bit S.D.A.D. . On top of the hardware specifications of the previous revision, this revision features 2x independent 2.4GHz antennas and [Sparkfun's QWIIC connector system](https://www.sparkfun.com/qwiic). See the full hardware specifications [here](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/16‐bit-Smart-DAQ-Hardware-revision-"10‐2024"). 

<br>

**07-2024** <br>
:white_check_mark: I've designed a module with built-in "Unique Fingerprint Identification" UFID using [Espressif Systems](https://www.espressif.com/) ESP32-C3 microcontroller, to expedite and facilitate the design and deployment of smart hardware electronics capable of delivering validated sensor data that can be used for publishing on higher-ranked sci. journals and also for usage in cases of legal dispute. This module is only 26x19mm and it can be soldered into an existing PCB as any other component. It is available all GPIO pins the original ESP32 C3 MCU offers. For more information go to the main page. <br>

<br>

**03-2024** <br>
&nbsp; Hardware revision 03-2024 now has [16-bit](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Smart-DAQ-Specifications) resolution when collecting data measurements. The "fingerprint ID" algorithm now includes the following onboard sensors:
  - DFN-8 AHT20; temperature sensor with a precision of 0.1 C;
  - DFN-8 AHT20 humidity sensor;
  - LGA-14 LSM6DS3 a 6-axis accelerometer and gyroscope;
  - TEMT6000 Luminosity Sensor;
  - SOT 23-3 reference voltage sensor;
  - BMP280 Atmospheric pressure sensor;
  - ENS120 TVOC sensor;

The sensors listed above are utilized to calculate the "Fingerprint ID" for an individual sensor value measurement during an experiment. 
-   :white_check_mark: The 16-bit Smart DAQ is now fully tested and working. 

<br>

**10-2023** <br>
&nbsp; Hardware revision 10-2023 for both [12-Bit](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Smart-DAQ-Specifications) and [16-bit](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Smart-DAQ-Specifications) resolution of data measurements now includes: 
  - A Digital Metal Oxide Multi-Gas Sensor. This enables TrueVOC air quality measurements with multiple outputs e.g. CO2, TVOC and, AQIs in compliance with worldwide [IAQ3](https://en.wikipedia.org/wiki/Indoor_air_quality). This sensor has an independent sensor heater control for highest selectivity (e.g. to ethanol, toluene, acetone, NO2) with background discrimination. Read in full the datasheet [here](https://www.mouser.com/datasheet/2/1081/SC_001224_DS_1_ENS160_Datasheet_Rev_0_95-2258311.pdf). 
  - An absolute barometric pressure sensor with a relative accuracy of ±0.12 hPa. Read in full the datasheet [here](https://cdn-shop.adafruit.com/datasheets/BST-BMP280-DS001-11.pdf)

The data collected from these sensors is now part of the [Unique Fingerprint Identification](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Data-Measurements) when hashing an experimental data record.

-   :white_check_mark: The 12-bit Smart DAQ is now fully tested and working.  <br>


<br>
<br>

