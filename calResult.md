# calResult  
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

For a calibration, we need appropriate lighting conditions.  

For the best result, the maximum intensity should be below 14.836 Lux.  
Then the calibration will use the highest sensitivity, a *MTreg* value of 254.  
and the lowest sensitivity, a *MTreg* value of 31.  
As result you will get ```CAL_OK = 0```.  

If the light is brighter then this function will reduce the high *MTreg* value until no saturation will occur.  
You will get a valid calibration but possibly with a reduced accuracy.  
You can read the high sensitivity *MTreg* called ```highMTreg``` with [getTiming()](./getTiming).  
To be warned, you will get the result ```CAL_MTREG_CHANGED = 1```.  

If the light exceeds the maximum brightness (121557 Lux) even a reduced calibration is not possible.  
The sensor is reset to the last calibration values and you get the result ```CAL_TO_BRIGHT = 2```.  

The calibration routine start several measurements and waits until the result changed. Then the conversion time is stopped. Therefore, this routine needs a minimal amount of light.  
If the brightness below 0.9 Lux, no calibration is possible and you get the result ```CAL_TOO_DARK = 3```.  

On communication error, you will get the result ```CAL_COMMUNICATION_ERROR = 4```.  

See also [calibrateTiming](./calibrateTiming).

--------

### Hint:

You can ask for a proper calibration with ```if (calResult < 2)```