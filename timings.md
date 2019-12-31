# Timing  
structure that is used to store and manage the timing behaviour of the sensor.
This structure will be filled in[init](./init) with the recommended settings from the data sheet.
The function [calibrateTiming](./calibrateTiming) will alter this settings to optimum settings for each Sensor.

```C++
struct Timing
{
  byte lowMTreg;
  byte highMTreg;
  unsigned int lowTimeHighRes;
  unsigned int highTimeHighRes;
  unsigned int lowTimeLowRes;
  unsigned int highTimeLowRes;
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
|-|--------|---|
| lowTime | 11 | 89 |
| highTime | 81 | 663 |

```C++

.lowMTreg = MTregLow;   
.highMTreg = MTregHigh; 
.lowTimeHighRes = 81;
.highTimeHighRes = 663;
.lowTimeLowRes = 11;
.highTimeLowRes = 89;
```  