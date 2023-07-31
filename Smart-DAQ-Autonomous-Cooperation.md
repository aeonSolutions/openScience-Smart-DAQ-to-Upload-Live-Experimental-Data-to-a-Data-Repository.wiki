[index](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Validation-of-Experimental-Data-Origins:-A-Swarm-of-DAQ-devices-able-to-Deliver-Unique-Experimental-Data-using-Blockchain‐like-Fingerprint-ID-to-a-Data-Repository)  >>   Smart DAQ Autonomous Cooperation

<br>

(...)

**DAQ Cooperation in the same batch and the same experiment**

DAQ cooperation in the the same experimental setup is presented schematically in the figure 1 below. Each specimen is instrumented and connect to an individual smart data acquisition device. On each sensor data measurement, each individual smart DAQ, requests a new Unique Fingerprint ID (UFID) to all smart DAQs in the same experimental setup. It send the newly generated data record to each and in return receives the corresponding UFID and appends it. The proposed Swarm model has a time dependency associated with this method of performing local data validation and authentication. By requesting a UFID to all DAQs in the same experimental setup, is possible to establish a direct data record relation among all DAQ devices by time proximity and also by global environmental variables proximity from individual onboard sensor measurements (temperature, humidity and luminosity). This way is all experimental data produced during an experiment is automatically linked using a blockchain-like apprach.  


<p align="center">
    <img src="https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/blob/main/media/paper1/Figure%201%20%E2%80%93%20Swarm%20Network%20Architecure%20for%20an%20Experimental%20Setup%20with%205%20Specimens%20in%20one%20Site.png" height="500px">
</p>



Is also possible to set up many Smart DAQs to collaborate together autonomously. For instance, in an experimental setup, with the same batch of specimens to be tested simultaneously, each with its own smart DAQ collecting sensor data, DAQs can be configured to exchange experimental data among each, and do:
synchronization of collected data among each other, for instance, using the same Primary key as a common index for the different databases holding experimental data

Link individual measurements on each individual specimen, together, by sharing individual fingerprint data IDs with each other stored redundantly, and with the same index key across the different local databases.
This blockchain-like logic includes not only the fingerprint ID of the previous data measurement but also all fingerprint IDs generated on all other specimens in the same experimental setup. An example, let's say a researcher has set up 3 specimens for a round of testing, each scheduled sensor data measured, on each of the 3 specimens, will include the sensor data itself with its unique fingerprint ID, and also all fingerprint IDs from the other 2 specimens from the current time-indexed measurement and also from the previous measurement. In total, for this particular example, with only 3 specimens, any sensor data, at any given time, will hold 6 Unique fingerprint IDs on every individual "experimental data block". For the case of a setup with 5 specimens, each sensor data block will hold 10 Unique fingerprint IDs.
This way recording experimental data have advantages over the current experimental data acquisition setup. The ability to upload experimental data in real-time, live, to a remote data repository, and assists remote researcher teams to do experimental data validation with the lowest latency only limited by technology constraints and network bandwidth usage at any given time (Time here is to be perceived in milliseconds). So any data forgery requires direct access when an experiential dataset is being uploaded, and also able to understand it and change it with the intent of changing any data values other than the factually measured and intended for the experimental setup.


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

### Symbols used 

                     ∆     Max({i})- Min({i})
                     θ     node weight 


### References
[6.0] - 
