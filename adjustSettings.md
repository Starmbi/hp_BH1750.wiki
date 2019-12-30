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
With *50%* (default) the MTreg is adjusted so that the expected value is in the middle of the range.
If you set the value to 90% the MTreg is set so that the value is near the upper limit of the range.
This provides better resolution, but it is easier for the next value to exeed the upper limit.
Please refer to [auto ranging](./working-principle#autoranging-function) for more information.
If this happens, this function does a short measurement in lowest sensitivity in order to get a rough idea of the value and adjusts the *MTreg* and quality to achieve the required accuracy.  
Of course, at the minimum of 0.11 lux the even the highest *MTreg* can not guarantee the desired percent.  
so the % would be 1/65535*100= 0.00015%  
The same applies to the highest Value. Here the percent will be 100%  
Here a code snippet:  
```c++
void loop()
{
  if (BH1750.hasValue() == true) {    // non blocking reading
    unsigned int raw = BH1750.getRaw();    
    float V = BH1750.getLux();
    if (raw == saturated) Serial.print("*");
    Serial.println(V);
    sens.adjustSettings(90);    
    BH1750.startMeasure();
  }
  //  do a lot of other stuff here...
}
```

