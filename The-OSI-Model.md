# The OSI Model

| Layer        | Purpose                                                                              |
|--------------|--------------------------------------------------------------------------------------|
| Application  | To allow access to network resources.                                                |
| Presentation | To translate, encrypt, and compress data.                                            |
| Session      | To establish, manage and terminate sessions.                                         |
| Transport    | To provide reliable process-to-process message delivery and error recovery.          |
| Network      | To move packets from source to destination: to provide inter-networking.             |
| Data Link    | To organize bits into frames; to provide hop-to-hop delivery.                        |
| Physical     | To transmit bits over a medium: to provide mechanical and electrical specifications. |

![](https://github.com/techy2001/refactored-journey/raw/main/assets/images/osilayers.png)

## **Device Connections**

***

### Physical (Bits)

**Device**

An individual device on the network. This can be anything from a Desktop computer to a Printer or Photocopier.

**Network Interface Card (NIC)**

The Network Interface Card houses the Ethernet port(s). Every Network Interface Card has it's own unique MAC Address which no other NIC has. Connects with Ethernet into a wall jack which later connects to a patch panel.

***

### Data Link (Frames)

**Patch Panel**

A Patch Panel is used to organize connected Ethernet cables acting as an intermediary.

**Switch**

A Switch takes all of the Ethernet connections and connects them together as a Local Area Network (LAN) allowing all connected devices to communicate with each other. Manages packets to and from network devices.

**Router**

A Router takes connections to the switches and allows communication to other Routers, allowing multiple local networks to communicate with each other.

***

### Network (Packets)

The network layer provides services which allow end devices to exchange data.

The network layer performs four basic operations:
- Addressing end devices
- Encapsulation
- Routing
- De-encapsulation

**IP Encapsulation**

IP Encapsulates the transport layer's segment and gives it an IP Header turning into a packet. It can either use IPv4 or IPv6. The packet will be examined by layer 3 devices as it crosses the network.

IP is meant to have low overhead and can be described as:

* **Connectionless**

IP does not need a connection to be established before sending the packets. There is no control information required such as synchronizations or acknowledgements. The destination will simply accept the packet without extra checks. If another check is needed these can often be done at a different layer such as TCP at the transport layer.

* **Best Effort**

IP does not guarantee the packet will be successfully delivered. IP does not send or expect acknowledgements of a success.

* **Media Independent**

IP is unreliable:

It cannot manage or fix broken or missing packets.
It will not retransmit after any issues.
IP relies on other protocols to manage these.

IP is media independent:

IP does not care about the type of frame or data type at the lower layers.
IP an be sent over any transport media, copper, fibre, wireless, etc.

***

### Transport (Segments)

***

### Session

***

### Presentation

***

### Application (User Data)