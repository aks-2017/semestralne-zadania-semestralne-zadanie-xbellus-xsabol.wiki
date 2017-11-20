Starting floodlight (http://localhost:8080/ui/pages/topology.html):
```
java -jar target/floodlight.jar
```

Shutdown switch or link:
```
mininet> switch s1 {start | stop} 
mininet> link end1 end2 {up | down}
```

Resources:
- http://csie.nqu.edu.tw/smallko/sdn/sdn.htm