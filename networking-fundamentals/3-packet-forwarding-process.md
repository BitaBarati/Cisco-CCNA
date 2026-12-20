# Packet Forwarding Process

## 1. Overview

Packet forwarding is the process of moving data from a source device to a destination device across a network.

The forwarding process depends on whether the destination is:

- **On the same network:** The source device sends the frame directly to the destination device.
- **On a different network:** The source device sends the frame to its default gateway, which forwards the packet toward the destination.

Key devices and components involved:

- **Host:** Generates and receives network traffic.
- **Switch:** Forwards Ethernet frames using MAC addresses.
- **Router:** Forwards IP packets between different networks.
- **ARP:** Resolves an IPv4 address to a MAC address on the local network.
- **MAC Address Table:** Stores learned MAC addresses and their associated switch ports.
- **Routing Table:** Determines the next hop or outgoing interface for an IP packet.

---

## 2. How a Host Determines the Destination Network

Before sending a packet, the source host compares the destination IP address with its own IP address and subnet mask.

This determines whether the destination is:

- On the same subnet.
- On a different subnet.

### Example

PC1 configuration:

| Setting | Value |
|---|---|
| IP Address | 192.168.1.10 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.1.1 |

Destination: `192.168.1.20`

Both addresses belong to `192.168.1.0/24`, so the destination is local.

Destination: `10.10.20.50`

This address belongs to a different network, so PC1 must send the packet to its default gateway.

---

## 3. Packet Forwarding Within the Same Network

When the source and destination devices are on the same subnet, the packet is delivered directly through the local network.

### Step-by-Step Process

**Step 1 – Destination Identification**

PC1 checks the destination IP address against its own subnet.

It determines that PC2 is on the same network.

**Step 2 – ARP Resolution**

PC1 checks its ARP cache to find the MAC address associated with PC2's IP address.

If no entry exists, PC1 sends an ARP Request as a broadcast.

Example:

    Who has 192.168.1.20?
    Tell 192.168.1.10

PC2 responds with an ARP Reply containing its MAC address.

**Step 3 – Ethernet Frame Creation**

PC1 encapsulates the IP packet inside an Ethernet frame.

| Ethernet Field | Value |
|---|---|
| Source MAC | PC1 MAC |
| Destination MAC | PC2 MAC |
| Source IP | 192.168.1.10 |
| Destination IP | 192.168.1.20 |

**Step 4 – Switch Forwarding**

The switch receives the frame and:

1. Learns PC1's source MAC address.
2. Associates the MAC address with the incoming port and VLAN.
3. Checks its MAC address table for the destination MAC.
4. Forwards the frame through the associated port.

If the destination MAC is unknown, the switch floods the unknown unicast frame within the VLAN, except through the incoming port.

**Step 5 – Destination Reception**

PC2 receives the frame, processes the Ethernet header, and passes the IP packet to its network layer.

The communication is completed.

---

## 4. Packet Forwarding Between Different Networks

When the destination is on another subnet, the source host cannot send the Ethernet frame directly to the remote host.

Instead, it sends the frame to its default gateway.

### Example Network

| Device | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| PC1 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| Router G0/0 | 192.168.1.1 | 255.255.255.0 | - |
| Router G0/1 | 10.10.20.1 | 255.255.255.0 | - |
| PC2 | 10.10.20.50 | 255.255.255.0 | 10.10.20.1 |

### Step-by-Step Process

**Step 1 – Destination Identification**

PC1 checks the destination IP address.

Destination: `10.10.20.50`

Since this address is outside PC1's local subnet, PC1 selects its default gateway:

`192.168.1.1`

**Step 2 – ARP Resolution for the Default Gateway**

PC1 checks its ARP cache for the MAC address of `192.168.1.1`.

If no entry exists, PC1 broadcasts an ARP Request.

The router responds with the MAC address of its G0/0 interface.

**Important:** PC1 resolves the MAC address of the default gateway, not the MAC address of the remote PC.

**Step 3 – Ethernet Frame Creation**

PC1 creates an Ethernet frame.

| Field | Value |
|---|---|
| Source MAC | PC1 MAC |
| Destination MAC | Router G0/0 MAC |
| Source IP | 192.168.1.10 |
| Destination IP | 10.10.20.50 |

The destination IP remains the remote host's IP address.

**Step 4 – Switch Forwards the Frame**

The switch forwards the frame toward the router using its MAC address table.

**Step 5 – Router Receives the Frame**

The router receives the frame on G0/0.

It:

