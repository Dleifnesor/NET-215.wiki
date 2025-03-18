Quick explanation:

TCP has a 3-way handshake

first, the client that wants to connect to a server sends a [SYN] packet

Next, the server sends a [SYN, ACK] packet to acknowledge the synchronization

Then the Client sends a final [ACK] to start the session

if an application attempts to start a new session after a computer reboots, the 3-way handshake starts over again.

***

## Overview
Transmission Control Protocol (TCP) is a core Layer 4 protocol in the TCP/IP suite that provides **reliable, ordered, and error-checked** data transmission between applications. Unlike IP, which operates on a "best-effort" delivery model, TCP ensures data is received **completely, in order, and without duplication or loss**.

## TCP Features
- **Connection-Oriented:** Establishes a connection before data transfer using a **three-way handshake**.
- **Reliable Data Delivery:** Ensures all data is received and acknowledges receipt.
- **Error Checking & Correction:** Uses **sequence numbers and acknowledgments** to detect missing data and retransmit.
- **Flow Control:** Adjusts transmission rates using buffer sizes to prevent overwhelming the receiver.
- **Congestion Control:** Modifies sending rates to prevent network congestion.

## TCP Communication Process
### End-to-End Communication & Virtual Connections
TCP establishes a **virtual connection** between two applications before transferring data. IP handles the actual delivery, while TCP manages:
1. **Connection Establishment** – Using the **three-way handshake**.
2. **Data Transfer** – Ensuring complete and ordered delivery.
3. **Connection Termination** – Graceful session shutdown using **FIN and ACK messages**.

## Understanding the TCP Header
### Key TCP Header Fields
| Field | Size (bits) | Description |
|-------|------------|-------------|
| **Source Port** | 16 | Identifies the sending application |
| **Destination Port** | 16 | Identifies the receiving application |
| **Sequence Number** | 32 | Tracks order of transmitted data |
| **Acknowledgment Number** | 32 | Confirms received data |
| **Flags** | 6 | Controls TCP behavior (SYN, ACK, FIN, etc.) |

## TCP Flags
TCP uses **flags** in the header to manage connection states.
| Flag | Bit Position | Description |
|------|-------------|-------------|
| **URG** | 106 | Urgent data pointer is valid |
| **ACK** | 107 | Acknowledgment field is valid |
| **PSH** | 108 | Push function (deliver immediately) |
| **RST** | 109 | Reset the connection |
| **SYN** | 110 | Synchronize sequence numbers (handshake) |
| **FIN** | 111 | Terminate the connection |

## TCP Three-Way Handshake
The handshake ensures both sender and receiver establish a reliable connection.
1. **SYN (Synchronization)** – The client requests a connection, sending an **initial sequence number**.
2. **SYN-ACK (Synchronization + Acknowledgment)** – The server acknowledges receipt and sends its own sequence number.
3. **ACK (Acknowledgment)** – The client confirms receipt, establishing the connection.

### Example of Handshake:
| Step | SEQ # | ACK # | Description |
|------|------|------|-------------|
| SYN | 0 | 0 | Client requests connection |
| SYN-ACK | 0 | 1 | Server acknowledges and requests connection |
| ACK | 1 | 1 | Client confirms connection |

## TCP Connection Termination
A TCP connection ends using a **four-step termination process**:
1. **FIN** – The initiating device requests termination.
2. **ACK** – The other device acknowledges.
3. **FIN** – The receiving device also requests termination.
4. **ACK** – Final acknowledgment to close the connection.

## TCP Sequence Numbers
TCP assigns **32-bit random sequence numbers** to each session. 
- **Why random?** To prevent attacks like session hijacking.
- **How does it work?** Each data byte has a sequence number; acknowledgments track received data.

### Sequence Number Example:
- Initial SEQ = **500**
- Data Sent = **2960 bytes**
- ACK sent = **3460** (500 + 2960)

## Sequence and Acknowledgment Tracking
- TCP tracks **bytes**, not packets.
- **Acknowledgments** confirm received bytes and request the next expected byte.
- **Retransmission:** If an ACK isn’t received, TCP **re-sends** the missing data.

## TCP in Wireshark
- **Wireshark captures TCP sequences** but displays **Relative Sequence Numbers** (SEQ starts at 0 for readability).
- **Example:**
  - **Packet 57:** Client sends **SYN, SEQ = 4084793652**
  - **Packet 58:** Server replies with **SYN-ACK, SEQ = 3363835525, ACK = 4084793653**
