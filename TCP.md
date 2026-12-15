# TCP Connection and Network Data Flow

TCP communication depends on the full network stack. Data moves through
multiple layers, starting with physical signals and ending at application
protocols such as HTTP.

## 1. Physical Medium - Layer 1

At the lowest level, network devices transmit electromagnetic signals:

| Medium | Signal Type |
|---|---|
| Copper Ethernet or DSL | Electrical voltage changes |
| Fiber optics | Light pulses |
| Wireless networks | Radio waves |

- `1` is commonly represented by a high or detected pulse.
- `0` is commonly represented by a low or undetected pulse.

### Ethernet Example

1. The computer sends electrical pulses through an Ethernet cable.
2. The pulses represent binary data.
3. A switch or router receives and forwards the data toward the destination.

> **Question 1:** What are three physical media used to transmit network
> signals?

## 2. Encoding Data - Layer 2

The Data Link Layer organizes transmitted bits into frames.

A frame typically:

- Groups binary data into smaller units.
- Includes source and destination MAC addresses.
- Contains error-checking information, such as an Ethernet Frame Check Sequence.

Ethernet uses standards such as IEEE 802.3 on wired networks. Wi-Fi uses
standards such as IEEE 802.11 on wireless networks.

| Address or Identifier | Scope | Analogy |
|---|---|---|
| MAC address | Local network segment | Apartment or building access address |
| IP address | Logical network destination | Street and city |
| TCP/UDP port | Application or service on a host | Apartment number |

> **Question 2:** What are the two main purposes of a frame's MAC addresses?

## 3. Routing Across Networks - Layer 3

The Network Layer determines how data moves toward a destination:

1. An IP packet carries the TCP segment.
2. The packet is wrapped inside a Data Link frame.
3. The frame is delivered to the local router or gateway.
4. Routers examine the destination IP address and forward the packet.
5. The packet may pass through multiple routers before reaching its
   destination.

The addressing model can be compared to postal addressing:

- MAC address: local or building-level delivery.
- IP address: host or network-level destination.
- Port: specific application or service on the destination host.

> **Question 3:** What is the function of a router in IP routing?

## 4. Establishing the TCP Connection - Layer 4

TCP establishes a reliable connection with a three-way handshake:

| Step | Segment | Meaning |
|---|---|---|
| 1 | `SYN` | The client requests a connection and provides an initial sequence number |
| 2 | `SYN-ACK` | The server acknowledges and provides its own initial sequence number |
| 3 | `ACK` | The client acknowledges the server's sequence number |

Each TCP segment is placed inside an IP packet, which is then placed inside a
frame for delivery across the physical network.

> **Question 4:** What are the three segments exchanged during a TCP
> three-way handshake?

## 5. Transferring Application Data

After the TCP connection is established:

1. The application creates HTTP or another application-layer message.
2. TCP divides the data into segments and assigns sequence numbers.
3. IP packets carry the TCP segments across the network.
4. Frames carry those packets over the local physical network.
5. The destination TCP implementation reassembles the stream.
6. The application processes acknowledgments and application data.

TCP uses acknowledgments and sequence numbers to detect missing, duplicated,
or out-of-order data.

> **Question 5:** Which layers work together to carry an HTTP request over
> a TCP connection?

## TCP as a Phone Call Analogy

| TCP Step | Phone Call Analogy |
|---|---|
| `SYN` | The caller dials the destination |
| `SYN-ACK` | The other person answers |
| `ACK` | The caller confirms that the conversation can begin |
| Data transfer | Both participants exchange messages |

The analogy is useful for the handshake, but a real TCP connection uses
sequence numbers, acknowledgments, flow control, and congestion control.

## Putting It All Together

### Loading `google.com`

1. The laptop creates a TCP `SYN` segment.
2. TCP places the segment inside an IP packet.
3. Ethernet or Wi-Fi frames carry the packet over the local network.
4. The router forwards the packet across the internet using IP routing.
5. Google's server responds with `SYN-ACK`.
6. The laptop sends `ACK`, completing the three-way handshake.
7. HTTP starts exchanging application data over the established TCP connection.

The complete process uses electrical signals, light pulses, or radio waves.
Local connections can establish in milliseconds, but internet round trips
depend on network distance and congestion.

## Summary

| Layer | Primary Responsibility |
|---|---|
| Physical | Transmit raw electrical, optical, or radio signals |
| Data Link | Frame local data and identify devices with MAC addresses |
| Network | Route packets using IP addresses |
| Transport | Establish TCP connections and reliably deliver byte streams |
| Application | Exchange application protocols and data, such as HTTP |
