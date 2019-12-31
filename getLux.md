# getLux  
this is a blocking function to read the brightness value from the sensor.  
```C++
float getLux();
```
--------
### result ```float``` ###
The brightness as value calculated as Lux.  
Depending at the settings from [Quality](./setQuality) and [MTreg](./setMtreg) you can get values between 0.11 Lux and 121.557 Lux. With [two](./adjust-MTreg) [hacks](./timing-at-saturation) you even can extend the range to more than 700.000 Lux!

If you only need the relative brightness without changing the quality or MTreg, this is a handy value.
You can calculate the Lux from this value with
```C++
float calcLux(int raw);
float calcLux(int raw, Quality quality, int MTreg);
```
-----

### Hints:
To use this function, a measurement must be started before. [startMeasure()](./startMeasure)  
With this function you can **not** initate a measurement.
If you call this function before the measurement was finished, the function returns after the measurement is done.  
For a non blocking read please use the function [hasValue()](./hasValue).  
This function can be used several times also in conjunction with [getLux()](./getLux).  
If you want to know if the value was read already you may ask for it with [bool processed()](./processed)
