**Kill useless process that eats up CPU cycles.**

1st, stop both processes...
 ```java
/etc/init.d/wdmcserverd stop          <-- stops indexing service
/etc/init.d/wdphotodbmergerd stop     <-- stops thumbnail service
``` 

2nd, disable permanently...
```
update-rc.d wdphotodbmergerd disable
update-rc.d wdmcserverd disable
```