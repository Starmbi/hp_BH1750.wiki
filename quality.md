# Quality
This value influences the sensitivity.

```C++
enum Quality
{
  BH1750_HIGH = 0x20,
  BH1750_HIGH2 = 0x21,
  BH1750_LOW = 0x23,
};
```
--------
### result ```Quality``` ###
This value is set with the functions [setQuality()](./setQuality) or [startMeasure()](./startMeasure).