[index](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Validation-of-Experimental-Data-Origins:-A-Swarm-of-DAQ-devices-able-to-Deliver-Unique-Experimental-Data-using-Blockchain‐like-Fingerprint-ID-to-a-Data-Repository)  >>  Experimental Data Repositories

<br>

<div align="justify"> 

In 2023, storing experimental data makes more sense by doing it in an individual file rather than a common centralized database server. The advantages of individual files such as Microsoft Excel and [SQLite](https://en.wikipedia.org/wiki/SQLite), over a common database, can be summarized due to the centralized nature of the latter. In a centralized form, is more difficult and more complex to share experimental data contents. It also requires additional software and setup for someone wanting to access it offline. Another advantage over a centralized DB server is the fact individual files can be stored in a censorship-resistant, for instance on the [Interplanetary File System](https://en.wikipedia.org/wiki/InterPlanetary_File_System) (IPFS) Network. Accessing data stored in individual files is simple and easy nowadays. For cases of Big Data records above Excel’s maximum number of allowed data rows, SQLite database files are well-suited and fully compatible with Python or any other programming language with more than enough open-source libraries available on [GitHub](https://www.linkedin.com/post/edit/6972118494293200896/?author=urn%3Ali%3Afs_miniProfile%3AACoAAALtC6EBJ6d6JXhX9Z-GETHmJ7t82HoQ1GY). 

<br>


<div align="center"> 

<p>
Table 1 List of data repositories with an API

Cloud Host | API | Open Source
-- | -- | --
Zonodo | ReST | Yes
OSF | Yes | Yes
Harvard's Dataverse | Yes | Yes
DRYAD | No | No
Mendeley | Yes | No
Data in Brief: | No | No
Scientific Data | No | No

</p>

</div>

<br>

Moreover and adding to this the “Big Data” advantage of bigger datasets when designing an experiment, it is possible to do near real-time uploads to a data repository (see a list of the most known Cloud-based data repositories in Table 1 above). This enables further scientific collaboration and cooperation with less latency to anyone working on the same subject and in any country on the planet. A research team is no longer bound to limitations of proximity, language, or secrecy.

Furthermore, the proposed experimental data collection method, automates many back-office tasks, for instance, tasks of data authentication, data storage, data management, and reduces the need for scheduling synchronization among fellow researchers collaborating. 
A data repository’s API (see Table 1) needs to be capable of real-time synchronization of raw sensor data. For instance, accept:
- an inline string with sensor data and append it to an existing file CSV file on a repository.
- sensor data plus information on where to be added in an Excel document file. For instance, in a specific column/ row.
- sensor data plus information of table and table fields to be added in a SQLite database file.

In summary, the smart data acquisition device (SDAD) presented here enables a researcher the possibility to upload automatically and in near real-time to a data repository, the experimental data being produced on any experiment instrumented with analog or digital sensors connected to this data logger. 


<br>

# 
<div align="center">

[Open Scientific Data](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Open-Scientific-Data)  <<  **Experimental Data Repositories**   >> [Sharing, Notification, and Diffusion of Experimental Data](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Sharing,-Notification,-and-Diffusion-of-Experimental-Data)
</div>

#

<br>

</div>