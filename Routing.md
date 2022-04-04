### Default Gateway

A Router or a Layer 3 Switch can act as a default gateway.

The purpose of a default gateway is firstly to allow communications between different sub-nets.

It also determines the best path between source and destination.

Features of a Default Gateway include:
- It must have an IP address within the LAN.
- It can accept data from the LAN and can forward data off of the LAN.
- It can route to other networks.

If a device has no default gateway or a bad default gateway it's traffic will be trapped within the LAN.

### A host routes to the default gateway.

The host will know it's default gateway (DGW) either statically or using DHCP (Dynamic Host Configuration Protocol) in IPv4.

IPv6 sends the DGW through a router solicitation (RS) or can be done manually.

### Routing

Every device which can use IPv4 will have a Routing Table.

It contains a list of all known network addresses and where to forward packets received.

The routing table has three types of route entries: directly connected networks, remote networks and a default route.
