[Index](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki)  >>  ToDo List
<p align="right">
 <a href="https://github-com.translate.goog/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=en&_x_tr_pto=wapp">Change Language</a> <br>
Last update: 22-12-2023
</p>

**Smart DAQ Firmware:**
  - Remote real-time visualization of the task logs a S.D.A.D. is outputting
     - upload the logs to a data repository in a SQLite format
     - View each S.D.A.D. logs in a LIVE stream

  - Calc MD5 hash of the dataset file to compare with json result on upload 
  - ✓ ~~OTA firmware update~~
  - Remove the lock on a dataset (by an admin)
  - ✓ ~~Validate Json received on a new dataset upload~~
  - ✓ ~~Load dataset repository metadata~~
  - ✓ ~~Output board startup diagnostics serial stream to a Bluetooth or WIFI data stream~~
  - ✓ ~~accept GBRL like setup and config $ commands.~~
  - SQLite database to store measured experimental data and upload to a dataverse repository
  - Swarm connectivity to other nearby Smart DAQ devices for experimental data redundancy and sharing (IoE - Internet of Everything). 
  - ✓ ~~Blockchain-like data storage and exchange of experimental data collected~~
  - Experimental Data multiple Signing with multiple unique Fingerprint ID requests to other Smart DAQ devices:
    - from nearby devices on the same research project
    - from nearby devices in the same Laboratory
    - from nearby devices on the same campus
    - from devices located elsewhere (on the internet) and available to do experimental data signing (obtained from a list of devices registered in a public server) 
  - ✓ ~~Automatic geolocation of experimental data origins using the wifi network it connects~~
  - Allow remote query of a device's setup, for instance, sensor calibration,  at any time of the day (and night) from the data repository server
  - ✓ ~~Motion Detection of unauthorized handling of a specimen during an ongoing experiment~~
  - ✓ ~~Smart Device Language Pack Downloader and Language Selection~~
  - ✓ ~~Github Certificate of Authority (CA) Updater~~
  - ✓ ~~Dataverse Certificate of Authority (CA) Updater~~
  - Implement other cypher algorithms different of the current SHA256. For instance AES, DES, etc ...
  -  [issue 9687: Register a smart data acquisition device / dataLogger to a dataverse when starting a laboratory experiment](https://github.com/IQSS/dataverse/issues/9687)

<br>

**I.Q.S.S. dataverse.org**

- [issue 9687: Register a smart data acquisition device / dataLogger to a dataverse when starting a laboratory experiment](https://github.com/IQSS/dataverse/issues/9687)
- [issue 8956: DAQ smart devices: API to automate publishing of live data collected on my research experiments ](https://github.com/IQSS/dataverse/issues/8956)

<br>

**[4D Science Project - beyond static research communications](https://github.com/aeonSolutions/Aeonlabs-4D-Science-Project---beyond-static-research-communications/tree/main)**

The main idea foe this project is to develop a work environment using Unreal Engine 5.x where is possible to work experimental data beyond a 2D spread sheet , in particular  time dependent experimental data that requires motion graphics and animated chart plots. 

**Smart DAQ setup and configuration**
- Multi-environment smart DAQ manager coded in QT6 (Android, Windows, Linux,...)  for setup and configuration of individual smart DAQ devices to each specimen or sample (using RFID NFC technologies).
- Ability to define a policy of experimental expected/ possible warnings on measured results (when in autonomous mode). 


**Experimental Data Media Manager**
- Multi environment experimental files media manager coded in QT6 (Android, Windows, Linux,...) able to upload an Edit metadata of photos and video files to a dataverse repository.

<br>
