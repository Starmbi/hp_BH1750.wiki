# setTiming  
This function sets timing parameters to to allow faster data rates.

```C++
 void setTiming(Timing timing);
```
--------
### result ```boolean``` ###
*void* no access to *wire* is necessary.
  
-----

### Parameter ```Timing timing```
a struct, consisting of two *MTreg's and the timing in milliseconds for Quality ```LOW``` and ```HIGH```. 
refer to [Timing](./Timing) for further details.