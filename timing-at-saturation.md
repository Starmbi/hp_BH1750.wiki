##Hacking the sensor!
###timing at saturation.

When I measured the conversion time at different *MTreg's* I encountered a strange behavior:  
Every time the sensor was saturated, the conversion time was shorter than usual.  
The brighter the light at saturation, the shorter the conversion time!  
I suspected that the chip, when saturated, would terminate the measurement prematurely.  
Since the raw value is saturated, it is useless, but conversion time still has a reaction to the light.  
### Can we use the conversion time to calculate the brightness at saturation?  

So I made the following thesis:  
When the time is halved, the brightness is twice as high as the highest value.  
we can calulate a factor from the expected time and the obtained time.  
```factor = time(expected)/time(measured)```  
At saturation this value is always higher than 1.  
With this factor we multiply our saturated value and will get a higher value.  

To test this, I wrote a little application:  
In the main loop I measured the light with the lowest sensitivity followed by a measurement with highest sensitivity.
If the brightness increases, the sensor will be saturated at high sensitivity at a certain brightness.  
But with the low sensitivity we can monitor the brightness but only with a lower resolution.  
I started the application and moved a torch closer and closer to the sensor.  

and here is the result:

[diagram]

At the first 6 samples the measurements with high sensitivity (green curve) delivers valid values.  
With increasing brightness the curve becomes a flat line because it is saturated!  
But we can ask for the conversion time (orange dots).  
At the first 6 samples we will get a stable conversion time of about 450 ms.  
After this measurements are saturated the conversion time will decrease.  

But with the measurement at low sensitivity we are still able to get valid results (thick blue curve).  
And now have a look to the red curve!  
This curve is ***calculated*** from the saturated conversion times. (orange dots).  
### It fits perfectly!