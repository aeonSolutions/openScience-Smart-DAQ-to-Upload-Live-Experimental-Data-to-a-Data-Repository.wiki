
### Simple Battery Level sensor

The positive battery terminal is connected to an ADC IO on the microcontroller. The code below allows the calculation of the battery level, in percentage %,  in a simplistic manner.

In my devices I use two 100k resistors:

`
#define R2 100
#define R3 100
`

The output voltage of the resistor divider is calculated as `Vout = (Vin * R3) / (R2 + R3)`.

`
#define VOLTAGE_OUT(Vin) (((Vin) * R3) / (R2 + R3))
`

As a very rough estimation, one can assume a battery voltage of 4.2V as 100% and a voltage of 3.3V as 0%. Converted to millivolts to avoid floating-point calculations.

`
#define VOLTAGE_MAX 4200
#define VOLTAGE_MIN 3300
`

The reference voltage of the ESP32 microprocessor is 1100mV:

`
#define ADC_REFERENCE 1100
`

A value returned from ADC in 12-bit mode will be in the range of 0 to 4095. To determine the voltage on the ADC IO one can use the following formula:

`
#define VOLTAGE_TO_ADC(in) ((ADC_REFERENCE * (in)) / 4096)
`

The minimum and maximum values of battery voltage using a resistor divider are:

`
#define BATTERY_MAX_ADC VOLTAGE_TO_ADC(VOLTAGE_OUT(VOLTAGE_MAX))
#define BATTERY_MIN_ADC VOLTAGE_TO_ADC(VOLTAGE_OUT(VOLTAGE_MIN))
`

Retrieving value from ADC is pretty straightforward and well described in the [official Espressif documentation](https://docs.espressif.com/projects/esp-idf/en/latest/api-reference/peripherals/adc.html). Assume the measured value from ADC IO in the variable called `adc`,  then the battery level calculation is done as follows:

```
int calc_battery_percentage(int adc)
{
    int battery_percentage = 100 * (adc - BATTERY_MIN_ADC) / (BATTERY_MAX_ADC - BATTERY_MIN_ADC);

    if (battery_percentage < 0)
        battery_percentage = 0;
    if (battery_percentage > 100)
        battery_percentage = 100;
    return battery_percentage;
}
```

<br>

### A more accurate Battery Level sensor

A more accurate Battery level sensor can be implemented on the same electronics using [Alberto Iriberri Andrés](https://www.pangodream.es/author/b37u70) (PangoDream) [Library](https://github.com/pangodream/18650CL).
 
<br>
<br>
