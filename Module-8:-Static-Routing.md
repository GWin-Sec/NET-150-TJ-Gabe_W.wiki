### Routers
* Routers are devices that transfer packets between networks
* IP network uses Net ID of the IP address to identify the specific network 
* Without routers, there would only be 1 code for the whole network
* Makes decisions based on the IP network addr. information in the packet
* Only needs to know the next router, not the whole path

### A Router Table Needs:
* Network Address
* Subnet Mask
* Next Hop
* Interface
* (Can also include distance (hops) and preference if there are more than 1 entry for the same route)

### Default Route
* Routers can add a default route that is used if the destination network is not in the table
* Commonly used to send all traffic to the ISP

### How Routing Tables are Built
* Direct Connection automatically adds it to the table
* Static means net admins can type them into the router config. (does not scale well)
* Dynamic uses protocols so that routers can send table info to their neighbors. 
* DIRECT in a routing table means it is directly connected to the destination
