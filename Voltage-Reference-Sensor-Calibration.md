### Reference Voltage Sensor

The reference voltage sensor is a sensor that is able to monitor the output voltage on the ADC connector and also on the External Connector for compatible I2C sensors. Is a sensor that requires temperature calibration according to the chart plot below. 

<br>

### Calibration for the Voltage Reference Sensor

The output temperature coefficient, or voltage drift, is a measure of how much the reference voltage (Vref) will vary from its initial value with changes in ambient temperature. The 12Bit Smart DAQ uses a voltage reference from Microchip, the MCP1525 IC, and is able to sense voltage variations of 2.44mV and do temperature compensation according to the voltage-temperature drift curve below. 

<br>

<p align="center">
<img src="https://github.com/aeonSolutions/openScienceResearch-Smart-DAQ-Device-able-to-Upload-Live-Experimental-Sensor-Data-to-a-Data-Repo/blob/main/sensor_calibration/voltage_reference_curve.png" weight="300"><br>
</p>

<br>

The OEM firmware code available [here](https://github.com/aeonSolutions/openScienceResearch-Smart-DAQ-Device-able-to-Upload-Live-Experimental-Sensor-Data-to-a-Data-Repo/tree/main/Firmware%20Code) on GitHub has this curve coded into it. To do temperature compensation uses values from the onboard temperature sensor, located on the LSM3DS6 IC, as input for the above curve to calculate the compensated reference voltage value. Voltage-Temperature drift values can be found in [this excel workbook](https://github.com/aeonSolutions/openScienceResearch-Smart-DAQ-Device-able-to-Upload-Live-Experimental-Sensor-Data-to-a-Data-Repo/blob/main/sensor_calibration/MCP1525%20voltage%20temp%20correction.xlsx) extracted from the [datasheet](http://ww1.microchip.com/downloads/en/devicedoc/21653c.pdf) provided by the manufacturer.