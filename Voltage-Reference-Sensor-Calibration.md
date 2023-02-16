### Reference Voltage Sensor

The reference voltage sensor is a sensor that is able to monitor the output voltage on the ADC connector and also on the External Connector for compatible I2C sensors. The 12bit Smart DAQ utilizes the MCP1525 IC from Microchip, a 2.5V precision voltage reference that uses a combination of an advanced CMOS circuit design and EPROM trimming to provide an initial tolerance of ±1% (max.) and temperature stability of ±50 ppm/°C (max.). In addition to a low quiescent current of 100 µA (max.) at 25°C, this IC offers a clear advantage over the traditional Zener techniques in terms of stability across time and temperature. The output voltage is 2.5V and is specified over the industrial temperature range of -40°C to +85°C.

<br>

### Calibration for the Voltage Reference Sensor

The output temperature coefficient, or voltage drift, is a measure of how much the reference voltage (Vref) will vary from its initial value with changes in ambient temperature. The 12Bit Smart DAQ uses a voltage reference from Microchip, the MCP1525 IC, and is able to sense voltage variations of 2.44mV and do temperature compensation according to the voltage-temperature drift curve below. 

<br>

<p align="center">
<img src="https://github.com/aeonSolutions/openScienceResearch-Smart-DAQ-Device-able-to-Upload-Live-Experimental-Sensor-Data-to-a-Data-Repo/blob/main/sensor_calibration/voltage_reference_curve.png" weight="300"><br>
</p>

<br>

The OEM firmware code available on [this repository](https://github.com/aeonSolutions/openScienceResearch-Smart-DAQ-Device-able-to-Upload-Live-Experimental-Sensor-Data-to-a-Data-Repo/tree/main/Firmware%20Code) has the curve above coded into it. To do temperature compensation uses values from the onboard temperature sensor, located on the LSM3DS6 IC, as input to calculate the compensated reference voltage value. It computes a linear interpolation between the values above and below the temperature sensed. A table with Voltage-Temperature drift values can be found in [this excel workbook](https://github.com/aeonSolutions/openScienceResearch-Smart-DAQ-Device-able-to-Upload-Live-Experimental-Sensor-Data-to-a-Data-Repo/blob/main/sensor_calibration/MCP1525%20voltage%20temp%20correction.xlsx) extracted from the [datasheet](http://ww1.microchip.com/downloads/en/devicedoc/21653c.pdf) provided by the manufacturer.