1. Processes the Ethernet frame.
2. Removes the incoming Layer 2 encapsulation.
3. Examines the destination IP address.
4. Checks the routing table to determine where the packet should go.

**Step 6 – Routing Table Lookup**

The router searches for the best matching route.

It uses the longest prefix match to select the most specific matching route.

For this example, the destination network `10.10.20.0/24` is directly connected through G0/1.

**Step 7 – TTL Update**

Before forwarding an IPv4 packet, the router decreases its TTL value by one and updates the IPv4 header checksum.

If TTL reaches zero, the router normally discards the packet and may send an ICMP Time Exceeded message.

**Step 8 – ARP Resolution on the Outgoing Network**

The router checks its ARP table for the MAC address of PC2.

If no entry exists, it sends an ARP Request on the outgoing network.

PC2 responds with its MAC address.

**Step 9 – New Ethernet Frame Creation**

The router creates a new Ethernet frame for the outgoing interface.

| Field | Value |
|---|---|
| Source MAC | Router G0/1 MAC |
| Destination MAC | PC2 MAC |
| Source IP | 192.168.1.10 |
| Destination IP | 10.10.20.50 |

The Layer 2 addresses change for the new network segment.

The source and destination IP addresses normally remain unchanged unless NAT or another address-translation mechanism is used.

**Step 10 – Destination Receives the Packet**

The router sends the frame through G0/1.

The switch forwards it to PC2.

PC2 receives the frame, processes the Ethernet header, and delivers the IP packet to the appropriate upper-layer protocol.

Communication is completed.

---

## 5. Packet Forwarding Through Multiple Routers

When the destination is located beyond multiple routers, each router repeats the routing process.

At every routed hop:

1. The router receives the incoming frame.
2. Processes and removes the Layer 2 header.
3. Examines the destination IP address.
4. Performs a routing table lookup.
5. Decreases IPv4 TTL by one.
6. Determines the next hop or outgoing interface.
7. Resolves the next-hop MAC address when necessary.
8. Encapsulates the packet in a new Layer 2 frame.
9. Forwards the frame.

### Important Points

- Each routed hop uses new Layer 2 source and destination addresses.
- The source and destination IP addresses normally remain unchanged.
- TTL decreases at every router.
- Each router makes an independent forwarding decision.
- A valid return path is also required for two-way communication.

A router resolves the MAC address of the next hop on its directly connected network, not necessarily the final destination.

---

## 6. Switching vs Routing

| Feature | Switching | Routing |
|---|---|---|
| Main Layer | Layer 2 | Layer 3 |
| Forwarding Information | MAC Address Table | Routing Table |
| Address Used | MAC Address | IP Address |
| Main Function | Forward Ethernet Frames | Forward IP Packets |
| Typical Device | Layer 2 Switch | Router |

**Note:** Layer 3 switches can also perform routing between networks.

---

## 7. What Happens When Packet Forwarding Fails?

A packet may fail to reach its destination at different stages.

### 7.1 Incorrect IP Address or Subnet Mask

**Problem:**

The host has an incorrect IP address or subnet mask.

**Possible Symptoms:**

- Communication with local devices fails.
- The host selects the wrong forwarding method.
- Devices cannot communicate as expected.

**Verification:**

Windows:

    ipconfig /all

Cisco IOS:

    show ip interface brief

**Solution:**

Verify the IP address, subnet mask, and network configuration.

### 7.2 Incorrect Default Gateway

**Problem:**

The host has an incorrect or unreachable default gateway.

**Possible Symptoms:**

- Local subnet communication may work.
- Remote network communication fails.

**Verification:**

    ipconfig /all
    ping 192.168.1.1

**Solution:**

Configure the correct default gateway for the host's subnet.

### 7.3 ARP Resolution Failure

**Problem:**

The host cannot resolve the MAC address of the destination or default gateway.

**Possible Causes:**

- Destination device is offline.
- Incorrect IP configuration.
- VLAN mismatch.
- Layer 2 connectivity problem.
- Device does not respond to ARP.

**Verification:**

Windows:

    arp -a

Cisco IOS:

    show ip arp

**Solution:**

Check the destination device, VLAN configuration, physical connectivity, and IP settings.

### 7.4 Incorrect VLAN Configuration

**Problem:**

Devices are assigned to different VLANs when they are expected to communicate within the same Layer 2 network.

**Possible Symptoms:**

- ARP requests receive no response.
- Devices cannot communicate at Layer 2.
- Communication works after correcting VLAN assignments.

**Verification:**

    show vlan brief
    show interfaces status
    show interfaces switchport

**Solution:**

Verify access VLAN assignments and trunk configuration where required.

