The Smart DAQ has onboard a cryptographic integrated circuit, the ATSHA204. This IC utilizes an SHA-256 Hash Algorithm and has a Unique 72-bit Serial Number that is utilized for the identification of the smart device on an experimental setup, and later when performing experimental data origins validation tasks. 

This is necessary so any sensor data measurements made with this smart DAQ can be traced back to its origins in the laboratory where experimental testing was made, combined with a Unique 72-bit Serial Number. This kind of experimental data validation is unique to each experimental data measurement made and uploaded to any data repository, for instance, a [dataverse](http://www.dataverse.otg/). See [here](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/ATSHA204A-SHA-256-high-security-hardware-authentication-IC-for-secure-and-unique-experimental-data-exchange) for more detailed information about this IC.  

The Unique FingerPrint ID (UFPID) hash string is generated using the following data:

- Local Date & Time [1];
- Start Time [1];
- Elapsed Time [1];
- sensor data array [1...n];
- onboard temperature [1];
- onboard humidity [1];
- MCU temperature [1];
- onboard motion vector [x, y, z];
- onboard yaw vector [x, y, z];


<br>
<br>