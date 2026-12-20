# Packet Forwarding – End-to-End Scenario

## 1. Scenario Overview

This document demonstrates how a packet travels from a source PC to a server located on a different network.

The scenario covers:

- Destination IP identification
- ARP resolution
- Ethernet frame encapsulation
- Layer 2 switching
- Layer 3 routing
- Next-hop forwarding
- Decapsulation at the destination

## 2. Network Topology

```text
 PC1                 SW1              R1
192.168.1.10
   |                   |                |
   +-------------------+----------------+
                                       G0/0
                                  192.168.1.1
                                       |
                                       |
                                  G0/1
                                  10.0.0.1
                                       |
                                  10.0.0.2
                                       |
                                       R2
                                  G0/0
                                  192.168.2.1
                                       |
                                       |
                                      SW2
                                       |
                                       |
                                    Server
                                 192.168.2.10
```

## 3. IP Addressing Table

| Device | Interface | IP Address |
|---|---|---|
| PC1 | NIC | 192.168.1.10/24 |
| R1 | G0/0 | 192.168.1.1/24 |
| R1 | G0/1 | 10.0.0.1/30 |
| R2 | G0/0 | 10.0.0.2/30 |
| R2 | G0/1 | 192.168.2.1/24 |
| Server | NIC | 192.168.2.10/24 |

Default Gateways:

- PC1: 192.168.1.1
- Server: 192.168.2.1

## 4. Step 1 – Destination Network Identification

PC1 wants to communicate with:

```text
Destination IP: 192.168.2.10
```

PC1 compares the destination IP with its own subnet using its subnet mask.

```text
Source Network:      192.168.1.0/24
Destination Network: 192.168.2.0/24
```

The destination belongs to a different network.

Therefore, PC1 forwards the packet to its Default Gateway.

## 5. Step 2 – ARP Resolution

Before sending the Ethernet frame, PC1 needs the MAC address of its Default Gateway.

PC1 checks its ARP cache.

If no entry exists, it broadcasts an ARP Request:

```text
Who has 192.168.1.1?
Tell 192.168.1.10
```

R1 responds with an ARP Reply containing its G0/0 MAC address.

PC1 stores the mapping:

```text
192.168.1.1 → R1 G0/0 MAC
```

Important:

PC1 resolves the MAC address of the Default Gateway, not the remote server.

## 6. Step 3 – Encapsulation at the Source

PC1 encapsulates the application data as it moves down the network stack.

| Layer | Protocol Data Unit |
|---|---|
| Application | Data |
| Transport | Segment |
| Network | Packet |
| Data Link | Frame |
| Physical | Bits |

The resulting packet and frame contain:

**IP Packet**

```text
Source IP:      192.168.1.10
Destination IP: 192.168.2.10
```

**Ethernet Frame**

```text
Source MAC:      PC1 MAC
Destination MAC: R1 G0/0 MAC
```

The destination IP remains the remote server's IP, while the destination MAC belongs to the local Default Gateway.

## 7. Step 4 – Switching at SW1

SW1 receives the Ethernet frame.

It examines the destination MAC address and checks its MAC Address Table.

If the destination MAC is known, the switch forwards the frame through the associated port.

If unknown, it floods the frame within the VLAN, excluding the incoming port.

The frame reaches R1.

## 8. Step 5 – Routing at R1

R1 receives the frame and processes it.

The router:

1. Removes the incoming Ethernet header and trailer.
2. Examines the destination IP address.
3. Performs a routing table lookup.
4. Selects the best matching route.
5. Identifies the outgoing interface and next hop.

Destination:

```text
192.168.2.10
```

Next Hop:

```text
10.0.0.2
```

Before forwarding, R1 decreases the packet's TTL by one and updates the IPv4 header checksum.

## 9. Step 6 – ARP Resolution on the Transit Network

R1 needs the MAC address of its next-hop router, R2.

If the MAC address is not already in its ARP cache, R1 sends an ARP Request on the transit network.

R2 responds with its G0/0 MAC address.

R1 can now construct a new Ethernet frame.

**New Ethernet Frame**

