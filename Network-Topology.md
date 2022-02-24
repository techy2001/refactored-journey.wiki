# Types of Network Connections
#### Point to Point
Point to Point connections are dedicated links between two devices.  
These links allow full bandwidth between these devices.  
#### Multi-point
Multi-point connections allow multiple devices to share a single link.  
Capacity is either managed by taking turns or by sharing bandwidth.  



# Network Topology
Network Topology refers to the hardware layout of a network, and how it connects it's devices.  
There are four basic topology, which can be used on their own or together:
* Mesh
* Star
* Bus
* Ring



### Mesh
Mesh topology work by connecting every device on the network through a point to point connection.
 
Advantages:
* Every device will have full bandwidth available to every other device.
* Increased security due to individual connections.

Disadvantages:
* Sheer amount of cables required, raising exponentially per device.
* Many ports required to handle so many connections.
* Obscene cost on large networks.

Use cases:
* Telephone Regional Offices.



### Star
Star topology work by having a dedicated connection from every device to a central control device (hub) using point to point.  
Devices are not connected to each other at all and communicate through the hub.
 
Advantages:
* Price scales well with scale.
* A single link failure has no impact on the overall network.

Disadvantages:
* Dependant on the hub being operational, all or nothing fail state.

Use cases:
* Local Area Networks.



### Bus
Bus topology uses a multi-point connection through all devices.  
This connection uses one backbone cable, with devices connected with a drop line cable which taps into the backbone cable.
 
Advantages:
* Easy to install.

Disadvantages:
* Signal gets weaker as it goes along the cable.
* Difficult to identify location of faults.
* An issue with the backbone cable kills the entire network.



### Ring
Ring Topology connect each device to two adjacent devices in a point to point ring.  
The signal is passed around the ring in one direction until reaching it's destination.  
Each device in the ring uses a repeater to regenerate the signal and pass it along.
 
Advantages:
* Easy to install.

Disadvantages:
* A break in the ring can cause the entire network to fail.
