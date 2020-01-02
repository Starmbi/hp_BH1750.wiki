# startMeasure  

initiates a single Measurement.  
If you come from other libraries, here you will **not** find a continuos measurement mode!
In this mode, you are not able to control the sensor in the way this library does.
```C++
 bool startMeasure();
 bool startMeasure(Quality quality, byte MTreg);
```
--------
### result ```boolean``` ###
*true*, if succsessfull communication.  
This command is send physically to the sensor.  
Internally the Quality is always sended.

----

### Parameter ```Quality quality```  

If leave empty, the last or default Quality is used.  
See also [setQuality](./setQuality).  

-------

### Parameter ```byte MTreg```  

If leave empty, the last or default MTreg is used.  
See also [setMTreg](./setMTreg).  

------

### Hints:

**You can only use all two parameters, or none Parameters!**  

**When used in conjunction with [adjustSettings](./adjustSettings), the brackets must be empty!  
Otherwise you would overwrite the internal adjusted settings.**

If a measurement is already running, it is aborted.
