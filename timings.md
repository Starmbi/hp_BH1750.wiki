# Timing  
*structure* that is used to store and manage the timing behaviour of the sensor.  
This structure will be filled in[init](./init) with the recommended settings from the data sheet.  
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
The corresponding conversion conversion times are stored int the four other datafields.  
You can think of it as a matrix:  

| | lowMTreg(31) | highMTreg(254) |
|-|--------:|---:|
| Quality LOW | 11 | 89 |
| Quality HIGH | 81 | 663 |

With this values for each *MTreg* the approbiate time can be interpolated with the formula:  
Time=(lowM+(higM-lowM)  
            ---           *  (MTreg-lowMTreg)  
     (highMTreg-lowMTreg)  
```C++
return (int)0.5 + _timing.lowM_lowQ + ((_timing.highM_lowQ - _timing.lowM_lowQ) / (float)(_timing.highMTreg - _timing.lowMTreg)) * (MTreg - _timing.lowMTreg);
```
```C++
 .lowMTreg = MTregLow;   // 31
 .highMTreg = MTregHigh; // 254
 .lowM_highQ = 81;   
 .highM_highQ = 663;
 .lowM_lowQ = 11;
 .highM_lowQ = 89;
```  