# saturated  
returns if the sensor is saturated.

```C++
bool saturated();
```
--------
### result ```boolean``` ###
*true* if the the brightness is higher than the sensor is capable.  
This depends on the settings of the sensor.  
If the settings of the sensor are even at the lowest sensitivity and the sensor is still saturated you may use [this](./adjust-MTreg) or [this](./timint-at-saturation) hack to get plausible values.