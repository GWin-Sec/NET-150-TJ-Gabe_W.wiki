### LAN/LAN-HUBS

* Devices on LAN can only communicate NIC-to-NIC
* NICs will only pay attention to packets with it’s own MAC address as the Destination MAC
* OR: Layer 2 Broadcasts with all FF’s in the Destination MAC
* LANs evolved from a linear setup to a star setup through hubs
* Hubs are layer 1 (physical) devices that just send all packets out all ports (DOES NOT INSPECT PACKET ADDR.)
* NICs will accept/discard the packets based on the MAC
### Switches 
* Most modern LANs use "switched-star" topology
* Switches are LAYER 2 DEVICES, and inspect packets for the MAC addresses
* Keep track of which MAC addresses are connected to which physical ports using a lookup table
* Switches have to create tables by watching packets for MAC addresses, and will flood the network with packets like a hub until the table is made 
<img width="1010" height="566" alt="image" src="https://github.com/user-attachments/assets/3050b896-dc24-4085-98e2-d9e3f9ecdf84" />

***

### Hubs vs. Switches
<img width="723" height="530" alt="image" src="https://github.com/user-attachments/assets/8fa32dbc-ce90-4bae-971e-2af3e19191fb" />

***
### ARP (Address Resolution Protocol)
* ARP allows computers to find a different computers MAC address by using their IP address, and linking it to a physical address
* When ARP is requested, the computer sends a broadcast message to the entire local network
### ARP Cache
* It is inefficient to broadcast for an IP multiple times
* OS can use ARP cache to store MAC address of recently resolved IPs