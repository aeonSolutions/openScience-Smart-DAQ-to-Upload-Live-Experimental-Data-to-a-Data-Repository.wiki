[index](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Validation-of-Experimental-Data-Origins:-A-Swarm-of-DAQ-devices-able-to-Deliver-Unique-Experimental-Data-using-Blockchain‐like-Fingerprint-ID-to-a-Data-Repository)  >>  Experimental Data Repositories

<br>

In 2022, storing experimental data makes more sense doing it in an individual file rather than a common centralized database server. The advantages of individual files, Excel or [SQLite](https://en.wikipedia.org/wiki/SQLite), over a common database can be summarized due to the centralized nature of the latter. In a centralized form, is more difficult and more complex to share experimental data contents. It also requires additional software and setup for someone wanting to access it offline. Another advantage over a centralized DB server is the fact individual files can be stored in a censorship-resistant, for instance on the [Interplanetary File System](https://en.wikipedia.org/wiki/InterPlanetary_File_System) (IPFS) Network. Accessing data stored in individual files is simple and easy nowadays. For cases of Big Data records above Excel’s maximum number of allowed data rows, SQLite database files are well-suited and fully compatible with Python or any other programming language with more than enough open-source libraries available on [GitHub](https://www.linkedin.com/post/edit/6972118494293200896/?author=urn%3Ali%3Afs_miniProfile%3AACoAAALtC6EBJ6d6JXhX9Z-GETHmJ7t82HoQ1GY). 

(…) [write about data repositories]
For instance, [Harvard University](https://www.linkedin.com/post/edit/6972118494293200896/?author=urn%3Ali%3Afs_miniProfile%3AACoAAALtC6EBJ6d6JXhX9Z-GETHmJ7t82HoQ1GY)'s Dataverse
(…)

<br>

<p align="center">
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

<br>

Moreover, and adding to this huge advantage of designing an experiment, is possible to upload live data to such data repositories. This enables scientific collaboration and cooperation with anyone working on the same subject and in any country on the planet. A research team is no longer bound to limitations of proximity, language, or secrecy. Furthermore, the proposed experimental data collection method, automates many back-office tasks, for instance, tasks of data storage and management, and reduces the need for schedule synchronization among fellow researchers collaborating. 
A data repository’s API needs to be capable of real-time synchronization of raw sensor data. For instance, accept:

-	an inline string with sensor data and append it to an existing file CSV file on a repository.
-	sensor data plus information on where to be added in an Excel document file. For instance, in a specific column/ row.
-	sensor data plus information of table and table fields to be added in a SQLite database file.

The smart DAQ device presented here enables a researcher the possibility to upload automatically to a scientific data repository, all experimental data being collected on an experimental setup instrumented with analog or digital sensors. 


<br>

### Symbols used 

                     ∆     Max({i})- Min({i})
                     θ     node weight 


### References
[0] - 