### 7.5 Missing Route

**Problem:**

The router does not have a valid route toward the destination network.

**Possible Symptoms:**

- Local communication works.
- Remote communication fails.
- The router may return an ICMP Destination Unreachable message.

**Verification:**

    show ip route
    show ip route 10.10.20.50

**Solution:**

Check connected routes, static routes, and dynamic routing configuration.

### 7.6 Interface Down

**Problem:**

A router or switch interface is administratively disabled or has a physical connectivity problem.

**Verification:**

    show ip interface brief
    show interfaces

**Solution:**

Check the cable, connected device, interface status, and configuration.

If the interface is administratively down, enter interface configuration mode and use:

    no shutdown

### 7.7 TTL Expired

**Problem:**

The packet's TTL reaches zero before reaching its destination.

**Possible Causes:**

- Routing loop.
- Excessive number of routed hops.
- Incorrect routing configuration.

**Possible Result:**

An ICMP Time Exceeded message may be returned.

**Verification:**

    tracert 10.10.20.50

### 7.8 ACL Blocking Traffic

**Problem:**

An Access Control List blocks the packet.

**Possible Symptoms:**

- Some traffic works while other traffic fails.
- Communication fails in one direction or for specific protocols.

**Verification:**

    show access-lists
    show ip interface

**Solution:**

Review ACL entries, direction, interface assignment, and matching conditions.

### 7.9 NAT Configuration Problem

**Problem:**

Incorrect NAT configuration causes address translation to fail or produces unexpected traffic behavior.

**Verification:**

    show ip nat translations
    show ip nat statistics

**Solution:**

Verify NAT rules, inside/outside interface assignments, and matching ACLs.

---

## 8. Troubleshooting Commands

### Windows Commands

| Command | Purpose |
|---|---|
| `ipconfig /all` | Display IP configuration |
| `arp -a` | Display ARP cache |
| `ping 127.0.0.1` | Test the local TCP/IP stack |
| `ping 192.168.1.10` | Test the host's own IP address |
| `ping 192.168.1.1` | Test the default gateway |
| `ping 10.10.20.50` | Test remote connectivity |
| `tracert 10.10.20.50` | Display the route toward the destination |
| `route print` | Display the local routing table |

### Cisco IOS Commands

| Command | Mode | Purpose |
|---|---|---|
| `show ip interface brief` | Privileged EXEC | Check interface status and IP addresses |
| `show interfaces` | Privileged EXEC | Inspect interface details |
| `show ip route` | Privileged EXEC | Display the routing table |
| `show ip arp` | Privileged EXEC | Display ARP entries |
| `show mac address-table` | Privileged EXEC | Display the switch MAC address table |
| `show vlan brief` | Privileged EXEC | Display VLAN information |
| `show interfaces trunk` | Privileged EXEC | Check trunk interfaces |
| `show access-lists` | Privileged EXEC | Display ACL entries |
| `show ip nat translations` | Privileged EXEC | Display NAT translations |
| `traceroute 10.10.20.50` | Privileged EXEC | Trace the route to a destination |

**Note:** Some commands are platform-dependent. For example, `show interfaces status` is commonly available on Catalyst switches but not on every router.

---

## 9. Practical Troubleshooting Workflow

When a packet does not reach its destination, troubleshoot from the source toward the destination.

### Step 1 – Check Local Configuration

    ipconfig /all

Verify:

- IP address
- Subnet mask
- Default gateway
- Network adapter status

### Step 2 – Test the Local TCP/IP Stack

    ping 127.0.0.1

This tests the local TCP/IP stack, not the physical network connection.

### Step 3 – Test the Host's Own IP Address

    ping 192.168.1.10

This checks local IP configuration and protocol processing, but does not prove that the physical link is working.

### Step 4 – Test the Default Gateway

    ping 192.168.1.1

If this fails, investigate local connectivity, ARP, VLANs, and gateway configuration.

### Step 5 – Test a Remote Destination

    ping 10.10.20.50

If the gateway responds but the remote destination does not, investigate routing, ACLs, remote connectivity, and the return path.

### Step 6 – Trace the Route

    tracert 10.10.20.50

This helps identify where responses stop along the path.

**Important:** Asterisks in traceroute do not always mean forwarding has stopped. Routers or firewalls may filter or limit traceroute responses.

### Step 7 – Check Cisco Devices

On routers:

    show ip interface brief
    show ip route
    show ip arp

On switches:

    show mac address-table
    show vlan brief
    show interfaces status

Check each device along the path.

**Important:** A failed ping does not always mean the network is down. ICMP may be blocked while other protocols continue to work.

