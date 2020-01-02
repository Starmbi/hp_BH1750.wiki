# Saturated  
A constant that makes it easier to determine if the sensor is saturated.

```C++
static const unsigned int Saturated = 65535;
```
--------
### result ```unsigned int``` ###
Is 2^16-1.
  
-----

### Hint:
You need the raw value for a comparison.
You can get it with the function [getRaw()](./getRaw).

A more convenient way is described [here](./saturated).