```text
Source MAC:      R1 G0/1 MAC
Destination MAC: R2 G0/0 MAC
```

**IP Packet**

```text
Source IP:      192.168.1.10
Destination IP: 192.168.2.10
```

The IP addresses remain unchanged in this scenario because NAT is not being used.

## 10. Step 7 – Routing at R2

R2 receives the frame and performs the same basic routing process.

It removes the incoming Layer 2 encapsulation and examines the destination IP.

The routing table identifies the directly connected destination network:

```text
192.168.2.0/24
```

The outgoing interface is:

```text
G0/1
```

R2 needs the server's MAC address.

If it is not already cached, R2 performs ARP resolution on the destination LAN.

## 11. Step 8 – Final Ethernet Frame

After resolving the server's MAC address, R2 builds the final Ethernet frame.

```text
Source MAC:      R2 G0/1 MAC
Destination MAC: Server MAC
```

The IP packet still contains:

```text
Source IP:      192.168.1.10
Destination IP: 192.168.2.10
```

SW2 forwards the frame toward the server using its MAC address table.

## 12. Step 9 – Decapsulation at the Destination

The server receives the Ethernet frame.

The data moves up the network stack:

1. Physical Layer receives the bits.
2. Data Link Layer processes the Ethernet frame.
3. Network Layer examines the destination IP.
4. Transport Layer processes the segment.
5. Application Layer receives the application data.

The communication request has reached its destination.

## 13. End-to-End Packet Information

| Device / Link | Source MAC | Destination MAC | Source IP | Destination IP |
|---|---|---|---|---|
| PC1 → R1 | PC1 | R1 G0/0 | 192.168.1.10 | 192.168.2.10 |
| R1 → R2 | R1 G0/1 | R2 G0/0 | 192.168.1.10 | 192.168.2.10 |
| R2 → Server | R2 G0/1 | Server | 192.168.1.10 | 192.168.2.10 |

## 14. Key Networking Concepts

**IP Address vs MAC Address**

- IP addresses identify the source and destination at Layer 3.
- MAC addresses identify devices on the local Layer 2 link.
- MAC addresses are rewritten at each routed hop.

**ARP**

- ARP resolves an IPv4 address to a MAC address on the local network.
- ARP requests are broadcast within the local broadcast domain.
- Routers do not forward Layer 2 broadcasts between interfaces.

**Routing**

- Routers use destination IP addresses to make forwarding decisions.
- Each router performs an independent routing table lookup.
- The next-hop MAC address is used to build the outgoing Ethernet frame.

**TTL**

- TTL decreases by one at each router hop.
- It prevents packets from circulating indefinitely.

## 15. Verification Commands

### Windows

Display the IP configuration:

```powershell
ipconfig /all
```

Display the ARP cache:

```powershell
arp -a
```

Test connectivity:

```powershell
ping 192.168.2.10
```

Trace the route:

```powershell
tracert 192.168.2.10
```

### Cisco IOS

Display routing information:

```cisco
show ip route
```

Display ARP entries:

```cisco
show ip arp
```

Display interface information:

```cisco
show ip interface brief
```

Display MAC address table:

```cisco
show mac address-table
```

## 16. Important Notes

- ARP is required when the next-hop MAC address is unknown.
- A router removes the incoming Layer 2 frame and creates a new outgoing frame.
- Source and destination IP addresses normally remain unchanged during ordinary routing without NAT.
- Source and destination MAC addresses change at every routed Ethernet hop.
- Switches forward frames using MAC address information.
- Routers forward packets using Layer 3 routing information.
- The return traffic follows its own forwarding process.

## 17. Final Summary

The packet forwarding process demonstrates how multiple networking layers work together to deliver data across different networks.

The source device identifies the destination network, resolves its Default Gateway MAC address, and encapsulates the data.

Switches forward Ethernet frames within local networks, while routers examine destination IP addresses and select the next hop.

At each routed Ethernet link, a new Layer 2 frame is created. Finally, the destination device decapsulates the received data and passes it up the network stack.

Understanding this process is fundamental to troubleshooting and designing routed networks.
