# BH1750MtregLimit  

Specifies the Limits that can be used by this sensor.

```C++
enum BH1750MtregLimit
{
  BH1750_MTREG_LOW = 31, 
  BH1750_MTREG_HIGH = 254,
  BH1750_MTREG_DEFAULT = 69
};
```
-----

### Hint:

The datashet specifies a minimum MTReg = 31.
But you can go even lower (depending on your specific chip).  
BH1750_MTREG_LOW=5 works with my chip and enhances the range from 121.556,8 Lux to 753.652,5 Lux.  

see also [writeMtreg()](./writeMtreg) and [adjust MTreg()](./adjust-MTreg).