Enviroment install:
```
install.sh
```

Start mininet and POX
```
sudo mn --custom ~/ripl/ripl/mn.py --topo ft,4 --controller=remote --mac
~/pox/pox.py riplpox.riplpox --topo=ft,4 --routing=random --mode=reactive
```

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

---

### RIPL hack
Helper function:

ripl/ripl/dctopo.py
```
# name in form x_x_x
#              01234
def get_layer(name):
        core = 0
        agg = 1
        access = 2
        host = 3

        if name[0] is "4":
                return core

        if (name[4] is "1") and (name[2] is "0" or name[2] is "1"):
                return access

        if (name[4] is "1") and (name[2] is "2" or name[2] is "3"):
                return agg

        return host

...


    def layer(self, name):
        '''Return layer of a node

        @param name name of switch
        @return layer layer of switch
        '''
        #return self.node_specs[name]['layer']
        return get_layer(name)
```

---

After all problems we had, it was suggested that we try to downgrade mininet and use the 2.0.0 verion

However we had to modify the libopenflow on the like 2311 add:
```
    if buffer_id == -1:
        buffer_id = 0
```

... not sure if this hack is OK, but after this, the `mininet> pingall` works OK