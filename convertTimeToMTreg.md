# convertTimeToMtreg
### ***For this function the sensor needs to be calibrated!***
From a needed conversion time in milliseconds a matching *MTreg* is calculated.

```C++
 byte convertTimeToMTreg(unsigned int time, Quality quality);
```
--------

### result ```byte``` ###
A matching *MTreg* for a given time.  
If the calculated *MTreg* is higher than ```MTregHigh``` = 254 function returns 255 (0xFF).  
The calculated *MTreg* can be lower than the MTregLow.  
At default MTregLow is 31. If you use a lower value than allowed this value will be adjusted to ```MTregLow```.  
See [example 2](#example-2) below.  

-----

### Parameter ```int time```
The sampling time in millisecond

---------

### Parameter ```Quality quality```
The [Quality](./setQuality) for which the *MTreg* should be calculated.  
Qualities are ```BH1750_HIGH```, ```BH1750_HIGH2```, ```BH1750_LOW```.

----

### Hints:

Sometimes you want to measure a certain period of time in milliseconds.  
The weird timing concept of this sensor make it nearly impossible.  
With this useful function you can convert a *MTreg* into a time in milliseconds.  
```C++
  BH1750.calibrateTimings(); //best placed into setup
  byte hundred = BH1750.convertTimeToMtreg(100,HIGH);
  if (hundred>= MtregLow && hundred <= MTregHigh) startMeasure(BH1750_HIGH, hundred);
```
If you have two sensors with a different timing behaviour and want them to measure the same time period:
#### Example 2:
```C++
b1.calibrateSettings();
b2.calibrateSettings();
int time_ms=100;
b1.startMeasure(HIGH2, b1.convertTimeToMtreg(time_ms,BH1750_HIGH2));
b2.startMeasure(HIGH2, b2.convertTimeToMtreg(time_ms,BH1750_HIGH2));
```
You do not need to worry if the calculated value is not within the allowed range, as function ```startMeasure```will adjust the value for you.  
All values above 254 will be 254 and all values below ```MTregLow``` will be ```MTregLow```.  

Please ensure to adjust the Quality to the value that you are used to calculate the new *MTreg*.  

The smallest and largest time that can be achieved, is chip dependent.  

The *"typical"* range for Quality ```BH1750_LOW``` is between 7ms and 59 ms.  
For Quality ```BH1750_HIGH```and ```BH1750_HIGH2``` it is between 54ms and 442 ms.  

But this depends on the particular sensor.  
