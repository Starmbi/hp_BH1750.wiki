# calibrateTiming  
Some improtant points:  
* #### Caused by the hardware every BH1750 has different timings.
* #### This timings depending on the particular chip and will **never** change.  
* #### Even if a calibration is not succsessful the sensor will do it's work propperly !  
* #### If you always use blocking reads or the non-blocking function [hasValue](./hasValue) with ```forceSensor = true```, you don't need a calibration!

As each BH1750 have a different timing behaviour, it is advisable to to determine the time response and use this for future measurements.  
This is done by this function. After calibration you can use any combination of [BH1750Quality](./setQuality) and [*MTreg*](./setMtreg) with fastest response.  
The sensor will work up to 50% faster.  

```C++
 byte calibrateTiming(byte mtregHigh = BH1750_MTREG_HIGH, byte mtregLow = BH1750_MTREG_LOW);
```
--------
### result ```byte``` ###
returns the status of the calibration

```C++
enum CalResult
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

--------

If you only want a valid calibration you can simply ask:
```C++
if (calibrateTiming()<2) Serial.println("Calibration OK");
```
### ***Even if a calibration is not successful the sensor will do its job properly!*** ###  
You just have to wait up to 50% longer to get the result.
 
-----
 
### Parameter ```byte mtregHigh = BH1750_MTREG_HIGH```
### Parameter ```byte mtregLow = BH1750_MTREG_LOW```

This function measures for each ```Quality HIGH``` and ```Quality LOW``` the conversion time at highest and lowest *MTREG*.
This times are used to calculate the timing parameter for all conditions.  
At default the highest and lowest possible sensitivities e.g. *MTreg's* are used.  
You can adjust this sensitivities.  
But be aware: The closer these two values are together, the less accurate the calibration will be.  
If you do not want to use the [autoranging](./adjustSettings) or measure all the time with the same sensitivity and quality, you may to alter the default values.  

What is the benefit to use other values?  
Stop the time at highest *MTreg* of 254, needs 422 to 633 milliseconds.
So the entire calibration will last about 1.5 seconds.
If you lower the *MTreg* to 100, a measurement only needs 174 to 261 milliseconds and a entire calibration needs only 0.7 seconds.
 
-------

### Hints:

If time is a critical point you may consider to store the calibration values (for example in eprom) or set it manually in the setup.  

To manipulate the timing, this library offers two functions to work with:  
With [getTiming()](./getTiming) you obtain the data from each sensor.  
You can view it, store it, manipulate it (be careful!)  
After that you can set the data back to the sensor with [setTiming()](./setTiming)  
