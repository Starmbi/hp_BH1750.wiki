# Quality getQuality  
returns the current uses Quality.

```C++
Quality getQuality();

```

---------

## Return ```Quality``` 
```C++
enum Quality
{
  BH1750_HIGH = 0x20,
  BH1750_HIGH2 = 0x21,
  BH1750_LOW = 0x23,
};
```
For further explanation see [setQuality](./setQuality)