### What I Did
* I used packet tracer to configure a static route between different routers


### Useful Commands
* Show ip route (cisco CLI)



### Issues (N/A)

### Static Table Entry

* When using ip route (cisco CLI), the first IP address is the destination
* The second part is the subnet mask of the destination
* The third part is the nearest hop towards that network, if not directly connected
* I.e: 192.168.10.3 (<--Destination) 255.255.255.0 (<-- Subnet Mask) 10.10.10.0 (<-- Nearest hop towards the destination)