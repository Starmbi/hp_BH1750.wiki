# getRaw  
This is a blocking function that reads the brightness value from the sensor.  
```C++
unsigned int getRaw();
```
--------
### result ```unsigned int``` ###
The brightness as value between 0 and 65535.  
If you only need the relative brightness without changing the quality or mtreg, this is a handy value.
You can calculate the Lux from this value with:
```C++
float calcLux(int raw);
float calcLux(int raw, Quality quality, int mtreg);
```
On communication error, the result will be **0**.  
The [sampling time](./getTime) will be **999**.  

-----

### Hints:
To use this function, a measurement must be started before. [start()](./start)  
With this function you can **not** initiate a measurement.  

You can use this function in two ways:
* As a blocking read to the sensor.
* As a non blocking read ***after*** the function ***hasValue()*** returns true.  

### Blocking Snippet:
```C++
void loop()
{  
  BH1750.start();
  unsigned int value = BH1750.getRaw();  //returns if measurement finished
}
```  
If you call the function ```getRaw()``` before the measurement was finished, the function returns after the measurement is done.  

### Non- blocking Snippet:
```C++
void loop()
{  
  BH1750.start();
  if (BH1750.hasValue() == true)  //returns 
  {
    unsigned int value = BH1750.getRaw();
  }
}
```  
 
For a non blocking read, please use the function [hasValue()](./hasValue) in conjunction with *getRaw()*.  

After ```hasValue()``` is true, you can use this function several times also in conjunction with [getLux()](./getLux) without doing a physically read to the sensor.  

If you want to know if the value was read already, you may ask for it with [bool processed()](./processed)
