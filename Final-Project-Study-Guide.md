# Module 1

## LAN/LAN-HUBS

* Devices on LAN can only communicate NIC-to-NIC
* NICs will only pay attention to packets with it’s own MAC address as the Destination MAC
* OR: Layer 2 Broadcasts with all FF’s in the Destination MAC
* LANs evolved from a linear setup to a star setup through hubs
* Hubs are layer 1 (physical) devices that just send all packets out all ports (DOES NOT INSPECT PACKET ADDR.)
* NICs will accept/discard the packets based on the MAC
## Switches 
* Most modern LANs use "switched-star" topology
* Switches are LAYER 2 DEVICES, and inspect packets for the MAC addresses
* Keep track of which MAC addresses are connected to which physical ports using a lookup table
* Switches have to create tables by watching packets for MAC addresses, and will flood the network with packets like a hub until the table is made 
<img width="717" height="403" alt="image" src="https://github.com/user-attachments/assets/7420bc03-9649-4922-93de-eb9b83496df9" />

## Hubs vs. Switches
<img width="723" height="530" alt="image" src="https://github.com/user-attachments/assets/8fa32dbc-ce90-4bae-971e-2af3e19191fb" />

***
## ARP (Address Resolution Protocol)
* ARP allows computers to find a different computers MAC address by using their IP address, and linking it to a physical address
* When ARP is requested, the computer sends a broadcast message to the entire local network
### ARP Cache
* It is inefficient to broadcast for an IP multiple times
* OS can use ARP cache to store MAC address of recently resolved IPs


## MAC Address
* NIC has a MAC address, 6 bytes (48 bits) long, or 12 hex digits
* Example: 33:c4:d8:90:e2:fb
* First 6 codes indicate vendor of the network interface (OUI)
* Last 6 values are unique numbers assigned by vendor
* Provide Layer 2 Addressing

## Hexadecimal
* Hex: A-F (0-9) Decimal: 10-15 (0-9)
* Base 16
* 8 bit byte equals pair of hex digits
* 0x3: 0x is the indicator

## IP Addressing
* MAC provides physical address for the NIC, but no information for the network location (or any location)
* IP addressing solves the issue of worldwide addressing
* THREE parts: Network ID (ZIP Code), Host ID (Street Address), and MAC Address (Unique to every network adapter)

## IP Address
* 32-bit number
* Displayed as 4 octets (8-bit numbers)
* A.K.A dotted decimal notation
* Includes BOTH HOST AND NETWORK ID
* Net ID is _always_ at the beginning of address, length varies from 8-30 bits. Host ID is what remains
* Subnet Mask tells how many bits are in the net ID (e.g. /24 means first 24 bits are Net ID)
* 129.170.0.0/16 means addresses can be assigned from 129.170.0.1 through 129.170.255.254
* You get less assignable IP addresses the higher your subnet mask number is

<img width="775" height="690" alt="image" src="https://github.com/user-attachments/assets/de856644-7699-4864-8736-d5344c2b3875" />
<img width="844" height="541" alt="image" src="https://github.com/user-attachments/assets/9fa734b6-2b24-45db-aa05-43ce64c787fd" />
<img width="844" height="541" alt="image" src="https://github.com/user-attachments/assets/f2183da4-f339-4c42-be79-56bdce607b01" />
<img width="855" height="133" alt="image" src="https://github.com/user-attachments/assets/1296d892-8dc9-4a0f-9490-d405e17c8862" />
<img width="373" height="79" alt="image" src="https://github.com/user-attachments/assets/c09268a1-f640-4139-8ec5-5bcfe6706252" />

### CIA
* Confidentiality: Data should be accessible only to those with permission
* Integrity: The validity of the data should always remain unchanged. 
* Availability: Data should be accessible whenever necessary
* Firewalls can directly drop packets that don't align with created policies. 

### Creating a VLAN on a Switch
* First, open the switch and navigate to the "VLAN Database" in the switching tab
* Then, assign a Subnet ID# and a name for the subnet, then click add
* To assign a ethernet port to a subnet, choose either trunk or access as a port, then assign it the VLAN ID# that you want it to hold.
* Trunk and Access ports can be configured in the interface tab, and can be swapped between using the dropdown box located here:
<img width="531" height="201" alt="image" src="https://github.com/user-attachments/assets/1c343098-dfae-4c8c-9904-3ba7c44a9315" />

## Installing WLAN Steps
* Wireless Router: Navigate to config. page/GUI
* Internet Setup: Put the ROUTER IP ADDRESS FOR THE INTERNET IP ADDRESS
* Network Setup: PUT THE NETWORK ADDRESS UNDER THE "ROUTER IP" AREA
* Configure DHCP on the End Devices
* Configure a WLAN Adapter on the End Devices
* Connect the End Devices to the WLAN
* Profit

### Static Table Entry

* When using ip route (cisco CLI), the first IP address is the destination
* The second part is the subnet mask of the destination
* The third part is the nearest hop towards that network, if not directly connected
* I.e: 192.168.10.3 (<--Destination) 255.255.255.0 (<-- Subnet Mask) 10.10.10.0 (<-- Nearest hop towards the destination)

### Router to Router
* Copper Crossover between the routers
* Configure a subnet for the two routers (usually a /30 subnet)

## Troubleshooting

### Top Down
* Find the highest OSI layer still working

### Bottom - Down 
* Find the lowest OSI layer still working

### Divide and Conquer
* Isolate where the problem is and use another approach

### Follow the Path
* Start on one side and test each hop/connection along the path

### Spot the Differences
* Compare two given objects to check for variance

### Move the Problem
* Swap components to see if that fixes it

