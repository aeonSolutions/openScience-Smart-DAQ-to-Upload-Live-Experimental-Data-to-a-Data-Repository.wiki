The ADC of the ESP32 microcontroller is not an exact linear response curve, especially at the ends of its operating range (around 0V and 3.3V). To address this, a lookup table is used to correct non-linearities. 

<p aling="center">
<img src="https://github.com/aeonSolutions/openScienceResearch-Smart-DAQ-Device-able-to-Upload-Live-Experimental-Sensor-Data-to-a-Data-Repo/blob/main/sensor_calibration/input_linearity_for_the_adc.png">
</p>

When setting up an experimental setup is required to generate a lookup table before stating any experimental data measurements. 

<br>

**Things need to know before using a lookup table** [1]

It is recommended to read the [ESP32 Analog to Digital Converter](https://docs.espressif.com/projects/esp-idf/en/latest/api-reference/peripherals/adc.html) before using the lookup table approach for solving the ESP32 linearity issue. According to documentation, ESP32 chips(ESP32-D0WD and ESP32-D0WDQ6) that were manufactured after 1st week of 2018 have been individual measurements and burned with the eFuse Vref value onto the chip. The eFuse Vref can be read using the function call read_efuse_vref(void) which you can find the source code at [esp_adc_cal.c](https://github.com/espressif/esp-idf/blob/f91080637c054fa2b4107192719075d237ecc3ec/components/esp_adc_cal/esp_adc_cal.c#L153).

There is a function [calculate_voltage_linear()](https://github.com/espressif/esp-idf/blob/f91080637c054fa2b4107192719075d237ecc3ec/components/esp_adc_cal/esp_adc_cal.c#L246) in the same library which uses a polynomial formula to correct the linearity.

It is your choice whether you want to implement the polynomial fitting method or the lookup table method to address your ESP32 ADC linearity problem. The usage of a lookup table is faster and more accurate than the polynomial fitting approach.

<br>

**How to generate the lookup table?**

The custom OEM firmware already has the code to generate a value as the reference and feed it into the ADC for calibration. To run calibration, one is required to send the corresponding GBRL command to the smart DAQ. 

The code is based on original work from [Helmut Weber](https://github.com/MacLeod-D/ESP32-ADC) that he first described at [ESP32 discussion forum](https://esp32.com/viewtopic.php?f=19&t=2881&start=30#p47663), but modified with bug-fixed by [Henry Cheung](https://github.com/e-tinkers).

<br>

**References & Sources**
[1] https://github.com/e-tinkers

<br>
<br>
