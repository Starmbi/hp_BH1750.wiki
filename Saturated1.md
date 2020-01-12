# BH1750_SATURATED  
A constant that makes it easier to determine if the sensor is BH1750_SATURATED.

```C++
static const unsigned int BH1750_SATURATED = 65535;
```
--------
### result ```unsigned int``` ###
Is 2^16 - 1.
  
-----

### Hint:
You need the raw value for a comparison.  
You can get it with the function [getRaw()](./getRaw).

A more convenient way is described [here](./saturated).