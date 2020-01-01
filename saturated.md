# saturated  
returns if the sensor is saturated.

```C++
bool saturated();
```
--------
### result ```boolean``` ###
*true* if the the brightness is higher than the sensor is capable.
This depends on the settings of the sensor.
if the settings of the sensor are even at the lowest sensitivity and the sensor is still saturated you may use a [hack](./_Sidebar#Hacking-the-sensor) to get plausible values.
  
-----

### Parameter ```byte address```
For the BH1750 there a two available addresses: 0x23 and 0x5C.  