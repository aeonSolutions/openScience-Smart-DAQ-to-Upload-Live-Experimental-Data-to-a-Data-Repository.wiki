[Home](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki)  >> [Smart DAQ Specifications](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Smart-DAQ-Specifications) >>
[12-bit Smart DAQ Hardware Specifications](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/12bit-Smart-DAQ--Hardware-Specifications) >> Hardware revision 09-2023

<p align="right">
 <a href="https://github-com.translate.goog/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=en&_x_tr_pto=wapp">Change Language</a> <br>
Last update: 15-11-2023
</p>

<p align="center">
 <img src="https://github.com/aeonSolutions/aeonlabs-12bit-Smart-DAQ-Device-unique-data-fingerprint-and-a-1.69-TFT-LCD-45x55-ABS-rev-09-2023/blob/main/media/revision_10_2023_12bit.png" height="300">
 <img src="https://github.com/aeonSolutions/aeonlabs-12bit-Smart-DAQ-Device-unique-data-fingerprint-and-a-1.69-TFT-LCD-45x55-ABS-rev-09-2023/blob/main/media/revision_10_2023_12bit_lcd.png" height="300">
</p>

This page describes all hardware specifications for the 09-2023 revision. To goto to the Smart DAQ repository where the KiCad Files are, click [here]().

- QFN Xtensa LX7 Single Core Processor running up to 160MHz
  - RISC V ultra-low power co-processor
  - 400Kb RAM
  - 4MB PSRAM;
  - wireless connectivity disabled on the hardware;

<br>

- Authentication & Security:
  - SOIC-8 ATSHA204A SHA-256 high-security hardware authentication IC for secure and unique experimental data exchange

<br>

- Power management
  - DFN-6 AUR9718/ST1S09 high efficiency step-down 3.3V 1.5A DC converter;

<br>

- Onboard sensors:
  - BMP280 Atmospheric Pressure Sensor
  - ENS160 TrueVOC sensor;
  - DFN-8 AHT20; temperature sensor with a precision of 0.1 C;
  - DFN-8 AHT20 humidity sensor;
  - LGA-14 LSM6DS3 a 6-axis accelerometer and gyroscope;

<br>

- Connectivity
  - CAN BUS
  - USB-C serial communication, standard 5.0V DC USB-C connector, max 1A
  - Serial UART communication
