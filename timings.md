# Timing  
*structure* that is used to store and manage the timing behaviour of the sensor.  
This structure will be filled at [init](./init) with the recommended settings from the data sheet.  
The function [calibrateTiming](./calibrateTiming) will alter this settings to optimum settings for each Sensor.  

```C++
struct Timing
{
  byte lowMTreg;
  byte highMTreg;
  unsigned int lowM_highQ;
  unsigned int highM_highQ;
  unsigned int lowM_lowQ;
  unsigned int highM_lowQ;
};

```
--------
### result ```void``` ###
No access to *wire* is necessary.

-------------
### Structure:

For the quality ```HIGH``` and ```LOW```, conversion times for 2 different *MTreg's*/sensitivities are measured.  
This results in 4 values.  
The 2 *MTreg's*/sensitivities are stored in ```lowMTreg``` and ```highMTreg```.  
The corresponding conversion times are stored in the other four data fields.  

In the function [init](./init) this values are initialized with the following data:
```C++
 .lowMTreg = MTregLow;   // default = 31
 .highMTreg = MTregHigh; // default = 254
 .lowM_highQ = 81;   
 .highM_highQ = 663;
 .lowM_lowQ = 11;
 .highM_lowQ = 89;
```  

You can think of it as a matrix:  

| | lowMTreg(31) | highMTreg(254) |
|-|--------:|---:|
| Quality LOW | 11 ms | 89 ms |
| Quality HIGH | 81 ms | 663 ms |

The values in this table are the suggested worst values from the datasheet.

The best or *"typical"* values will look like this:

| | lowMTreg(31) | highMTreg(254) |
|-|--------:|---:|
| Quality LOW | 7.2 ms | 59 ms |
| Quality HIGH | 54 ms | 442 ms |
----------  
With this values for each *MTreg*, the appropiate time can be interpolated with the formula:  
'''''''(lowM+(higM-lowM)  
Time=....................  *  (MTreg-lowMTreg)  
     (highMTreg-lowMTreg)  
```C++
return (int)0.5 + _timing.lowM_lowQ + ((_timing.highM_lowQ - _timing.lowM_lowQ) / (float)(_timing.highMTreg - _timing.lowMTreg)) * (MTreg - _timing.lowMTreg);
```
