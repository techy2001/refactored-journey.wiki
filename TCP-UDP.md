#### TCP
- Reliable
- Connection Oriented
- Awaits acknowledgements from receiver.
- Reorders data that arrives out of order.
- Sends data at the ideal rate for the receiver.
- Important for data that requires to arrive completely intact.

#### UDP
- Unreliable
- Connectionless
- Best Effort, does not double check and await acknowledgements.
- Delivers segments for the appropriate applications with very little overhead and data checking.
- Used for cases where the data is minimal and speed is vital, such as Voice over IP.

These do not care about anything happening below or above the transport layer.

The transport layer tracks individual "conversations" ensuring packets reach the correct applications.

Responsible for segmenting and reassembling segments.