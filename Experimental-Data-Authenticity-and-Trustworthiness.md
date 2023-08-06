[index](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Validation-of-Experimental-Data-Origins:-A-Swarm-of-DAQ-devices-able-to-Deliver-Unique-Experimental-Data-using-Blockchain‐like-Fingerprint-ID-to-a-Data-Repository)  >>   Experimental Data Authenticity and Trustworthiness

<br>

<div align="justify"> 

The progress in technology has allowed the creation of large and complex datasets. However, many researchers lack the necessary expertise and resources to properly analyze, interpret, and store the data properly. Furthermore, more needs to be done on defining uniform procedures for newer technological solutions and methodologies, which can result in inconsistencies that can affect the ability to accurately reproduce an experiment and its data.
One possible way to improve the trustworthiness of experimental data collected from local sensors is to use redundant datasets. Each smart DAQ connected in a swarm-like manner will hold in real-time a copy of all other datasets on all devices it connects. Updated and verified on each new data measurement made and replicated across the swarm. This way, in case of external interference, it is possible to identify if is one of continuous nature or instead, it happened intermittently during the experimental campaign, by identifying mismatched data values between the current dataset and older datasets previously received from all other devices. Each smart DAQ has the task of comparing previous existing datasets from another device with newer ones received from the same device. While at the same time verifying changes on the experimental data blockchain hashes.

Another way to improve the trustworthiness of the experimental data collected is by uploading to the data repository all copies of a dataset including the one where data was collected from all smart DAQ devices connected. In this case, the data repository needs to verify incoming datasets by comparing previous and existing ones in the data repository with the newer just arrived. The data repository must be able to do verification of changes on the experimental data blockchain hashes among all dataset files previously downloaded and notify back to a smart DAQ when a mismatch is found.
Finally, is also possible to implement MD5 checksum, or other authenticity file verification algorithm, to each dataset file saved over time during an ongoing experiment. This allows the linkage of the previous dataset file to the next, in all similar to a blockchain, meaning any attempts to change a dataset are easily identified when performing experimental data validation tasks.

The proposed SDAD has onboard a cryptographic integrated circuit, the ATSHA204. This IC utilizes an SHA-256 Hash Algorithm and has a Unique 72-bit Serial Number that is utilized for the identification of the smart device on an experimental setup, and later when performing experimental data origins validation tasks. This is necessary so any sensor data measurements made with this smart DAQ can be traced back to its origins in the laboratory where experimental testing was made, combined with a Unique 72-bit Serial Number. This kind of experimental data validation is unique to each experimental data measurement made and uploaded to any data repository. 


**Universal Numerical Fingerprint**
 
The Universal Numerical Fingerprint (UNF) is a unique signature of the semantic content of a digital object. It is not simply a checksum of a binary data file. Instead, the UNF algorithm approximates and normalizes the data stored within. A cryptographic hash of that normalized (or canonicalized) representation is then computed. The signature is thus independent of the storage format. E.g., the same data object stored in, say, SPSS and Stata, will have the same UNF.

UNF version 5, on which current version 6 is based, was originally described in Dr. Micah Altman’s paper “A Fingerprint Method for Verification of Scientific Data”, Springer Verlag, 2008. The reader is encouraged to consult it for an explanation of the theory behind UNF.

More detailed information can be found on the dataverse.org website here.

An artificial” list of sample UNFs of various data types is provided with the source of the UNF v6 Java implementation.


**Custom Implementation of a UNF**

Dataverse's UNF is a step forward in the Verification of Scientific Data, however, additional verification is required for the data measurements themselves. In particular, the actual data origins from a specific Data Acquisition Device where measurements are collected and transformed into an experimental data record.

The Unique FingerPrint ID (UFPID) hash string generated on the proposed Smart DAQ utilizes the following data:

-	Local Date & Time [1];
-	Start Time [1];
-	Elapsed Time [1];
-	sensor data array [1...n];
-	onboard temperature [1];
-	onboard humidity [1];
-	MCU temperature [1];
-	onboard motion vector [x, y, z];
-	onboard yaw vector [x, y, z];
-	Geo-location data (external IP address and geo-location coordinate resolution from an external public website)

To the sensor data measurements collected at any given point in time, during an experiment, are also added:

-	two environment data values, characteristic of the environment where the experiment is running. The onboard Temperature and Onboard Humidity;
-	Geo Location data obtained from IP Geo tracing from the internet. The Latitude, Longitude, and also the time of request for Geo-Location data;
-	The Unique 72-bit Serial Number of the smart DAQ itself;
-	an onboard motion vector [x, y, z]; 
-	and an onboard yaw vector [x, y, z];

This additional data string added to the experimental data hashed to generate a UNF enables linkage to the smart DAQ device with the experimental data record by adding specific environmental time-dependent data, varying over time during an experiment, reducing even further the possibility of data forgery. Furthermore, it is included information about the motion/displacement of the smart DAQ itself, which can be utilized for verification of unwanted handling when the experiment is left unattended in a laboratory.


<br>

# 
<div align="center">

[Open Scientific Data](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Open-Scientific-Data)  <<  **Experimental Data Authenticity and Trustworthiness**  >>   [Swarm Intelligence](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Swarm-Intelligence)
</div>

#

<br>

</div>
