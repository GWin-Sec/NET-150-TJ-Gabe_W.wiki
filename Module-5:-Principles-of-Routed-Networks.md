### Subnet Overview
<img width="815" height="428" alt="image" src="https://github.com/user-attachments/assets/3e5c976a-c237-4893-8f8e-6dfbb7d60ceb" />

* Routers have multiple NICs to move data between separate networks
* Routers can connect 

### Part 2 Issue
<img width="860" height="428" alt="image" src="https://github.com/user-attachments/assets/9c64d3e6-96b8-460b-a0d4-913458c5d499" />

* PCs cannot ping across networks because they don't know the IP address.

### Routing Tables
* Keeps track of the network address, interface and hop count, and matches it to its table

### Cisco IOS
* Cisco Internetworking Operating System
* Used on most cisco switches and routers
* Some security appliances use a Linux-derived OS instead of Cisco IOS
* Many cisco devices will generally have GUI support, net admins tend to use the CLI

### Cisco Config File
* Are essentially a big text file
* When you enter a configuration command, you are really just adding, removing, or editing a line in that file
* Essentially two versions of the file
>* Startup-config: This is the last version that was saved. If the router/switch was restarted, this is the config that would load
>* Running-config: This is the version of the config currently running in memory. It has all of the config changes made at the command line since it was last saved.
* To save running-config:
>* Command is: copy running-config startup-config (or abbreviated)
>* Copy run start

### CIOS Command Modes
<img width="907" height="449" alt="image" src="https://github.com/user-attachments/assets/d5bf63df-682e-41df-be06-8f35bf34974d" />

### Access Methods
<img width="921" height="555" alt="image" src="https://github.com/user-attachments/assets/b0b3ae31-b93e-4166-a37e-bfaa79cb1eb6" />
