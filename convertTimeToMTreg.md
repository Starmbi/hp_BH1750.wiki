# convertTimeToMtreg
### ***For this function the sensor needs to be calibrated!***
From a given time in milliseconds a matching *MTreg* is calculated.

```C++
 byte convertTimeToMTreg(unsigned int time, Quality quality);
```
--------
### result ```byte``` ###
A matching *MTreg* for a given time.  
If no appropiate value was found the function returns zero (0)!

  
-----

### Parameter ```int time```
The sampling time in millisecond

---------

### Parameter ```Quality quality```
The [Quality](./setQuality) for which the *MTreg* should be calculated.
Quality ```HIGH```, ```HIGH2```, ```LOW```.

----

### Hints:


The smallest and largest time that can be achieved, is chip dependent.  

The *"typical"* range for Quality ```LOW``` is between 7ms and 59 ms.  
For Quality ```HIGH```and ```HIG2``` it is between 54ms and 442 ms.  

But this depends on the particular sensor.  
So if you want a value that is outside of this ranges the function will return zero (0).
