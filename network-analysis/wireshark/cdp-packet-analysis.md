# 02 - Wireshark CDP Packet Analysis

## 1. Capture CDP Traffic

Wireshark can capture and inspect Cisco Discovery Protocol (CDP) advertisements exchanged between directly connected network devices.

### Requirements

- Wireshark installed.
- A Cisco router or switch with CDP enabled.
- An active Ethernet connection.
- A network interface capable of receiving CDP frames.

### Capture Procedure

1. Open Wireshark.
2. Select the network interface connected to the Cisco network.
3. Start capturing packets.
4. Wait for CDP advertisements.
5. Stop the capture after receiving several packets.
6. Apply the following display filter:

```wireshark
cdp
```

This filter displays CDP packets only.

### Capture Filter

To capture Ethernet frames addressed to the CDP multicast MAC address, use:

```text
ether dst 01:00:0c:cc:cc:cc
```

**Important:**

- Capture filters are applied before packets are captured.
- Display filters are applied to packets already captured.
- Capture filters use a different syntax from display filters.

## 2. Identify CDP Packets

After applying the `cdp` display filter, inspect the packet list.

### Packet List Columns

| Column | Description |
|---|---|
| No. | Packet number |
| Time | Capture timestamp |
| Source | Source MAC address or resolved name |
| Destination | Destination MAC address or resolved name |
| Protocol | Protocol identified by Wireshark |
| Length | Packet length |
| Info | Summary of CDP information |

### Example

```text
No.  Source             Destination       Protocol  Length  Info
43   0c:21:ab:ee:00:01  CDP/VTP/DTP/...   CDP       451     Device ID: Switch
44   0c:21:ab:ee:00:01  CDP/VTP/DTP/...   CDP       396     Device ID: Switch
```

The values above are illustrative examples, not measured values from a new capture.

## 3. Analyze Ethernet II Header

Select a CDP packet and expand:

```text
Frame
Ethernet II
```

### Important Fields

| Field | Description |
|---|---|
| Destination | Destination MAC address |
| Source | Source MAC address |
| Type / Length | Ethernet encapsulation information |

### CDP Destination MAC Address

CDP uses the following Layer 2 multicast destination:

```text
01:00:0C:CC:CC:CC
```

### Example

```text
Ethernet II
    Destination: 01:00:0c:cc:cc:cc
    Source: 0c:21:ab:ee:00:01
```

### MAC Address Identification

- **Source MAC:** Identifies the transmitting interface.
- **Destination MAC:** Identifies the CDP multicast destination.
- **Device ID:** Identifies the advertised network device.
- **Port ID:** Identifies the sending interface.

The Source MAC and Device ID are different fields and must not be confused.

### Useful Display Filters

Display CDP packets:

```wireshark
cdp
```

Display packets addressed to the CDP multicast MAC:

```wireshark
eth.dst == 01:00:0c:cc:cc:cc
```

Display packets from a specific source MAC:

```wireshark
eth.src == 0c:21:ab:ee:00:01
```

Replace the example MAC address with the actual address from your capture.

## 4. Analyze Logical-Link Control (LLC)

Expand:

```text
Logical-Link Control
```

CDP uses LLC/SNAP encapsulation.

### Important Fields

| Field | Value | Purpose |
|---|---|---|
| DSAP | 0xAA | SNAP access point |
| SSAP | 0xAA | SNAP access point |
| Control Field | 0x03 | Unnumbered Information |
| Organization Code | 0x00000C | Cisco |
| PID | 0x2000 | CDP |

The Organization Code identifies Cisco as the protocol organization, while the PID identifies CDP.

## 5. Analyze Cisco Discovery Protocol

Expand:

```text
Cisco Discovery Protocol
```

Inspect the following fields.

### 5.1 Version

Example:

```text
Version: 2
```

Identifies the CDP version used by the sender.

### 5.2 TTL

Example:

```text
TTL: 180 seconds
```

The Time To Live indicates how long the receiving device should retain the neighbor information without receiving an updated advertisement.

### 5.3 Checksum

Example:

```text
Checksum Status: Good
```

Indicates that Wireshark successfully validated the CDP checksum.

### 5.4 Device ID

Example:

```text
Device ID: Switch
```

Identifies the advertised network device.

This value commonly corresponds to the configured hostname.

### 5.5 Software Version

Contains information about the software running on the neighboring device.

Useful for identifying the remote device's operating system version.

### 5.6 Platform

Example:

```text
Platform: Cisco
```

Identifies the advertised hardware platform.

Depending on the device, this field may contain a more specific model identifier.

### 5.7 Addresses

Contains network addresses advertised by the neighboring device.

These addresses can help identify the management or network address of the neighbor.

### 5.8 Port ID

Example:

```text
Port ID: GigabitEthernet0/1
```

Identifies the interface on the sending device through which the CDP advertisement was transmitted.

Do not confuse this with the receiving interface on your own device.

### 5.9 Capabilities

Describes the functions supported by the neighboring device.

Examples:

- Router
- Switch
- Host
- Bridge

### 5.10 IP Prefixes

