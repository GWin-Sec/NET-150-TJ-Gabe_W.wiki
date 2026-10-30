## What I Did
* I created a DHCP server so that PCs could receive IP configs upon entering a network. Then, I added packet sniffers to intercept traffic between the PC and the routers, as well as the traffic between the server and the router. 

## Issues
* Make sure router ports are on
* Sniffers use copper CROSS-OVER to connect sniffers
## Useful Commands
* (IN CISCO ROUTER CLI)
* ip dhcp exluded-address: excludes a singular IP address, usually for the default gateway.
* ip dhcp excluded-address [ip address start] [ip address end]: Excludes a range of IP addresses
* ip dhcp pool [pool name]: Defines the DHCP network
* network [network address] [subnet mask]: Defines the network
* dns-server [ip addr.]: Assigns a DNS server for the IP configuration
* show ip dhcp pool: displays the network info

## How to set up a sniffer
* Drag the sniffer into the workspace
* Then, connect a switch to the sniffer using straight-through cable
* If you have two sniffers, connect them with cross-over cable
* Connect a sniffer to the router
* Configure the sniffer(s) ports and packet filters as needed.

## Reflection
* A company may want sniffers on a network to track things like internet usage and bandwidth usage
* A company would also want sniffers to detect anomalous internet traffic like unauthorized accesses, or suspicious data transfers from attackers.