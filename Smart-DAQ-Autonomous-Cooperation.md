[index](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Validation-of-Experimental-Data-Origins:-A-Swarm-of-DAQ-devices-able-to-Deliver-Unique-Experimental-Data-using-Blockchain‐like-Fingerprint-ID-to-a-Data-Repository)  >>   Smart DAQ Autonomous Cooperation

<br>

<div align="justify"> 

With the proposed Swarm model is possible to set up many Smart Data Acquisition Devices (SDAD) to collaborate together autonomously and link individual measurements on each individual specimen, together, by sharing individual unique data fingerprint data IDs (UDFID) with each other stored redundantly, across the different local databases.

**DAQ Cooperation in the same batch and the same experiment**

DAQ cooperation in the same experimental setup is presented schematically in the figure 1 above. Each specimen is instrumented and connect to an individual smart data acquisition device. On each sensor data measurement, each individual smart DAQ, requests a new UDFID to all SDAD in the same experimental setup. It sends the newly generated data record to each and in return receives the corresponding UDFID and appends it. 
The proposed Swarm model has a time dependency associated with this method of performing local data validation and authentication. By requesting a UDFID to all SDADs in the same experimental setup, is possible to establish a direct data record relation among all devices by time proximity and also by global environmental variables proximity obtained from individual onboard sensor measurements (temperature, humidity, and luminosity). This way all experimental data produced during an experiment is automatically linked using a blockchain-like approach.

  
<p align="center">
    <img src="https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/blob/main/media/paper1/Figure%201%20%E2%80%93%20Swarm%20Network%20Architecure%20for%20an%20Experimental%20Setup%20with%205%20Specimens%20in%20one%20Site.png" height="500px">
</p>

This blockchain-like logic includes not only the UDFID of the previous data measurement but also all UDFIDs generated on all other specimens in the same experimental setup. An example, let's say a researcher has set up 3 specimens for a round of testing, each scheduled sensor data measured, on each of the 3 specimens, will include the sensor data itself with its unique fingerprint ID, and also all fingerprint IDs from the other 2 specimens generated from the current time-indexed measurement. In total, for this particular example, with only 3 specimens, any sensor data, at any given time, will hold 4 UDFIDs on every individual data record. For the case of a setup with 5 specimens, each data record will hold 6 UDFID.

This way recording experimental data have an advantage over traditional experimental data acquisition setups. The ability to upload experimental data in real-time, to a remote data repository, assists remote researcher teams to do data validation with the lowest latency only limited by technology constraints and network bandwidth usage at any given time. 


**DAQ Cooperation in the same batch and different experiments**

Is also possible to link experimental data blocks collected from the same batch of specimens across different experimental setups:
Setup to start on the same date and time
Setup to start at different dates and times and with the same measurement interval
For such cases, the recording of individual "experimental data blocks" will include a time-dependent index key, linking individual sensor data measurements, and also include all fingerprint IDs for the corresponding index key from each specimen across the different experimental setups. For a better understanding of what is previously said, consider 2 different experiments with the same batch of 5 specimens each. For this particular setup, each sensor data measurement is stored on its individual "data block" with its individual unique fingerprint ID will also include all unique fingerprint IDs from all specimens across the 2 experiments, a total o 10 fingerprint IDs.
This kind of data validation logic, using data redundancy and time-aware experimental data measurements, allows a researcher to present dataset files where sensor data is linked to any and all other experiments previously set up and linked to do data measurements. This increases the trustworthiness of data stored in a public data repository while at the same allows remote researchers to program and automate experimental data linkage. For instance in an Excel workbook or in a Python script.


**DAQ Cooperation with different batches in the same project**

It is also possible to link experimental data blocks collected from different batches of specimens across different experimental setups. In all similar, if not equal, to what was described previously.


**DAQ Cooperation with different research projects**

Finally, this smart DAQ, allows the linkage of individual sensor data measurements across different research projects, whether happening in the same physical laboratory or at different laboratory locations. The same principles previously stated are applied. Individual Smart DAQs are set up and configured to exchange data autonomously, with the purpose of generating, storing, managing, and exchanging unique data fingerprint IDs from the different experimental data sources.


<br>

# 
<div align="center">

[Experimental Data Authenticity and Trustworthiness](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Experimental-Data-Authenticity-and-Trustworthiness)  <<  **Smart DAQ Autonomous Cooperation**  >>  [Swarm Intelligence](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Swarm-Intelligence)
</div>

#

<br>

</div>
