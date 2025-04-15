## DHCP Overview

> **Dynamic Host Configuration Protocol** assigns:
- IP Address
- Subnet Mask
- Default Gateway
- DNS Server

> Clients (e.g., your phone on café Wi-Fi) use DHCP automatically.

---

## DHCP Transport Layer

| Element       | Value     |
|---------------|-----------|
| Protocol      | UDP       |
| Server Port   | 67        |
| Client Port   | 68        |

> DHCP does **not** use ephemeral ports.

---

## DHCP Phases

### Initialization (DORA)

| Step    | Direction        | Description                              |
|---------|------------------|------------------------------------------|
| Discover | Client → Server | Client requests a DHCP server            |
| Offer    | Server → Client | Server proposes IP lease and config      |
| Request  | Client → Server | Client accepts a specific offer          |
| Ack      | Server → Client | Server confirms lease                    |

This 4-step handshake is known as **DORA**.

---

### Why Not Just 2 Steps (DO)?

- Multiple DHCP servers may respond.
- **Request/Ack** ensures:
  - IP lease is **confirmed**
  - Server doesn’t assign same IP to others
  - Prevents **spoofing** and **DoS attacks**

---

## DHCP Renewal & Rebinding

| Phase     | Default Time   | Description                                                             |
|-----------|----------------|-------------------------------------------------------------------------|
| Renewal   | 50% of lease    | Client unicasts a request to the original DHCP server (T1)              |
| Rebinding | 87.5% of lease  | Client broadcasts to any DHCP server if original server is unresponsive (T2) |
| Expiration| 100%            | Lease expires. Client must start discovery again                        |

---

## DHCP Packet Breakdown (DORA)

### Discover Packet

| Layer | Source         | Destination              |
|-------|----------------|--------------------------|
| 2     | Client MAC     | FF:FF:FF:FF:FF:FF         |
| 3     | 0.0.0.0        | 255.255.255.255          |
| 4     | UDP 68         | UDP 67                   |

> “Shout into the wilderness” – client doesn’t yet know its IP or network.

---

### Offer Packet

| Field               | Value                          |
|---------------------|--------------------------------|
| Source MAC/IP       | DHCP Server (e.g. 192.168.1.5) |
| Destination MAC/IP  | Client MAC / Offered IP (e.g. 192.168.1.10) |
| UDP Ports           | 67 → 68                        |
| Payload             | Offer with IP, mask, router, DNS |

---

### Request Packet

- Still comes from IP **0.0.0.0**
- Client signals intent to use the offered IP

---

### Acknowledge Packet

- Final confirmation from the server
- Client officially receives and uses the IP

---

## DHCP Lease Times

| Network Type        | Lease Time           | Reason                                 |
|---------------------|----------------------|----------------------------------------|
| Static (e.g. Labs)  | Hours or Days        | Reduces broadcast traffic              |
| Dynamic (e.g. Wi-Fi)| Minutes              | Frees unused IPs faster                |

---

## DHCP Header Fields

| Field               | Description                                                             |
|---------------------|-------------------------------------------------------------------------|
| OpCode              | Request or reply                                                        |
| Hardware Type       | Ethernet (typically)                                                    |
| Hardware Length     | Usually 6 bytes (MAC address)                                           |
| Hops                | Used by DHCP relay agents                                               |
| Transaction ID      | Random number to match request/reply                                    |
| Seconds Elapsed     | Time since request started                                              |
| Flags               | Indicates broadcast/unicast capability                                  |

---

## More DHCP Header Fields

| Field                 | Purpose                                              |
|----------------------|------------------------------------------------------|
| Client IP Address     | Becomes valid after assignment                       |
| Your IP Address       | Offered IP                                           |
| Server IP Address     | DHCP server address                                  |
| Gateway IP Address    | Default router                                       |
| Client HW Address     | MAC address of client                                |
| Server Host Name      | Optional hostname of DHCP server                     |
| Boot File             | For booting (optional)                               |
| Options               | Extend DHCP capability (e.g. message type, lease time) |

---

### DHCP Options

- Only **required option**: **Option 53 (Message Type)**
- Total of 8 message types (e.g., Discover, Offer, Request, Ack, etc.)

---

## DHCP Relay

> Unconfigured clients can't reach a DHCP server across subnets directly.

| Issue                       | Solution                   |
|-----------------------------|-----------------------------|
| Broadcasts are Layer 2 only | Use a **DHCP relay** (Layer 3 device) |
| Client doesn’t know gateway | Relay forwards broadcast to DHCP server |

---

## Summary

| Topic              | Key Details                                                                 |
|--------------------|------------------------------------------------------------------------------|
| Protocol Used      | UDP (Ports 67/68)                                                            |
| Key Process        | DORA: Discover, Offer, Request, Ack                                          |
| Renewal/Rebinding  | Timed IP re-requests (T1, T2)                                                |
| Lease Duration     | Depends on network type (static vs dynamic)                                 |
| Packet Headers     | Many Layer 2/3 specific fields, DHCP options in payload                      |
| Relay Usage        | Helps clients get IPs across routers/subnets                                |
