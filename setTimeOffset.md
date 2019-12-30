## setTimeOffset
---------
increase or decrease the estimated conversion times of the  next measurements.

--------
```C++
  void setTimeoffset(int Offset);
```
### ```Result void```
no physsically access to *wire* required.

-----

Negative values decreases the the conversion time, positve values increases this value.  
The conversion time itself is not changed, so a repeated call will not change the value further.
To reset this value (to default= 0) call ```setTimeOffset(0);```.



---------------------
### Explaination