## adjustSettings  
based of the last measurement the settings for the next measurement are adjusted to achieve a specified resolution and full scale sensitivity (0.11 Lux to 121557 Lux) This corresponds to a resolution of about 20 bit!  

This function also allows to start a short test measurement (~10 ms) and calculate the optimum parameter for following a high resolution measurement.
```c++
bool adjustSettings(byte Percent = 50, bool forcePreShot = false);
```
### result ```boolean``` ###  

*true* if communication was succssefull.  

------------

Parameter ```byte Percent = 50```
This parameter adjusts the sensitivity.
Please refer to [auto ranging](./working-principle#autoranging-function) for more information.
