In order to setup STP with RYU, a simple modification to RYU has to be done:

ryu/ryu/lib/packet/bpdu.py:

```
# BPDU destination
#BRIDGE_GROUP_ADDRESS = '01:80:c2:00:00:00'
BRIDGE_GROUP_ADDRESS = '01:80:c2:00:00:0e'
```

### Topology
![](https://i.imgur.com/qWIypnx.png)
Source: 
https://osrg.github.io/ryu-book/en/html/spanning_tree.html