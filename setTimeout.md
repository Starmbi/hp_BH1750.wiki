## setTimeout

---------
When a measurement is started, the last value, that is stored in the sensor is set to zero (0).  
See [reset}(./reset) and [working principle](./working principle).  
If you ask the sensor directly after a measurement was started you  will get the value zero (0)  
Until we get no value higher than zero (0), the measurement is not finished yet.  
This works very well, but what if the new value is really zero because it is very dark?  
As we know the conversion time than we can assume, that this value is really zero!  
But even with a [calibrated](./setCalibrationTime) the conversion time may differ a little.  
See [here](./timing).  
So to be sure to get a true zero we can use a adjustable timeout.  
What happens after you start a measurement and ask the sensor for a new value?  
In blocking mode the sensor will wait until the estimated conversion time is over.  
The it will do the first true reading to the chip.  
In almost all cases it will obtain the new value.  
But if the value is zero then the sensor asks for a new value until the value is higher than zero, or the timeout is over.  
The default value of ```timeout```is 10 ms, but even 3 ms will work fine for me.  
 
