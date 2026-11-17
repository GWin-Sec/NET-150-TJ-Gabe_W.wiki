## IANA
* Internet Assigned Numbers Authority: Responsible for global coordination of IP addresses
* Divided into 5 Regions:
* AfriNIC: Africa Region
* APNIC: Asia/Pacific
* ARIN: North America
* LACNIC: Latin America and Carribean
* RIPE: Europe, Middle East, Central Asia

## Network-Based Defense Techniques
* Access Control
* Firewalls
* Intrusion Detection
* Intrusion Prevention
* Use network connections and routing devices to control access to a system

### Routers
* Can create routing rule to control which networks can communicate.
* Can create Access Control Lists (ACLs) to drop certain types of traffic

### NAT
* Translates private IPs in to public IPs when routing on the internet 
* Router translates private to public IP’s and keeps track of translation in a table

### Firewall
* Controls traffic flow in and out of a network

## Layer 4: Firewalls
* Rules are configured based on Layer 3
* IP addresses of both internal and external computers
* AND layer 4 port numbers, like port 80 (HTTP), 443 (HTTPS), 3389 (RDP), etc.

### Layer 7: Application Firewalls
* Newer type of firewall
* Is able to inspect everything in the packet, including data
* Can set rules on layer 3 and 4, but also: Info in the data like a URL or specific applications

## Intrusion Prevention (YEAAAAAAAAAAAAAAAAA)

### Intrusion Detection Systems (LET'S GOOOOOOO)
* Monitors network traffic for known attack patterns, and stores these patterns in a table that must be updated regularly
* Makes an alert to notify network admins when an anomaly is detected

### Intrusion Prevention System (IPS MENTIONED YEASSSSSSSSSSSSSSSSS)
* Is similar in method to an IDS, but instead takes action on the anomalies (can be prone to false positives, and can drop innocent packets)

### Signature-based IPS (WHAT A GREAT DAY FOR PREVENTION SYSTEMS AMIRIGHT)
* Can inspect packets for anomalies, and will aptly block known malicious activity

### Reputation-based IPS (YES)
* Holds and maintains a list of known "bad" IP addresses or domains
* Needs to be updated frequently, and can block traffic coming from those domains or IPs

### Anomaly-Based IPS (WOO)
* Inspects the flow of traffic for anomalous activity and can block hosts that it deems are "misbehaving"
* Generally uses machine learning for inspection, and takes time to refine itself

### Stealthwatch Anomaly IPS (FINALLY TALKING ABOUT IDS AND IPS :D)
* Anomaly-based IPS that sits on a network border, and blocks bots, spam engines, etc.
* Is able to defend against DOS attacks like other anomaly-based IPS
