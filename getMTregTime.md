# getMTregTime  
returns the estimated conversion time.

```C++
 unsigned int getMTregTime();
 unsigned int getMTregTime(byte MTreg);
 unsigned int getMTregTime(byte MTreg, Quality quality);
```
--------
### result ```unsigned int``` ###
The estimated time in millisecond for the sampling time at a given *Quality* and *MTreg*.  
  
-----

### Parameter ```byte MTreg```
a value between ``` MTregLow``` (default = 31) and ```MTregHigh``` (default 254).  
see [setMtreg()](./setMTreg) or [working principles](./working-principles) for more details.  

----------

### Parameter ```Quality quality```
```C++
enum Quality
{
  BH1750_HIGH = 0x20,
  BH1750_HIGH2 = 0x21,
  BH1750_LOW = 0x23,
};
```
see [setQuality](./setQuality) for more details.  

-------

### Hints:
to calculate the estimated conversion time, the *Quality* and *MTreg* is needed.  
A call to  the function with with missing parameters will use the current values.  

If you call the function without [calibrate](./calibrateTiming) the sensor before, you will get up to 50% longer times than the sensor needs.  

An example how to obtain the lowest and highest conversion time at a given Quality:
```C++
unsigned int low = getMTregTime(MTregLow , BH1750_HIGH);
unsigned int high = getMTregTime(MTregHigh , BH1750_HIGH);
```