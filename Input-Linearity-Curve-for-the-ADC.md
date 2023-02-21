The ADC of the ESP32 microcontroller is not an exact linear response curve, especially at the ends of its operating range (around 0V and 3.3V). To address this, a lookup table is used to correct non-linearities. 

<p aling="center">
<img src="https://github.com/aeonSolutions/openScienceResearch-Smart-DAQ-Device-able-to-Upload-Live-Experimental-Sensor-Data-to-a-Data-Repo/blob/main/sensor_calibration/input_linearity_for_the_adc.png">
</p>

When setting up an experimental setup is required to generate a lookup table before stating any experimental data measurements. 
