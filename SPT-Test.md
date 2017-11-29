### Setup 
In order to setup STP with RYU, a simple modification to RYU has to be done edit `ryu/ryu/lib/packet/bpdu.py`:

```
# BPDU destination
#BRIDGE_GROUP_ADDRESS = '01:80:c2:00:00:00'
BRIDGE_GROUP_ADDRESS = '01:80:c2:00:00:0e'
```
Re-install ryu
```
python setup.py install
```

### Run
Run mininet script and RYU:
```
./fattree.py
ryu-manager ryu.app.simple_switch_stp_13
```

Wait until STP has converged (30 secs cca.)

Start infinite ping between h001 and h008:
```
mininet> xterm h001
...
ping 10.0.0.8
```
Now shut links in mininet like this:
```
mininet> link s2001 s3001 down 
```

Watch as the ping stops and comes back up after few seconds.
We measured this time accross multiple scenarios, and we always got time bigger than 30 seconds.

|  Scenario |  Switch down  | Time for convergence [s] |  
|---|---|---|
| 1  |  2001 | 32.55  |  
| 2  |  2001, 1003 |  33.67 |  
| 3  | 2001, 1003, 2008  |  34.23 |  



### Topology
![](https://i.imgur.com/qWIypnx.png)
Generated using: http://demo.spear.narmox.com/app/?apiurl=demo#!/mininet

### Sources: 
https://osrg.github.io/ryu-book/en/html/spanning_tree.html