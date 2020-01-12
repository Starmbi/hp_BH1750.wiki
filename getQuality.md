# BH1750Quality getQuality  
returns the current used Quality.

```C++
BH1750Quality getQuality();

```

---------

## Return ```BH1750Quality``` 
```C++
enum BH1750Quality
{
  BH1750_QUALITY_HIGH = 0x20,
  BH1750_QUALITY_HIGH2 = 0x21,
  BH1750_QUALITY_LOW = 0x23,
};
```
For further explanation see [setQuality()](./setQuality)