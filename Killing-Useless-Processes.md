###How to Kill the Useless Processes That Eat Up CPU Your Cycles

To make your WD My Cloud run as fast as possible, you should permanently disable the two process that bring this NAS to it's knees: *indexing service* and *thumbnail service*. 


####1st, stop both processes...
 ```java
/etc/init.d/wdmcserverd stop          <-- stops indexing service
/etc/init.d/wdphotodbmergerd stop     <-- stops thumbnail service
``` 

####2nd, disable permanently...
```
update-rc.d wdphotodbmergerd disable
update-rc.d wdmcserverd disable
```