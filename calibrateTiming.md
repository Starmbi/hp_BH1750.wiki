# calibrateTiming  
This function sets the address to this Sensor and resets the timing values according to the datasheet so the most pessimistic values.
This will ensure that you always get valid results.

```C++
 byte calibrateTiming(byte highMTreg = MTregHigh, byte lowMTreg = MTregLow);
```
--------
### result ```byte``` ###
returns the status of the calibration

```C++
enum CalResult
{
  CAL_OK = 0,
  CAL_MTREG_CHANGED = 1,
  CAL_TOO_BRIGHT = 2,
  CAL_TOO_DARK = 3,
  CAL_COMMUNICATION_ERROR = 4,
};
```
For a calibration we need appropriate lighting conditions
For the best result, the maximum intensity should be below 14.836 Lux.  
Then the calibration will use the highest sensitivity, a *MTreg* value of 254  
and the lowest sensitivity, a *MTreg* value of 31.
As result you will get ```CAL_OK = 0```  

If the light is brighter, then this function will reduce the high *MTreg* value until no saturation will occur.
You will get a valid calibration but possibly with a reduced accuracy.
You can read the high sensitivity *MTreg* called ```highMTreg``` with [getTiming()](./getTiming)  
To be warned you get the result ```CAL_MTREG_CHANGED = 1```.  

If the light exceeds the maximum brightness (121557 Lux) even a reduced Calibration is not possible.
The sensor is reset to the last calibration values and you get the result ```CAL_TO_BRIGHT = 2```.  

The calibration routine start several measurements and waits until the result changed. Then the conversion time is stopped. Therefor this routine needs a minimal amount of light.
If the brightness below 0.9 Lux no calibration is possible and you get the result ```CAL_TOO_DARK = 3```.  

On communication error you will get the result '''CAL_COMMUNICATION_ERROR = 4'''.  
If you only want a valid calibration you can simply ask:
```C++
if (calibrateTiming()<2) Serial.println("Calibration OK");
```
## ***Even if a calibration is not succsessful the sensor will do it's work propperly !*** ##  
You just have to wait a little longer to get the result.

 
-----
 
### Parameter ```byte highMTreg = MTregHigh```
### Parameter ```byte lowMTreg = MTregLow```

For the BH1750 there a two available addresses: 0x23 and 0x5C.  
To choose 0x23 you have to connect the address pin to ground.  
