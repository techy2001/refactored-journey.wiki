Sequence number increments by the number of bytes transmitted.

### TCP
- Reliable
- Awaits acknowledgements from receiver.
- Reorders data that arrives out of order.
- Sends data at the ideal rate for the receiver.
- Important for data that requires to arrive completely intact.
- Connection Oriented, Establishes a session - a permanent connection between the the source and destination before any traffic is sent.
- Ensures reliable delivery, any data that is missed or corrupted will be resent.
- Supports flow control, can send data at a slower rate to ensure proper delivery.

![](https://github.com/techy2001/refactored-journey/raw/main/assets/images/tcpheader.png)

| TCP Header Field       | Description                                                         | Bits    |
|------------------------|---------------------------------------------------------------------|---------|
| Source Port            | The source application by port number.                              | 16 bits |
| Destination Port       | The destination application by port number.                         | 16 bits |
| Sequence Number        | Used to reassemble the segment.                                     | 32 bits |
| Acknowledgement Number | Indicates the data has been received and the next byte is expected. | 32 bits |
| Header Length          | Contains the length of the TCP header.                              | 4 bits  |
| Reserved               | A field reserved for future use.                                    | 6 bits  |
| Control bits           | Includes the flags and such to indicate the segment's purpose.      | 6 bits  |
| Window size            | Indicates the amount of bytes which can be accepted at once.        | 16 bits |
| Checksum               | A field used for error checking of data and segment header.         | 16 bits |
| Urgent                 | Indicates if the data contained is of high importance.              | 16 bits |

**Example Applications**
- FTP
- HTTP
- SMTP (Email)
- SSH

### UDP
- Unreliable, lost segments are not resent.
- Connectionless, no sessions are established.
- Best Effort, does not double check and await acknowledgements.
- Delivers segments for the appropriate applications with very little overhead and data checking.
- Used for cases where the data is minimal and speed is vital, such as Voice over IP.

![](https://github.com/techy2001/refactored-journey/raw/main/assets/images/udpheader.png)

| UDP Header Field       | Description                                                         | Bits    |
|------------------------|---------------------------------------------------------------------|---------|
| Source Port            | The source application by port number.                              | 16 bits |
| Destination Port       | The destination application by port number.                         | 16 bits |
| Length                 | Contains the length of the UDP header.                              | 16 bits |
| Checksum               | A field used for error checking of data and segment header.         | 16 bits |

**Example Applications**
- DHCP
- DNS
- SNMP
- TFTP
- VoIP
- Video conferencing

### Transport layer
These do not care about anything happening below or above the transport layer.

The transport layer tracks individual "conversations" ensuring packets reach the correct applications.

Responsible for segmenting and reassembling segments.