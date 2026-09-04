### MAC Address
* NIC has a MAC address, 6 bytes (48 bits) long, or 12 hex digits
* Example: 33:c4:d8:90:e2:fb
* First 6 codes indicate vendor of the network interface (OUI)
* Last 6 values are unique numbers assigned by vendor
* Provide Layer 2 Addressing

### Hexadecimal
* Hex: A-F (0-9) Decimal: 10-15 (0-9)
* Base 16
* 8 bit byte equals pair of hex digits
* 0x3: 0x is the indicator

### IP Addressing
* MAC provides physical address for the NIC, but no information for the network location (or any location)
* IP addressing solves the issue of worldwide addressing
* THREE parts: Network ID (ZIP Code), Host ID (Street Address), and MAC Address (Unique to every network adapter)

### IP Address
* 32-bit number
* Displayed as 4 octets (8-bit numbers)
* A.K.A dotted decimal notation
* Includes BOTH HOST AND NETWORK ID
* Net ID is _always_ at the beginning of address, length varies from 8-30 bits. Host ID is what remains
* Subnet Mask tells how many bits are in the net ID (e.g. /24 means first 24 bits are Net ID)
* 129.170.0.0/16 means addresses can be assigned from 129.170.0.1 through 129.170.255.254
* You get less assignable IP addresses the higher your subnet mask number is

### Wireshark Network Analysis
* Popular network traffic capturing tool
* Captures all traffic to and from local host
* Will parse packet “headers” and display the info in an organized way
* Can filter results to show specific sessions, protocols, hosts etc.
<img width="717" height="403" alt="image" src="https://github.com/user-attachments/assets/9271d7d8-32c1-4f9b-86bc-a911e0a2b91b" />

