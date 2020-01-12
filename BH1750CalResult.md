# BH1750CalResult  
returns the status of the calibration
```C++
enum BH1750CalResult
{
  BH1750_CAL_OK = 0,
  BH1750_CAL_MTREG_CHANGED = 1,
  BH1750_CAL_TOO_BRIGHT = 2,
  BH1750_CAL_TOO_DARK = 3,
  BH1750_CAL_COMMUNICATION_ERROR = 4,
};
```

For a calibration, we need appropriate lighting conditions.  

For the best result, the maximum intensity should be below 14.836 Lux.  
Then the calibration will use the highest sensitivity, a *MTreg* value of 254.  
and the lowest sensitivity, a *MTreg* value of 31.  
As result you will get ```BH1750CalResult = BH1750_CAL_OK = 0```.  

If the light is brighter then this function will reduce the high *MTreg* value until no saturation will occur.  
You will get a valid calibration but possibly with a reduced accuracy.  
You can read the high sensitivity *MTreg* called ```mtregHigh``` with [getTiming()](./getTiming).  
To be warned, you will get the result ```BH1750_CAL_MTREG_CHANGED = 1```.  

If the light exceeds the maximum brightness (121557 Lux) even a reduced calibration is not possible.  
The sensor is reset to the last calibration values and you get the result ```BH1750_CAL_TOO_BRIGHT = 2```.  

The calibration routine start several measurements and waits until the result changed. Then the conversion time is stopped. Therefore, this routine needs a minimal amount of light.  
If the brightness below 0.9 Lux, no calibration is possible and you get the result ```BH1750_CAL_TOO_DARK = 3```.  

On communication error, you will get the result ```BH1750_CAL_COMMUNICATION_ERROR = 4```.  

See also [calibrateTiming()](./calibrateTiming).

--------

### Hint:

You can ask for a proper calibration with ```if (calResult < 2)```