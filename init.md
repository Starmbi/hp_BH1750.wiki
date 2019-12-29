# init  

```C++
bool init(byte address);
bool init(byte address, TwoWire *myWire);
```
### result ```boolean``` ###
if a device found at the address.
  
-----

### Parameter ```byte address```
For the BH1750 there a two available addresses: 0x23 and 0x5C.  
To choose 0x23 you have to connect the address pin to ground.  
For 0x5C you have to connect the address pin to VCC.  
With the breakout boards ```GY-30``` and ```GY-302``` you can connect this pin to 5V or to 3.3V.  
To make it easier to choose the right address the library provides a enum:  
```c++ 
enum Address
{
  toGround = 0x23,
  toPower = 0x5C
};
```
So just call:
```C++
bool avail = BH1750_1.init(toPower);
bool avail = BH1750_2.init(toGround);  
```
-----------
### parameter ```TwoWire *myWire```  
Optional parameter.  
If not set the standard wire object is used.
for ESP32 you can use one of the two wire objects, so you are able to work with up to 4 Sensors.  
For ESP8266 you may use different pin than the standard pins.  
if you have a compatible *software library* for wire, you can pass these object to TwoWire without needing change this library.  
You can drive this device in *fast wire mode* with ```wire.setClock(400000);``` instead of standard (100000);  
You may even switch this while running your code.  
