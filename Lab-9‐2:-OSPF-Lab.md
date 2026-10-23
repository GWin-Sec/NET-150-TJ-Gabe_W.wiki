### What I Did:
* I configured my routers to use OSPF, and used the relevant commands to relay the information to other routers. 

### Problems (N/A)

### Useful commands
* en
* config t
* show ip ospf neighbor
* show ip route ospf 1 
* router ospf 1

### How to Network OSPF (Cisco Edition):
* First, get into config mode on the router CLI using "en" and "config t"
* Next, enable OSPF by typing "router ospf 1"
* Then, use the format of: network (directly connected network) (wildcard mask) (area) to chart the infomation
* Always make sure ports are on