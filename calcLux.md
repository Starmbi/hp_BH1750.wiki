# calcLux  
This function calculates the Lux value from raw data.

```C++
 float calcLux(int raw);
 float calcLux(int raw, Quality quality, int MTreg);
```
--------
### result ```float``` ###
See also [getLux](./getLux), for further information, on how Lux is calculated.
  
-----

### Hints:
if you call ```calcLux()``` without the parameters *MTreg* & Quality, the parameters from the last measurement are used for calculation.  

If you need the raw data and the lux value of the last measurement, a more convenient way is:  
```C++
 int raw = BH1750.getRaw();
 float lux = BH1750.getLux();
```
No unnecessary accesses to *wire* are made for this.