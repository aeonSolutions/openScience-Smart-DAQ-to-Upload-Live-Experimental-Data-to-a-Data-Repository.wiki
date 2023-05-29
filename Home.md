## A brief history of how an idea of a smart device turned into an Open Science Project

 The initial idea for a smart device able to do live data measurements happened during an informal Google Meet meeting, first with [Alexandre S. Vargas](https://www.facebook.com/profile.php?id=100014014782880), next with [Carlos Jesus](https://www.linkedin.com/in/carlos-jesus-b2099b1b7/) on WhatsApp voice and later with [Gihad Mohamad](https://www.linkedin.com/in/gihad-mohamad-73277b46/) and [Liseane Thives](https://www.linkedin.com/in/liseane-thives-39862b3a/) also on Google meet. All meetings happened over the course of 2020 and 2021, amidst Covid19 and lockdown. During those days we also got the time and opportunity to record an informal podCast about [current trends and technology in the construction industry](https://studio.youtube.com/video/xDHdV8-RLlY/edit) where we talked about concerns and challenges scientific research in civil engineering faces, in particular excesses of automation.
  
 Early concept versions of this smart DAQ were simple component assemblies of ready-to-buy and install modules for the Arduino Nano series. Finally, I decided to put my effort into it and design from the ground up a new layout PCB using the well-known ESP32 microcontroller from [ExpressIF systems](https://www.espressif.com). For the next (almost) 2 years, the PCB design and initial concept went through many changes and revisions before it matured into the current state of development.  March 2023 PCB revision, utilizes a Tensilica XTensa LX7 32bit MCU with the capability to store locally up to 4GB of data. It is capable of LIVE experimental data measurements, storing them with a blockchain-like **unique FingerPrint ID**. Do LIVE dataset uploads to a data repository, in particular into a [dataverse](https://dataverse.org) (compatibility with other open repositories will be added in the future) In such a way never seen before. 

Technologies being developed are all based on OPEN guidelines and work methodologies and include, for instance, experimental data redundancy as a form of remote data validation.  

If you like this open science project, consider contributing by [raising an issue](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/issues), here on GitHub, or [sponsoring](https://github.com/sponsors/aeonSolutions) it with a small donation. If nothing else for a [cup of coffee](https://www.buymeacoffee.com/migueltomas) or a [slice of pizza](https://www.buymeacoffee.com/migueltomas). Thank you.

Below is the index with all the information needed to start and deploy this smart DAQ in any Laboratory and do LIVE experimental research. 

<br>

### ![](https://github.com/aeonSolutions/AeonLabs-WIFI-BLE-RFID-NFC-Desk-Contacless-Reader-Writer/blob/main/designs/working_green.png) Status
  The 12-Bit Smart DAQ is now Fully operational.
  
  <p align="center">
<img src="https://github.com/aeonSolutions/PCB-Prototyping-Catalogue/blob/main/media/testing_phase_alpha.jpg" height="300">

</p>

<br>

## Index of Contents


### Data Measurements 

**Data Measurements Accuracy**

  - [12-Bit Smart DAQ](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Data-Accuracy-for-the-12-bit-Smart-DAQ)
  - 24-Bit Smart DAQ
  - Oversampling and Digitization Sampling Optimizations

<br>

**Data Integrity and Data Authenticity**

  - [High-security Hardware Authentication for Secure and Unique Experimental Data Exchange](https://github.com/aeonSolutions/openScienceResearch-Smart-DAQ-Device-able-to-Upload-Live-Experimental-Sensor-Data-to-a-Data-Repo/wiki/ATSHA204A-SHA-256-high-security-hardware-authentication-IC-for-secure-and-unique-experimental-data-exchange)
  - Automatic geolocation of experimental data origins using the wifi network it connects
  - Remote query of a device's setup at any time from a data repository server
  - [Experimental Data Redundancy](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Experimental-Data-Redundancy)  
      - Experimental Data multiple Signing with multiple unique Fingerprint ID requests to other Smart DAQ devices:
      - from nearby devices on the same research project
      - from nearby devices in the same Laboratory
      - from nearby devices on the same campus
      - from devices located elsewhere (on the internet) and available to do experimental data signing (obtained from a list of devices registered in a public server)
      - Swarm connectivity to other nearby Smart DAQ devices for experimental data redundancy and sharing (IoE - Internet of Everything) 
  - [Unique FingerPrint ID (UFPID)](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Unique-FingerPrint-ID-(UFPID))

<br>

**Experimental Data Logging and Storage**

  - Types of Dataset File Formats available 
     - [Comma-separated Values Dataset](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Comma-separated-Values-Dataset-File)
     - [SQLite database](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/SqLite-Database)
  - [Experimental Data Record](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Experimental-Data-Record)
     - Blockchain-like data storage and exchange of experimental data collected


________________________________________________________________________

<br>

### Smart DAQ Specifications

**12-bit Smart DAQ Device**

  - [Hardware Specifications](https://github.com/aeonSolutions/openScienceResearch-Smart-DAQ-Device-able-to-Upload-Live-Experimental-Sensor-Data-to-a-Data-Repo/wiki/12bit-Smart-DAQ--Hardware-Specifications)
  - [Mode of Operation](https://github.com/aeonSolutions/openScienceResearch-Smart-DAQ-Device-able-to-Upload-Live-Experimental-Sensor-Data-to-a-Data-Repo/wiki/Mode-of-operation-(power-requirements)) (power requirements)

<br>

**24-bit Smart DAQ Device**

  - [Hardware Specifications]() [soon]
  - [Mode of Operation](https://github.com/aeonSolutions/openScienceResearch-Smart-DAQ-Device-able-to-Upload-Live-Experimental-Sensor-Data-to-a-Data-Repo/wiki/Mode-of-operation-(power-requirements)) (power requirements)

<br>

**Onboard Sensors**

  - Temperature & Humidity
    - [AHT20](https://s.click.aliexpress.com/e/_DFjrH2h) [[Datasheet with sensor specs](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwi0rq7Fmaf9AhXihP0HHeq_DosQFnoECBIQAQ&url=https%3A%2F%2Fcdn.sparkfun.com%2Fassets%2Fd%2F2%2Fb%2Fe%2Fd%2FAHT20.pdf&usg=AOvVaw0a1pZnJxq22eNOYSbZq72n)]
    - [SHT30](https://s.click.aliexpress.com/e/_DDNDKHd) [[Datasheet with sensor specs](https://sensirion.com/media/documents/EA647515/61641D0C/Sensirion_Humidity_Sensors_SHT3x_Datasheet_analog.pdf)]
  - Accelerometer & Gyroscope
    - [LSM6DS3](https://s.click.aliexpress.com/e/_DeH0zw7) [[Datasheet with sensor specs](https://content.arduino.cc/assets/st_imu_lsm6ds3_datasheet.pdf)]
    - [Motion Detection Functionalities](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Motion-Detection-Functionalities)
  - Voltage Reference
    - [MCP1525](https://s.click.aliexpress.com/e/_DDJd3pP) [[Datasheet with sensor specs](http://ww1.microchip.com/downloads/en/devicedoc/21653c.pdf)]
  - Luminosity Intensity
    - [TEMT6000](https://s.click.aliexpress.com/e/_DkPegn3) [[Datasheet with sensor specs](https://www.vishay.com/docs/81579/temt6000.pdf)]
  - [Battery Level sensor](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Battery-Level-Sensor)

<br>

**External Sensors**

  - [List of External Sensors this Device is able to Connect](https://github.com/aeonSolutions/openScienceResearch-Smart-DAQ-Device-able-to-Upload-Live-Experimental-Sensor-Data-to-a-Data-Repo/wiki/Types-of-external-sensors-this-devices-is-able-to-connect)

<br>

**Calibration of Measurements**

  - [Input Linearity Curve for the DAC](https://github.com/aeonSolutions/openScienceResearch-Smart-DAQ-Device-able-to-Upload-Live-Experimental-Sensor-Data-to-a-Data-Repo/wiki/Input-Linearity-Curve-for-the-DAC)
  - [Voltage-Temperature Drift curve for the voltage reference sensor](https://github.com/aeonSolutions/openScienceResearch-Smart-DAQ-Device-able-to-Upload-Live-Experimental-Sensor-Data-to-a-Data-Repo/wiki/Voltage-Reference-Sensor-Calibration)
  - [Electrical Resistance Temperature Calibration](https://github.com/aeonSolutions/openScienceResearch-Smart-DAQ-Device-able-to-Upload-Live-Experimental-Sensor-Data-to-a-Data-Repo/wiki/Electrical-Resistance-Temperature-Calibration)
  - [Oversampling-&-Decimation](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Oversampling-&-Decimation)

<br>

________________________________________________________________________

### Setup and Configure the Smart DAQ

**Firmware Code**

  - [Standard OEM Firmware Code](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Standard-OEM-Firmware-code)
  - Custom Firmware Code
  - [Do Firmware Download for the First Time](https://github.com/aeonSolutions/openScienceResearch-Smart-DAQ-Device-able-to-Upload-Live-Experimental-Sensor-Data-to-a-Data-Repo/wiki/Download-Firmware-Code-for-the-First-Time)
  - Do Over the Air (OTA) Firmware Update
  - [1Gbit NAND Flash C++ Library](https://github.com/squaresausage/WinbondW25N) 

<br>

**Setup and Configure the Smart DAQ**

  - [First Time using a Smart DAQ](https://github.com/aeonSolutions/openScienceResearch-Smart-DAQ-Device-able-to-Upload-Live-Experimental-Sensor-Data-to-a-Data-Repo/wiki/First-time-running-the-smart-DAQ)
  - [List of available GBRL $ commands](https://github.com/aeonSolutions/openScienceResearch-Smart-DAQ-Device-able-to-Upload-Live-Experimental-Sensor-Data-to-a-Data-Repo/wiki/GBRL-commands)
  - Smart Device Language 
    - [Language Selection](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Smart-Device-Language)
  - Usage at the Research Laboratory
    - [Android BLE Terminal App](https://play.google.com/store/apps/details?id=com.mightyit.gops.bleterminal)
    - [Apple iPhone BLE Terminal App](https://apps.apple.com/us/app/bluetooth-terminal/id1058693037)
    - [Apple iPad BLE Terminal App](https://apps.apple.com/us/app/ble-terminal-bluetooth-tools/id1511543453)
    - [Configure the Smart device using the BLE Terminal App](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Configure-the-Smart-device-using-the-BLE-Terminal-App)

<br>

**Setup Hardware for LIVE Monitoring**

  - Setup Electrical Resistance Measurements
  - Setup Voltage Difference Measurements
  - Other ADC Measurements Setup
  - I2C Setup for external sensor DAQ
  - board diagnostics serial stream over USB-C, Bluetooth or WIFI connection

<br>

**Setup LIVE Data Upload to a Datavserse Repository**

  - [API Token](https://github.com/aeonSolutions/openScienceResearch-Smart-DAQ-Device-able-to-Upload-Live-Experimental-Sensor-Data-to-a-Data-Repo/wiki/API-Token)
  - [Dataset Persistent Identification](https://github.com/aeonSolutions/openScienceResearch-Smart-DAQ-Device-able-to-Upload-Live-Experimental-Sensor-Data-to-a-Data-Repo/wiki/Dataset-Persistent-Identification)
  - Admin authorizations
  - JSON validation of a new dataset upload
  - Dataset metadata stored on a repository

<br>

**Connect Multiple DAQ devices for the same Experimental Setup / Project**

  - Experimental Data sharing across nearby Connected Devices on the same Experimental Setup / Project

<br>

**Connect DAQ Devices with other Experimental Setups / Other Projects**

  - Configure Data Sharing
  - Manage Connections to other nearby Devices in a Laboratory  

<br>

________________________________________________________________________

### Access Remotely LIVE Experimental Data
  - MS Excel Power Query
  - Jupiter Notebooks
  - Python Code
  
<br>


### Open Science elsewhere

- [Data Repositories](https://github.com/aeonSolutions/openScienceResearch-Smart-DAQ-Device-able-to-Upload-Live-Experimental-Sensor-Data-to-a-Data-Repo/wiki/Open-Science-Data-Repositories)
- [Open Science Networks](https://github.com/aeonSolutions/openScienceResearch-Smart-DAQ-Device-able-to-Upload-Live-Experimental-Sensor-Data-to-a-Data-Repo/wiki/Open-Science-Networks)
- [Open Science Projects Worth Mention](https://github.com/aeonSolutions/openScienceResearch-Smart-DAQ-Device-able-to-Upload-Live-Experimental-Sensor-Data-to-a-Data-Repo/wiki/Open-Science-Projects-Worth-Mention)

<br>
<br>
