# BH1750Timing  
*structure* that is used to store and manage the timing behavior of the sensor.  
This structure will be filled at [begin](./begin) with the recommended settings from the data sheet.  
The function [calibrateTiming()](./calibrateTiming) will alter this settings to optimum settings for each Sensor.  

```C++
BH1750Timing
{
  byte mtregLow;
  byte mtregHigh;
  unsigned int mtregLow_qualityHigh;
  unsigned int mtregHigh_qualityHigh;
  unsigned int mtregLow_qualityLow;
  unsigned int mtregHigh_qualityLow;
};

```
--------
### result ```void``` ###
No access to *wire* is necessary.

-------------
### Structure:

For the quality ```BH1750_QUALITY_HIGH``` and ```BH1750_QUALITY_LOW```, conversion times for 2 different *MTreg's*/sensitivities are measured.  
There is no need to measure also ```BH1750_QUALITY_HIGH2```, as it has the same timing behavior than ```BH1750_QUALITY_HIGH```.  

This results in 4 values.  
The 2 *MTreg's*/sensitivities are stored in ```mtregLow``` and ```mtregHigh```.  
The corresponding conversion times are stored in the other four data fields.  

In the function [begin()](./begin) this values are initialized with the following data:
```C++
 .mtregLow = BH1750_MTREG_LOW;   // default = 31
 .mtregHigh = BH1750_MTREG_HIGH; // default = 254
 .mtregLow_qualityHigh = 81;   
 .mtregHigh_qualityHigh = 663;
 .mtregLow_qualityLow = 11;
 .mtregHigh_qualityLow = 89;
```  

You can think of it as a matrix:  

| | mtregLow(31) | mtregHigh(254) |
|-|--------:|---:|
| Quality LOW | 11 ms | 89 ms |
| Quality HIGH | 81 ms | 663 ms |

The values in this table are the suggested worst values from the datasheet.

The best or *"typical"* values will look like this:

| | mtregLow(31) | mtregHigh(254) |
|-|--------:|---:|
| Quality LOW | 7.2 ms | 59 ms |
| Quality HIGH | 54 ms | 442 ms |
----------  
With this values for each *MTreg*, the appropriate time can be interpolated with the formula:  

[[/media/color10.svg]]

Of course a linear equation with an offset would be easier to calculate.  
But the memory requirement would not be smaller anyway.
And also, here we have easy to interpret able values. 