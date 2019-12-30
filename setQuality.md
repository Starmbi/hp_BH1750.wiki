# setQuality  
sets the  Quality for the **next** measurement.

```C++
void setQuality(Quality quality);
```
--------

### result ```void``` ###
Internal at ```startMeasure()``` the Quality must be send. So with this function no real call to the sensor is made.

----


## Parameter ```Quality``` 
```C++
enum Quality
{
  BH1750_HIGH = 0x20,
  BH1750_HIGH2 = 0x21,
  BH1750_LOW = 0x23,
};
```
Here a table for comparison of the range and precision of different MTreg's and qualities:  

| Quality | MTreg | resolution lux | highest lux | time |
|---------|------:|-------------:|-----------:|-------:|
| LOW   | 31 | 7.4 | 121557 | 7 |
| LOW   | 254 | 0.9 | 14836 | 59 |
| HIGH  | 31 | 1.85 | 121557 | 54 |
| HIGH | 254 | 0.23 | 14836 | 442 |
| HIGH2 | 31 | 0.93 | 60778 | 54 |
| HIGH2 | 254 | 0.11 | 7418 | 442|

Internal each *Quality* can provide the brightness as a 16-bit value (0-65535)

**LOW** and **HIGH** has the same range of Lux (have a look to the table) and also the lux calculation is the same.
But LOW is has 4 times lower resolution. 

### Examples and hints:  

There are several ways to set this value.
Every time the  value is used for further measurements.
For example you can set the Quality at ```startMeasure(BH1750_HIGH2, MTregDefault)``` the call ```startMeasure()``` with empty brackets will use the same settings set before. 

