## powerOn  
not needed for externally use.  
The sensor switches on automatically when a new measurement is started. 
This is done by hardware.  
Only needed before the command [```reset```](./reset)
```c++
bool powerOn();
```
-----------
##  result ```Boolean``` 
returns true if communication was successful.