## internal logic  
Even if you not want to program the senor at low level there are some things to mention:
### What happens if you start a measurement and ... ###
### ...do a reset?
The measurement is aborted and no new measurement is started.  
### ... do a powerOn?
The measurement is aborted and no new measurement is started.  
### ...change the quality?
The running measurement is not influenced because the value is only stored in the library for the next measurement*
### change the *MTreg*?
The running measurement is not influenced, the value is send to the sensor AND the next measurement will be done with the new *MTreg* if you do not set if explicit! This is done by the hardware!  

##Look at the asterisk above.  
*** Nearly all other librarys treats this wrong! ***




