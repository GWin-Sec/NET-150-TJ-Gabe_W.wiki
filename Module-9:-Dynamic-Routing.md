## Routing Tables
* Need to have a network address, subnet mask, next hop and interface at MINIMUM
* Could also contain distance and preference
### Static Tables
* Are entered manually by network admins into the router configuration
### Dynamic Tables
* Use protocols so that routers can send routing table info to neighbors

## Routing protocols
* Allow routers to "talk" with each other, and enables the automatic creation of tables
* Routers use them to send packets to one another regarding networks and accessing them
* IGP refers to the process running on routers INSIDE an organization's network
* EGP refers to the process running BETWEEN ROUTERS BORDERING DIRECTLY CONNECT ISP NETWORKS

### IGP
* Interior Gateway Protocol
* Within an organization; carries information about internal prefixes
* RIPv2, OSPF, ISIS
### EGP
* Exterior Gateway Protocol
* Conveys routing info between organizations
* De-coupled from the IGP
* BGP
* Scales to large networks, defines admin boundary, allows control reachability of prefixes, and connects multiple IGPs
* Enables are hierarchy

## Dynamic IGP Types
### Distance Vector (Like RIPv2)
* Routers send out broadcasts with their routing table
* Other routers listen and update their tables in response
* Tables are sent generally every 30-60 second
* Routing preference based only on Hops
* VERY EASY TO CONFIGURE, GOOD FOR SMALL NETWORKS
* HOWEVER, they are noisy, slow to converge, and don't scale well to large networks
## Configuring RIPv2
* ON CISCO ROUTERS:
* Enable RIP by using the router rip global config command
* R1(config)# router rip
* Instruct the router to use RIP v2 with the version 2 command
* R1(router-config)# version 2
* Tell RIP which connected networks to advertise by using one or more network commands
* R1(router-config)#network 192.168.1.0
### Link State IGP
* Alternative to protocols like RIP
* More popular method for IGP
* Routers figure out who neighbors are
* After initial convergence, just sends hellos and only updates with changes
* More advanced route-selection metrics
### OSPF
* Most popular IGP

