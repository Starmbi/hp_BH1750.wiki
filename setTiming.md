# setTiming  
This function sets timing parameters, to to allow faster data rates.

```C++
 void setTiming(BH1750Timing timing);
```
--------
### result ```void``` ###
No access to *wire* is necessary.
  
-----

### Parameter ```BH1750Timing timing```
a struct, consisting of two *MTreg's and the timing in milliseconds for Quality ```BH1750_QUALITY_LOW``` and ```BH1750_QUALITY_HIGH```.  
Please refer to [BH1750Timing](./BH1750Timing) for further details.