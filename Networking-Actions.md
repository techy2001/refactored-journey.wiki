# Networking Commands

### Ping

`ping` is used to send a small packet of data to the selected IP Address.

This is used to test if a device is active on the network, giving an error if not.

It will keep track of the packets sent, received and the amount of packet loss.

![](https://github.com/techy2001/refactored-journey/raw/main/assets/images/ping.PNG)

### IPConfig

`ifconfig` is used instead on Linux.

`ipconfig` is used to find the current devices IP Addresses, as well as some information about the network.

Local IP Addresses start with either: 192, 10, or 172.

![](https://github.com/techy2001/refactored-journey/raw/main/assets/images/ipconfig.PNG)

### Get Netadapter (Powershell)

`get-netadapter` the network adapter properties.  
`get-netadapter | select *` selects all available data.

### ARP 

ARP is used to display and/or modify the Address Resolution Protocol (ARP) cache.

#### Display the ARP table

The command `arp -a` can be used to show the ARP table.

![](https://github.com/techy2001/refactored-journey/raw/main/assets/images/arpa.PNG)

#### Wipe the ARP cache

The command `arp -d` can be used to wipe the ARP table.

![](https://github.com/techy2001/refactored-journey/raw/main/assets/images/arpdfail.PNG)

It requires admin permissions and does not give feedback when successful.

![](https://github.com/techy2001/refactored-journey/raw/main/assets/images/arpd.PNG)


# Tools

### Ethernet Properties (Windows)

Found in Network & Internet Settings, in Change adapter options.

Allows you to change the settings on each network adapter, including changing the IP.

IP is normally assigned to the device by a DHCP server.

![](https://github.com/techy2001/refactored-journey/raw/main/assets/images/ipchange.PNG)