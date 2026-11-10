## Wireless Networks

### Benefits
* Increased mobility
* Easier to scale
* Easier to install
* Cost effective for use in areas that are difficult to wire

## IEEE 802.11 WLAN standard
* Defines:
* Physical layer
* Moving data through the air
* MAC layer
* Layer 2 addressing and collision avoidance

### Physical Layer Technologies
* DSSS - Direst Sequence Spread Spectrum
>* 802.11 b 
* FHSS - Frequency Hopping Spread Spectrum (Not widely Used)
* OFDM - Orthogonal Frequency Division Multiplexing
>* 802.11a/g/n
* Infrared (specific use cases)

## Wireless Management Protocols
* Authentication
* Association
* Data Delivery
* Privacy

## Access Points
* Are transceivers that interconnect data from the WLAN to the wired network
* Direct Control: Singular AP's that are configured independently (Fat AP) and suit small business/home best
* Controller-Based: AP's get config. from a central controller
* Controller is a hardware appliance OR a VM in the data center
* Good for multi-AP deployments (WIDELY USED)
* Known as Thin AP's 
* Cluster is a newer method where AP's connect to each other over a network to form a mesh
* 1 configuration on an AP is distributed to others, and doesn't need a controller
* Controller-Less uses AP's that get their config from a cloud service 
* Managed through an admin portal
* Increasingly popular

### SSID
* Basically the "name" of a wireless network
* Access point uses the SSID to determine if the client is allowed to become a network of the wireless network
* ASSOCIATION is the term used to describe wireless connections that have been obtained
* Are like a VLAN for WLANs

## Wi-Fi Channels
* Most Wifi channels operate at 2.4GHz
* There are 11 Channels each 20MHz wide and only 100MHz of bandwidth is available 
* To get 11 Channels to fit, each channel's center is spaced 5 MHz from adjacent channels
* This means 1, 6 and 11 really become the only usable channels 

### Security 
* Wi-Fi Protected access (WPA2), which provides Auth. and Encryption
* Uses a PSK or Enterprise credentials 

### Wireless Standard Table
<img width="1033" height="413" alt="image" src="https://github.com/user-attachments/assets/804def6d-53be-43be-ab93-3e696ca42a39" />
