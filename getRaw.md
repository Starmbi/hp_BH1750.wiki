# getRaw  
this is a blocking function that reads the brightness value from the sensor.  
```C++
unsigned int getRaw();
```
--------
### result ```unsigned int``` ###
The brightness as value between 0 and 65535.  
If you only need the relative brightness without changing the quality or MTreg, this is a handy value.
You can calculate the Lux from this value with:
```C++
float calcLux(int raw);
float calcLux(int raw, Quality quality, int MTreg);
```
-----

### Hints:
To use this function, a measurement must be started before. [startMeasure()](./startMeasure)  
With this function you can **not** initate a measurement.
If you call this function before the measurement was finished, the function returns, after the measurement is done.  
For a non blocking read, please use the function [hasValue()](./hasValue).  
This function can be used several times also in conjunction with [getLux()](./getLux).  
If you want to know if the value was read already, you may ask for it with [bool processed()](./processed)