---

## 10. Packet Tracer Lab – Same Router, Two Networks

### Objective

Understand how a router forwards packets between two different networks.

### Topology

    PC1 ---- SW1 ---- R1 ---- SW2 ---- PC2

### IP Addressing

| Device | Interface | IP Address | Subnet Mask | Gateway |
|---|---|---|---|---|
| PC1 | FastEthernet0 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| R1 | G0/0 | 192.168.1.1 | 255.255.255.0 | - |
| R1 | G0/1 | 10.10.20.1 | 255.255.255.0 | - |
| PC2 | FastEthernet0 | 10.10.20.50 | 255.255.255.0 | 10.10.20.1 |

Interface names may vary depending on the router model selected in Packet Tracer.

### Step 1 – Configure PC1

Open PC1:

Desktop → IP Configuration

Configure:

    IP Address:      192.168.1.10
    Subnet Mask:     255.255.255.0
    Default Gateway: 192.168.1.1

### Step 2 – Configure PC2

Open PC2:

Desktop → IP Configuration

Configure:

    IP Address:      10.10.20.50
    Subnet Mask:     255.255.255.0
    Default Gateway: 10.10.20.1

### Step 3 – Configure Router Interfaces

Open R1 and enter:

    enable
    configure terminal

    interface gigabitEthernet 0/0
    ip address 192.168.1.1 255.255.255.0
    no shutdown
    exit

    interface gigabitEthernet 0/1
    ip address 10.10.20.1 255.255.255.0
    no shutdown
    exit

    end

### Step 4 – Verify Router Interfaces

    show ip interface brief

Expected result:

- G0/0: up/up
- G0/1: up/up

Both interfaces should have the correct IP addresses.

### Step 5 – Verify the Routing Table

    show ip route

The router should have two directly connected networks:

    192.168.1.0/24
    10.10.20.0/24

No static route is required because both networks are directly connected to R1.

### Step 6 – Test Connectivity

From PC1:

    ping 10.10.20.50

Expected result:

PC1 should receive replies from PC2.

If the first ping fails, repeat it. The initial attempt may be affected by ARP resolution.

### Step 7 – Observe Packet Forwarding

In Packet Tracer:

1. Switch from Realtime Mode to Simulation Mode.
2. Use Add Simple PDU.
3. Select PC1 as the source.
4. Select PC2 as the destination.
5. Click Auto Capture / Play.
6. Inspect each event as the packet moves through the network.

Observe:

- ARP request from PC1 for its default gateway.
- ARP reply from R1.
- Frame forwarding through SW1.
- Routing decision on R1.
- ARP resolution on the outgoing network if required.
- New Ethernet frame sent toward PC2.
- ICMP Echo Reply returning to PC1.

---

## 11. Common Misconceptions

- A switch forwards frames using MAC addresses, not destination IP addresses in normal Layer 2 switching.
- A router forwards packets using IP routing information.
- When the destination is remote, the host uses the MAC address of its default gateway.
- ARP resolves the MAC address of a local next hop, not necessarily the final destination.
- MAC addresses change at each routed Layer 2 segment.
- IP source and destination addresses normally remain unchanged during routing, unless address translation occurs.
- TTL decreases at every IPv4 router hop.
- A routing table entry does not guarantee that the destination device is reachable.
- Successful communication requires a valid return path.
- DNS name resolution is separate from packet forwarding.
- A failed ping does not necessarily mean all network traffic is blocked.

---

## 12. Troubleshooting Checklist

When communication fails, verify the following:

- [ ] Correct IP address and subnet mask
- [ ] Correct default gateway
- [ ] Network adapter and physical link status
- [ ] Correct VLAN assignment
- [ ] Successful ARP resolution
- [ ] Correct switch MAC address table entries
- [ ] Router interfaces are up/up
- [ ] Routing table contains a valid route
- [ ] Next-hop connectivity is available
- [ ] ACLs are not blocking the traffic
- [ ] NAT configuration is correct, if required
- [ ] Return path exists
- [ ] Destination device is reachable and responding

---

## 13. Key Takeaways

1. A host first determines whether the destination is local or remote.
2. For local communication, the host resolves the destination MAC address.
3. For remote communication, the host resolves the default gateway MAC address.
4. Switches forward Ethernet frames using MAC address tables.
5. Routers forward IP packets using routing tables.
6. Each router creates a new Layer 2 frame for the next network segment.
7. IPv4 TTL decreases at every router hop.
8. Troubleshooting should begin with local configuration and continue hop by hop toward the destination.
