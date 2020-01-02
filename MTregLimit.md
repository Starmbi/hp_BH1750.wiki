# MTregLimit  

Specifies the Limits that can be used by this sensor.

```C++
enum MTregLimit
{
  MTregLow = 31, 
  MTregHigh = 254,
  MTregDefault = 69
};
```
-----

### Hint:

The datashet specifies a minimum MTReg = 31.
But you can go even lower (depending on your specific chip).  
MtregLow=5 works with my chip and enhances the range from 121.556,8 Lux to 753.652,5 Lux.  

see also [setMTreg](./setMTreg) and [adjust MTreg](./adjust-MTreg).