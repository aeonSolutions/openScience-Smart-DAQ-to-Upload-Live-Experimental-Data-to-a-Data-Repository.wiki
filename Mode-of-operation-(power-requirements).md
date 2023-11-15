<p align="right">
 <a href="https://github-com.translate.goog/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=en&_x_tr_pto=wapp">Change Language</a> <br>
Last update: 15-11-2023
</p>

### Powering the Smart DAQ
_______________________________________________________________________________

The smart DAQ can be powered on three ports:
- USB-C port with 5V 1000mA DC
- JST SH 1.0 mm 2-pin connector with 5V 1000mA DC input
- JST SH 1.0 mm 3-pin connector for a 4.2V LiPo Battery 

<br>

### Onboard LEDs
_______________________________________________________________________________

The smart DAQ has onboard 2 LEDs. One for the battery management system (BMS) and the other for the microprocessor modes of operation. 

<br>

<p align="center">
<img src="https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/blob/main/Design/onboard_LED_schematic.jpg" height="450">
</p>

<br>

#### Battery Status LED

The battery status LED is ON when connected using the USB-C port and:
- no battery is present;
- battery is present and is fully charged;

This means the LED is OFF when the device is being powered from the USB-C port, a LiPo battery is connected, and charging (not full).

<br>

#### Microprocessor RGB LED

The RGB LED is a 3 in 1 kind of LED to display microprocessor modes of operation information in a visual manner:

- The blue color LED is for connectivity-related modes of operation (WIFI/ Bluetooth/ BLE);
- The green color LED is for indicating successful modes of operation;
- The RED color LED is for indicating failure modes of operation or busy states mode of operation;



<br>
<br> 