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