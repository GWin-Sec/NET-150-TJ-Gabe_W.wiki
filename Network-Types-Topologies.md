Network Scales (Smallest to Largest)
* Nanoscale
* Near-field (NFC)
* Body (BAN)
* Personal (PAN)
* Near-me (NAN)
* Local (LAN)
* Campus (CAN)
* Metropolitan (MAN)
* Regional (RAN)
* Wide (WAN)


***

### Bus Topology
* Common in original Ethernet networks that used coaxial cable
* The cable would string one device to the next
* Pros:
> * Simple
> * Used less cable
* Cons:
> * If there is a cable break the whole network is down
* 10BASE2 - BNC connectors went up to 185 meters

***
### Ring Topology
* Not commonly used on traditional LANs
* May be found in factories and other specialized networks
* Pros:
> * Every system gets their turn!
> * No collisions and predictable
* Cons:
> * Many systems are often idle, so…
> * Can be inefficient on “bursty” nets

***
### Mesh Topology
* Network devices are heavily interconnected
* Pros:
> * Highly Redundant Paths
> * “Fault Tolerant”
> * Network stays up if a cable fails
* Cons:
> * Complicated cabling…
> * and lots of it (expensive)
> * Does not “scale” well
> * Imagine 500 devices!

***
### Star Topology
* Very common in modern LANs
* Pros:
> * Cable break only affects on node!
> * Nodes don’t have to share cable to central device
* Cons:
> * Uses lots of cabling
> * If central device fails, network is down

***
### Star-Mesh Hybrid Topology
* In the modern Enterprise Network – we see a Star-Mesh Hybrid
* Balance of efficiency and redundancy
* Star is used to connect user devices
* But backbone devices are meshed