# init  
This function sets the address to this Sensor and resets the timing values according to the datasheet so the most pessimistic values.
This will ensure that you always get valid results.

```C++
bool init(byte address);
bool init(byte address, TwoWire *myWire);
```
--------
### result ```boolean``` ###
*true* if a device found at the address.
  
-----

### Parameter ```byte address```
For the BH1750 there a two available addresses: 0x23 and 0x5C.  