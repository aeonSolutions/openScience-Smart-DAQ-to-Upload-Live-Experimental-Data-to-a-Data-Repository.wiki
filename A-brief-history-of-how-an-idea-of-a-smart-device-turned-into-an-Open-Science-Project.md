**Navigation** | [AeonLabs Main Index](https://github.com/aeonSolutions/aeonSolutions/blob/main/aeonSolutions-Main-Index.md)  >>  [Open Scientific Research](https://github.com/aeonSolutions/Open-Scientific-Research)  >>  [Real-time validation of Experimental Data Origins: A Swarm of DAQ devices able to Deliver Unique Experimental Data using Blockchain-like Fingerprint ID to a Data Repository](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository) >> [Wiki](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki)  >>  A brief history of how an idea of a smart device turned into an Open Science Project

<p align="right">
 <a href="https://github-com.translate.goog/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=en&_x_tr_pto=wapp">Change Language</a> <br>
Last update: 17-07-2024 <br>
<sup> <a href="https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Development-Status-&-Update-History"> Development Status & Update History </a> </sup>
</p>

<div align="justify">

The initial idea for a smart device able to do live data measurements happened during an informal Google Meet meeting, first with [Alexandre S. Vargas](https://www.facebook.com/profile.php?id=100014014782880), next with [Carlos Jesus](https://www.linkedin.com/in/carlos-jesus-b2099b1b7/) on WhatsApp voice and later with [Gihad Mohamad](https://www.linkedin.com/in/gihad-mohamad-73277b46/) and [Liseane Thives](https://www.linkedin.com/in/liseane-thives-39862b3a/) also on Google Meet. All meetings happened over the course of 2020 and 2021, amidst Covid19 and lockdown. During those days we also got the time and opportunity to record an informal podcast about [current trends and technology in the construction industry](https://studio.youtube.com/video/xDHdV8-RLlY/edit) where we talked about concerns and challenges scientific research in civil engineering faces, in particular excesses of automation.
  
 Early concept versions of this smart DAQ were simple component assemblies of ready-to-buy and install modules for the Arduino Nano series. Finally, I decided to put my effort into it and design a new layout PCB from the ground up using the well-known ESP32 microcontroller from [ExpressIF systems](https://www.espressif.com). For the next (almost) 2 years, the PCB design and initial concept went through many changes and revisions before it matured into the current state of development.  March 2023 PCB revision, utilizes a Tensilica XTensa LX7 32bit MCU with the capability to store locally up to 4GB of data. It is capable of LIVE experimental data measurements, storing them with a blockchain-like **unique FingerPrint ID**. Do LIVE dataset uploads to a data repository, in particular into a [dataverse](https://dataverse.org) (compatibility with other open repositories will be added in the future) in a way that has never been seen before. 

Technologies being developed are all based on OPEN guidelines and work methodologies and include, for instance, experimental data redundancy as a form of remote data validation. 

## 🔸 My 2007 Vision 

I can already see students in a laboratory all dressed up and equipped with their tablets and smart device kits, all sending the experimental data to a public data repository while at the same time receiving experimental data from other students.  All inside that tablet cooperating and without the need to get to know each other.

<p align="center">
  <img src="https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/blob/main/Design/man-at-desk-writing-on-ipad-with-stylus-portrait_2000x2000.webp" height=350>
</p> 
</div>