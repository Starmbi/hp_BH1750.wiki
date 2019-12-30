## adjustSettings  
this Function is uesed to implement **auto ranging**.   
based of the last measurement the settings for the next measurement are adjusted to achieve a specified resolution and full scale sensitivity (0.11 Lux to 121557 Lux) This corresponds to a resolution of about 20 bit!  

This function also allows to start a short test measurement (~10 ms) and calculate the optimum parameter for a following high resolution measurement.  
```c++
bool adjustSettings(byte Percent = 50, bool forcePreShot = false);
```
### result ```boolean``` ###  

*true* if communication was succssefull.  

------------

Parameter ```byte Percent = 50```
This parameter adjusts the sensitivity.
With *50%*  the MTreg is adjusted so that the expected value is in the middle of the range.
If you set the value to 90% the MTreg is set so that the value is near the upper limit of the range.
This provides better resolution, but it is easier for the next value to exeed the upper limit.
Please refer to [auto ranging](./working-principle#autoranging-function) for more information.
If this happens, this function does a short measurement in lowest sensitivity in order to get a rough idea of the value and adjusts the MTreg and quality toto achieve the required seaccuracy 
