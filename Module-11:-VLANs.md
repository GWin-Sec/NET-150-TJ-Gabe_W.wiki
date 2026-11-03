## VLANS
### What They Are
* A group of devices on one or more LANs that are configured to communicate as if they were attached to the same wire
* Because VLANs are based on logical instead of physical connections, they are extremely flexible
* VLANs define broadcast domains in a Layer 2 network
* VLANs reside on switches, and the VLAN can span across multiple switches
* Traffic cannot pass directly to another VLAN within the switch or between two switches
* For VLANs to talk to each other, they need to be routed through a router
* VLANs are often associated with IP subnetworks. For example, all of the end stations in a particular IP subnet belong to the same VLAN
### Types of Port Configs.
* Access: For end-devices, only assignable to 1 VLAN
* Trunk: Carries multiple VLANs and are used to CONNECT SWITCHES
* Trunk "tags" packets with a VLAN ID#
* ID#'s need to be consistent across switches