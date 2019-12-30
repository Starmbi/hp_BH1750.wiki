# setQuality  
sets the  Quality for the **next** measurement.


```C++
void setQuality(Quality quality);
```
--------
### result ```void``` ###
Internal at ```startMeasure()``` the Quality must be send. So with this function no real call to the sensor is made.

There are several ways to set this value.
On every way the last set value is used for further measurements.
after ```startMeasure(BH1750_HIGH2, MTregDefault)``` the call ```startMeasure()``` with empty brackets will use the same settings set before. 

-----

