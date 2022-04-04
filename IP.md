### Public Addresses

Public IPv4 addresses are global routed between Internet Service Provider routers.

### Private Addresses

Private IPv4 addresses are used by smaller networks such as individual homes or companies.

These are not unique and many networks will use the same set of IP addresses.

As such these addresses cannot be used online.

The main possible private addresses:
| Used Bits | Address Range                 |
|-----------|-------------------------------|
| 8 bits    | 10.0.0.0 - 10.255.255.255     |
| 12 bits   | 172.16.0.0 - 172.31.255.255   |
| 16 bits   | 192.168.0.0 - 192.168.255.255 |

### Loopback Addresses

Always seen as the same device. 127.0.0.1 to 127.255.255.254 /8

Used to check if TCP/IP is operational.

### Link-Local Addresses

Used by Windows DHCP when no DHCP servers are available. 169.254.0.1 to 169.254.255.254 /16

Not usable as it's own IP address typically.

### Legacy Classful Addressing

| Class   | Address Range                  | Purpose               |
|---------|--------------------------------|-----------------------|
| Class A | 0.0.0.0 to 127.0.0.0       /8  |                       |
| Class B | 128.0.0.0 to 191.255.0.0   /16 |                       |
| Class C | 192.0.0.0 to 233.255.255.0 /24 |                       |
| Class D | 224.0.0.0 to 239.0.0.0         | Multicasting          |
| Class E | 240.0.0.0 to 255.0.0.0         | Reserved for Research |

Wasted many IPv4 addresses, systems have moved on to classless addressing ignoring the class structure.

### Assignment of IP Addresses

The Internet Assigned Numbers Authority (IANA) manage and allocate IPv4 and IPv6 addresses to 5 Regional Internet Registries (RIRs).

These companies sell IP Addresses to individuals and companies.

## Large Networks

A problem with large broadcast domains is that so many broadcasts will lead to higher CPU load on all connected devices.

The easiest solution to this issue is splitting the network into segments, in order to cap the amount of range any individual broadcast can have.

This splitting of networks into smaller segments is called subnetting.

Dividing a network address range of say 172.16.0.0/16 into two smaller subnets of 172.16.00/24 and 172.16.1.0/24 can halve the amount of broadcast interference that any devices on either network will need to deal with.

Networks can be split by methods such as Location, Function or Device Type.

#IP Packets

The network header has many purposes:

- It ensures the packet is sent in the correct way to the destination.
- The information contained is used by all layer 3 devices that handle the packet.

### IPv4 Packet Header

IPv4 is the main communication protocol for the network layer.

The IPv4 header has a few characteristics:

- It is stored in binary.
- It contains many fields of information.
- The diagram is read left to right 4 bytes per line.
- The most important fields are the source and destination.

![](https://github.com/techy2001/refactored-journey/raw/main/assets/images/ipv4header.png)

IPv4 has three major limitations:

- IPv4 address depletion - It is easy to run out of available addresses.
- Lack of end-to-end connectivity - Private addressing and NAT were created to prevent running out of addresses, however this means that many private addresses need to route through fewer public addresses which can cause issues.
- Increased network complexity - NAT and complex subnets lead to complicated networks which are hard to understand and require more systems to maintain their quantity. This creates higher network overhead.

#### NAT
NAT is used to take all of the traffic coming from any private addresses and route this traffic into one public address.

### IPv6

IPv6 was designed by the Internet Engineering Task Force (IETF).

It overcomes the main limitations of IPv4.

The primary benefits include:

- **Increased address space** - Due to being 128 bit addresses rather than 32 bits, IPv6 has a monumental number of addresses available.
- **Improved packet handling** - The header is simpler with fewer fields.
- **Eliminates the need for NAT** - Due to the obscene number of addresses, private networking is unneeded as every device can have it's own IP Address without any need for public and private addresses as every device can have it's own address on the planet without any overlap.

| Function                 |                                                            |
|--------------------------|------------------------------------------------------------|
| Version                  | IPv4 0100 or IPv6 0110                                     |
| Traffic Class            |                                                            |
| Payload Length           |                                                            |
| Next Header              | Indicates the type of data being transferred               |
| Hop Limit                | The time to live of a packet, gets killed if it gets lost. |
| Source IPv6 Address      | Source Address                                             |
| Destination IPv6 Address | Destination Address                                        |