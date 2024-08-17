**Navigation** | [AeonLabs Main Index](https://github.com/aeonSolutions/aeonSolutions/blob/main/aeonSolutions-Main-Index.md)  >>  [Open Scientific Research](https://github.com/aeonSolutions/Open-Scientific-Research)  >>  [Real-time validation of Experimental Data Origins: A Swarm of DAQ devices able to Deliver Unique Experimental Data using Blockchain-like Fingerprint ID to a Data Repository](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository) >> [Wiki](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki)  >>  [Setup & Configure SDAD](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Setup-and-Configure-the-Smart-DAQ)  >>   [Do Firmware Download for the First Time](https://github.com/aeonSolutions/openScienceResearch-Smart-DAQ-Device-able-to-Upload-Live-Experimental-Sensor-Data-to-a-Data-Repo/wiki/Download-Firmware-Code-for-the-First-Time)   >>  Download Firmware Code for the First Time

<p align="right">
 <a href="https://github-com.translate.goog/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=en&_x_tr_pto=wapp">Change Language</a> <br>
Last update: 17-08-2024
</p>

To do firmware download, a USB to UART TTL device. There's a purposely designed firmware burner on [this repository](https://github.com/aeonSolutions/AeonLabs-MCU-Burner-USB-to-UART-TTL). This device is able to do firmware download on any MCUs running at 3.0V or 5.0V.
Features voltage selection: 3.0V 250mA/500mA or 5.0V 500mA and automatic reset and automatic boot. It can fit an enclosure with dimensions of 35x35x4 mm. Other devices are available and are compatible with the Smart DAQ.

- [CP2102 Programmer ](https://s.click.aliexpress.com/e/_Dname6B)
- [CH340x Programmer](https://s.click.aliexpress.com/e/_DCwUzgB)

if the reader opts for any of the ones above (or another), make sure the programmer has RTS and DTS lines. Another requirement is the Firmware connector clip. This clip has the dimensions of a SOIC 8.  One can buy one on AliExpress (below) or elsewhere:
 
- [Programmer Testing Clip](https://s.click.aliexpress.com/e/_DkctWzV)

<br>

## How to connect
The most recent hardware revision has a built-in USB-C port, and this means it is not necessary for a USB to UART adapter. One still needs to install the device drivers first! 


#### Hardware revisions below 03-2024
This firmware programmer connects via USB-A to any USB port available on a computer. The connector clip is to be connected to the smart DAQ PCB where is available a 8 PIN: 4 on the top and 4 on the bottom of the PCB. A silkscreen marking indicates the 3V3 Pin. See the clamp pinout below.  

### ICSP UART Clamp pinout

TX &emsp; RX &emsp; GND &emsp; 5V0 &emsp; TOP

 4&nbsp;  &emsp; &nbsp;3&nbsp;  &emsp;  &nbsp;2&nbsp;&nbsp;  &emsp;  &nbsp;&nbsp;&nbsp;&nbsp;1

RST &emsp; DTR &emsp;  - &emsp; 3V3 &emsp; Bottom

 5&nbsp;&nbsp; &emsp;  &nbsp;&nbsp;6&nbsp;&nbsp;  &emsp;  &nbsp;&nbsp;7&nbsp;&nbsp;  &emsp; &nbsp; 8

<br>

**See the video below showing a firmware download with the programmer available [here](https://github.com/aeonSolutions/AeonLabs-MCU-Burner-USB-to-UART-TTL) on GitHub**

<br>

## Firmware Programmer Serial Drivers
In order for the firmware programmer to be detected on Windows, installation of the corresponding chip IC driver. For chip ICs based on the CH340x has been tested on:

- Windows 7/10
- Mac OSX
  - v10.10.5 (Yosemite)
  - v10.11.6 (El Capitan)
  - v10.13.0 (High Sierra)
  - v10.14.5 (Mojave)
- Linux
- Raspbian Stretch (11-13-2018 release) for the Raspberry Pi
- Raspbian Buster (2019-07-10 release) for the Raspberry Pi
- Ubuntu v18.04.2, 64-bit

These operating systems have the CDC drivers pre-installed, which means you shouldn't need to install any extra software. 

- [Windows (EXE)](https://cdn.sparkfun.com/assets/learn_tutorials/8/4/4/CH341SER.EXE) -- Driver executable
- [Windows (ZIP)](https://cdn.sparkfun.com/assets/learn_tutorials/5/9/7/Windows-CH340-Driver.zip) : Driver v3.4 (2016-09-27)
- [Mac (ZIP)](https://cdn.sparkfun.com/assets/learn_tutorials/8/4/4/CH341SER_MAC.ZIP) : Driver v1.5 (2018-07-04)
- [Linux (ZIP)](https://cdn.sparkfun.com/assets/learn_tutorials/8/4/4/CH341SER_LINUX.ZIP) : Driver v1.5 (2018-03-18)

The CH340 is made by WCH. You can find the latest version of their drivers on their [English-translated website](http://www.wch-ic.com/downloads/CH341SER_ZIP.html).

<br>
 
## Compatible Software Studio
The firmware code available can be opened on the following software studios

- Arduino Studio
- Visual Code
- Platform IO
 
There are a plethora of tutorials on Google on how to do firmware downloads for each of the studios above. 

<br>
 
[![Firmware download using a USB to UART TTL Burner](https://res.cloudinary.com/marcomontalbano/image/upload/v1653811888/video_to_markdown/images/youtube--EkAStzBm8CE-c05b58ac6eb4c4700831b2b3070cd403.jpg)](https://www.youtube.com/watch?v=EkAStzBm8CE "First Firmware download of AeonLabs's USB to UART TTL Burner")

<br>

## Q&A Free Discord Server
If you have any questions join the free Discord Server for a quicker response

<div align="center">

[![](https://dcbadge.vercel.app/api/server/hw3j3RwfJf) ](https://discord.gg/hw3j3RwfJf)

</div>

There are useful answers on Stack Exchange about this topic I recommend reading. One is [ESP-WROOM-32 layout USB-UART](https://electronics.stackexchange.com/questions/429812/esp-wroom-32-layout-usb-uart/601827#601827) and [ESP32 with FTDI programmer](https://electronics.stackexchange.com/questions/448187/esp32-with-ftdi-programmer/601761#601761)

<br>

## Fully assembled ready to use Smart DAQ device
Alternatively, and if you do not want to build a PCB by yourself, you can buy here:

<div align="center">

[![](https://github.com/aeonSolutions/PCB-Prototyping-Catalogue/blob/main/media/tindie_sell.png)](https://www.tindie.com/stores/aeonlabs/)

</div>