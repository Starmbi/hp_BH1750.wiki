# calcSettings
  
With this function you can new acquisition parameters from given acquisition parameters.  

```C++
 void calcSettings(unsigned int Value, Quality &qual, byte &MTreg, byte Prozent);
```
--------
### result ```void``` ###
only math stuff. No access to the sensor is required.
  
-----

### Parameter ```byte Percent = 50```
This parameter adjusts the sensitivity.
With *50%* (default) the MTreg is adjusted so that the expected value is in the middle of the range.  
If you set the value to 90% the MTreg is set so that the value is near the upper limit of the range.  
This provides better resolution, but it is easier for the next value to exeed the upper limit.  
Please refer to [auto ranging](./working-principle#autoranging-function) for more information.  
If this happens, this function does a short measurement in lowest sensitivity in order to get a rough idea of the value and adjusts the *MTreg* and quality to achieve the required accuracy.  
Of course, at the minimum of 0.11 lux the even the highest *MTreg* can not guarantee the desired percent.  
So the % would be 1/65535*100= 0.00015%  
The same applies to the highest Value. Here the percent will be 100%  

--------
  
### Parameter ```bool forcePreShot = false```
If this parameter is ```false```the function will behave as described above.  
if ```forcePreShot``` is ```true``` then every time a short measurement with lowest quality and lowest *MTreg* will be started first. From this result the optimum *MTreg* will be calculated.
This is useful if the time intervals between the measurements are large, as larger fluctuations in brightness can occur.  

-----