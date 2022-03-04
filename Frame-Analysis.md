# Frame Analysis

Frames sent and received over the network can be caught and analyzed using Wireshark.

You can specify a specific interface to catch frames from.

![](https://github.com/techy2001/refactored-journey/raw/main/assets/images/sharksetup.png)

These frames will then show up in the Wireshark window, including all of their included data.

![](https://github.com/techy2001/refactored-journey/raw/main/assets/images/pingshark.png)

Each frame features 7 segments, however only 4 of those are visible in Wireshark.

| Preamble | Start of Frame | Destination Address | Source Address | Type    | Data          | Frame Check Sequence |
|----------|----------------|---------------------|----------------|---------|---------------|----------------------|
| 7 Bytes  | 1 Byte         | 6 Bytes             | 6 Bytes        | 2 Bytes | 46-1500 Bytes | 4 Bytes              |

Only the Destination Address up to the Data will be visible in Wireshark.

![](https://github.com/techy2001/refactored-journey/raw/main/assets/images/sharkframe.png)

The Destination and Source Addresses are specifically the MAC Addresses of the destination and source network interface cards.

![](https://github.com/techy2001/refactored-journey/raw/main/assets/images/framedest.png)