Contains advertised IP prefix information when supported and included in the packet.

### 5.11 VTP Management Domain

Example:

```text
VTP Management Domain: local-network
```

Displays the VTP management domain advertised by the neighbor.

### 5.12 Native VLAN

Example:

```text
Native VLAN: 1
```

Identifies the native VLAN advertised by the neighboring device for the connected interface.

This information can help detect native VLAN mismatches.

### 5.13 Duplex

Example:

```text
Duplex: Half
```

Indicates the duplex setting advertised by the sending interface.

Compare this value with the local interface configuration when investigating duplex-related connectivity or performance problems.

## 6. Analyze a CDP Packet from the Lab

The following values are based on the CDP packet details visible in the course screenshot.

### Observed Packet Information

| Wireshark Field | Observed Value |
|---|---|
| Protocol | CDP |
| Version | 2 |
| TTL | 180 seconds |
| Checksum Status | Good |
| Device ID | Switch |
| Platform | Cisco |
| Port ID | GigabitEthernet0/1 |
| IP Prefixes | 1 |
| VTP Management Domain | local-network |
| Native VLAN | 1 |
| Duplex | Half |

### Packet Interpretation

1. **Version 2:** The captured advertisement uses CDPv2.
2. **TTL 180:** The neighbor information has a 180-second advertised lifetime.
3. **Checksum Good:** Wireshark reports successful checksum validation.
4. **Device ID Switch:** The neighboring device advertises itself as Switch.
5. **Platform Cisco:** The device advertises a Cisco platform.
6. **Port ID GigabitEthernet0/1:** The advertisement identifies the sending interface.
7. **Native VLAN 1:** The neighbor advertises VLAN 1 as its native VLAN.
8. **Duplex Half:** The neighbor advertises half-duplex operation.

**Important:**

- The Duplex field describes the sending interface's advertised setting. It does not automatically identify the duplex setting of the local receiving interface.
- The actual source MAC address must be read from the Ethernet II header of the selected packet.
- Packet values should be interpreted using the complete capture and the corresponding device configuration.

## 7. Troubleshooting CDP Capture

### No CDP Packets Captured

Check the following:

1. Verify that CDP is enabled globally.
2. Verify that CDP is enabled on the connected interface.
3. Check that the selected capture interface is correct.
4. Verify that the network connection is active.
5. Make sure the capture point can receive CDP frames.

### Cisco Verification Commands

```bash
show cdp
show cdp interface
show cdp neighbors
show cdp neighbors detail
```

### Capture on a Switched Network

A normal endpoint does not necessarily receive CDP frames exchanged between other switch ports.

For remote traffic analysis, configure a Switched Port Analyzer (SPAN) session on a supported Cisco switch.

### Example SPAN Configuration

Assume:

- Source interface: GigabitEthernet0/1
- Destination interface: GigabitEthernet0/24
- Capture computer: Connected to GigabitEthernet0/24

Configuration:

```bash
Switch# configure terminal
Switch(config)# monitor session 1 source interface gigabitEthernet 0/1 both
Switch(config)# monitor session 1 destination interface gigabitEthernet 0/24
```

Connect the Wireshark capture computer to the destination port.

### Important Notes

- Replace the source interface with the port whose traffic you want to monitor.
- Replace the destination interface with the port connected to the capture computer.
- The destination SPAN port is dedicated to monitoring.
- The destination port should not be used as an ordinary access port during the SPAN session.
- SPAN syntax and capabilities vary by switch platform.
- The `both` keyword mirrors transmitted and received traffic on the source interface.
- SPAN captures traffic visible at the configured monitoring point; it does not guarantee visibility into every packet on the network.

## 8. Practical Lab Checklist

- [ ] Start a Wireshark capture.
- [ ] Select the correct network interface.
- [ ] Capture CDP advertisements.
- [ ] Apply the `cdp` display filter.
- [ ] Identify the source MAC address.
- [ ] Identify the destination multicast MAC address.
- [ ] Expand Ethernet II.
- [ ] Expand Logical-Link Control.
- [ ] Identify the SNAP Organization Code and CDP PID.
- [ ] Expand Cisco Discovery Protocol.
- [ ] Inspect Device ID and Platform.
- [ ] Inspect Software Version and Port ID.
- [ ] Inspect Native VLAN and Duplex.
- [ ] Verify the checksum status.
- [ ] Compare packet information with `show cdp neighbors detail`.

## 9. Save the Capture

Save captured packets for later analysis.

### Save Procedure

1. Open **File**.
2. Select **Save As**.
3. Choose a destination.
4. Save the capture in `.pcapng` format.

The saved capture can be reopened in Wireshark for further inspection.

## 10. Useful Wireshark Filters

| Filter | Purpose |
|---|---|
| `cdp` | Display CDP packets |
| `eth.dst == 01:00:0c:cc:cc:cc` | Display frames addressed to CDP multicast MAC |
| `eth.src == 0c:21:ab:ee:00:01` | Display frames from a specific source MAC |

Replace example MAC addresses with the actual addresses from your capture.
