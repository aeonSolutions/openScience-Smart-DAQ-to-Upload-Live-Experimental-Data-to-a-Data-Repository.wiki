<p align="right">
 <a href="https://github-com.translate.goog/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=en&_x_tr_pto=wapp">Change Language</a> <br>
Last update: 15-11-2023
</p>

Logging of experimental data from connected sensors can happen using two dataset file formats:

- [Comma-separated Values Dataset](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Comma-separated-Values-Dataset-File)
- [SQLite database](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/SqLite-Database)


All sensor data configured for measurements during an experiment is stored on the dataset file. On each new sensor data record creation the smart DAQ automatically appends the following data fields:

- Local Date & Time [1];
- Start Time [1];
- Elapsed Time [1];
- sensor data array [1...n];
- onboard temperature [1];
- onboard humidity [1];
- MCU temperature [1];
- onboard motion vector [x, y, z];
- onboard yaw vector [x, y, z];
- [Unique FingerPrint ID (UFPID)](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Unique-FingerPrint-ID-(UFPID)) [1];
- Unique FingerPrint ID (UFPID) from the previous data record [1];

<br>
<br>
