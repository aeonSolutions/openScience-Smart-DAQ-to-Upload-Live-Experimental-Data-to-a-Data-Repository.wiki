[index](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Validation-of-Experimental-Data-Origins:-A-Swarm-of-DAQ-devices-able-to-Deliver-Unique-Experimental-Data-using-Blockchain‐like-Fingerprint-ID-to-a-Data-Repository)  >>   Experimental Data Authenticity and Trustworthiness

<br>

<div align="justify"> 

The progress in technology has allowed the creation of large and complex datasets. However, many researchers lack the necessary expertise and resources to properly analyze, interpret, and store the data properly. Furthermore, more needs to be done on defining uniform procedures for newer technological solutions and methodologies, which can result in inconsistencies that can affect the ability to accurately reproduce an experiment and its data.
One possible way to improve the trustworthiness of experimental data collected from local sensors is to use redundant datasets. Each smart DAQ connected in a swarm-like manner will hold in real-time a copy of all other datasets on all devices it connects. Updated and verified on each new data measurement made and replicated across the swarm. This way, in case of external interference, it is possible to identify if is one of continuous nature or instead, it happened intermittently during the experimental campaign, by identifying mismatched data values between the current dataset and older datasets previously received from all other devices. Each smart DAQ has the task of comparing previous existing datasets from another device with newer ones received from the same device. While at the same time verifying changes on the experimental data blockchain hashes.

Another way to improve the trustworthiness of the experimental data collected is by uploading to the data repository all copies of a dataset including the one where data was collected from all smart DAQ devices connected. In this case, the data repository needs to verify incoming datasets by comparing previous and existing ones in the data repository with the newer just arrived. The data repository must be able to do verification of changes on the experimental data blockchain hashes among all dataset files previously downloaded and notify back to a smart DAQ when a mismatch is found.
Finally, is also possible to implement MD5 checksum, or other authenticity file verification algorithm, to each dataset file saved over time during an ongoing experiment. This allows the linkage of the previous dataset file to the next, in all similar to a blockchain, meaning any attempts to change a dataset are easily identified when performing experimental data validation tasks.

The proposed SDAD has onboard a cryptographic integrated circuit, the ATSHA204. This IC utilizes an SHA-256 Hash Algorithm and has a Unique 72-bit Serial Number that is utilized for the identification of the smart device on an experimental setup, and later when performing experimental data origins validation tasks. This is necessary so any sensor data measurements made with this smart DAQ can be traced back to its origins in the laboratory where experimental testing was made, combined with a Unique 72-bit Serial Number. This kind of experimental data validation is unique to each experimental data measurement made and uploaded to any data repository. 


## Universal Numerical Fingerprint 
The Universal Numeric Fingerprints (UNF’s) is an algorithmic tool used to verify that a data matrix or related digital object that is produced in one software environment and/or format has been correctly interpreted when moved to a different environment and/or format. 

<p align="center">
  <img src="https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/blob/main/media/paper1/algorithm%201.png" height="450px">
</p>


This algorithm is described in detail in the work by Micah Altman “A Fingerprint Method for Verification of Scientific Data”[13] and summarized on Algorithm 1.


<p align="center">
  <img src="https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/blob/main/media/paper1/example%201.png" height="200px">
</p>

To calculate the UNF of a vector is required to terminate each character string ,VCSi, with a POSIX end-of-line character ,\n, and a null byte \000. A missing value is represented with 3 null bytes \000\000\000. Next concatenate, Ve, all the individual character strings, VCSi, and compute the SHA256 hash of the combined string truncated to 128. Encode the resulting string in base64, for readability. Prepend the encoded hash string with the signature header UNF:6: , where 6 indicates the current version of the algorithm in use (see [www.dataverse.org](http://www.dataverse.org/)). Below is an example for a more visual comprehension of the procedure for a numeric vector {1.23456789, <MISSING VALUE>, 0} and a default normalization of N=7:


<p align="center">
  <img src="https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/blob/main/media/paper1/example%202.png" height="250px">
</p>
  

An exception to the “leading non-zero digit” rule exit for representation of zero values as follows:
-	+0.e+ for positive zero
-	-0.e+ for negative zero.

If an element is an IEEE 754, non-finite, special floating-point value, represent it as the signed, lowercase, IEEE minimal printable equivalent, that is, +inf, -inf, or +nan. No attempt is made to differentiate between various types of NaNs allowed under IEEE 754.

Encode each character string with Unicode UTF-8 bit encoding. Truncate each string to X characters; the default value of X is 128. No further normalization is performed.

Should be treated as numeric vectors of 0 s and 1 s.


Convert calendar dates to a character string of the form YYYY-MM-DD, zero padded. Partial dates in the form YYYY or YYYY-MM are permitted

Time representation is based on an ISO 8601 format hh:mm:ss.fffff. hh, mm and ss are 2 digit, zero-padded numbers. fffff represents fractions of a second, it must contain no trailing (non-significant) zeroes, and must be omitted altogether the value is zero

Format elements that comprise a combined date and time by concatenating the (full) date representation, a single letter “T”, and the time representation. Partial date representations are prohibited in combined date and time values.

Represent intervals by using two date-time values, each formatted as defined previously, and separated by a slash (“/”).

## Unique Fingerprint Identification
Dataverse's UNF is a step forward in the verification of scientific data, however, an additional requirement is needed for data measurements themselves can be traced back to its origin.  In particular, the physical location where measurements are collected and transformed into an experimental data record.

The proposed Unique Fingerprint Identification (UFPID) utilizes Micah Altman [13] algorithm with specific data values that are unique to the specimen being tested.  Each SDAD has two static serial numbers, that can only change with the replacement of hardware components, this means regardless of the firmware code installed and running the proposed specific values appended to a UNF those signature values do not change. The OEM firmware code proposed here on this work includes, in the generation of the UFPID, sensor data values about the conditions of measurements made. To the sensor data measurements collected at any given point in time, during an experiment, are also added two environmental data values, characteristic of the environment where the experiment is running: the onboard temperature and onboard humidity. A value for motion and yaw with the purpose of motion detection of the specimen itself. Finally, the proposed firmware has the capability to include geo-location data obtained from IP Geo tracing from the internet. The Latitude, Longitude, and also the time of request. This is a configurable and optional data value part of the UFPID when disabled is represented with 3 null bytes \000\000\000.

The proposed changes to Micah Altman [13] UNF algorithm are on the data vector to be normalized to add and include the following data values:
-	local date & time [1];
-	sensor data array [1...n];
-	onboard temperature [1];
-	onboard humidity [1];
-	onboard motion vector [x, y, z];
-	onboard yaw vector [x, y, z];
-	Geo-location data (external IP address and geo-location coordinate resolution from an external public website)

This additional data string added to the data vector holding a single experimental data record is then used to generate a UNF enables linkage to a specific SDAD by adding specific environmental time-dependent sensor data, varying over time during an experiment, reducing even further the possibility of data forgery. Furthermore, it is included information about the motion/displacement of the SDAD itself, which can be utilized for verification of unwanted handling when the experiment is left unattended in a laboratory.


<br>

# 
<div align="center">

[Open Scientific Data](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Open-Scientific-Data)  <<  **Experimental Data Authenticity and Trustworthiness**  >>   [Swarm Intelligence](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Swarm-Intelligence)
</div>

#

<br>

</div>
