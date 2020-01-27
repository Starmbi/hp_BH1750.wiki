## internal logic  
Even if you not want to program the senor at low level, there are some things to mention:
## What happens, if you start a measurement and ... ###
### ...do a reset?
The measurement is aborted and **no** new measurement is started.  

-----
### ... do a powerOn?
The measurement is aborted and **no** new measurement is started.  

--------
### ...change the quality?
The running measurement is not influenced, because the value is only stored in the library for the next measurement*

-----------
### change the *Mtreg*?
The running measurement is not influenced, the value is stored to the sensor and the **next** measurement will be done with the new *MTreg*! 
This is done by the hardware!

--------

Let's look at the last two points above.  

***Nearly all other libraries treats this wrong!***  
If quality or *MTreg* is set the value will be stored in the library and used to calculate the next value.  
A way to avoid this, is to interrupt the running measure, set the values and start the next measurement.  
With this library you can set quality and MTreg every time and will get always the right results.  



