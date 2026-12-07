# 01 - Basic Router and Switch Configuration

## 1. Basic Cisco IOS Setup

Before configuring a Cisco router or switch, enter Privileged EXEC mode and then Global Configuration mode.

### Enter Configuration Mode

```bash
Switch> enable
Switch# configure terminal
Switch(config)#
```

### Common Setup Commands

| Command | Purpose |
|---|---|
| `enable` | Enter Privileged EXEC mode |
| `configure terminal` | Enter Global Configuration mode |
| `exit` | Exit the current configuration mode |
| `end` | Return to Privileged EXEC mode |
| `show running-config` | Display the active configuration |
| `show startup-config` | Display the saved configuration |
| `copy running-config startup-config` | Save the current configuration |

## 2. Configure Hostname

A hostname identifies a network device and makes it easier to manage and distinguish devices in a network.

### Switch Configuration

```bash
Switch(config)# hostname SW1
SW1(config)#
```

### Router Configuration

```bash
Router(config)# hostname R1
R1(config)#
```

### Verification

```bash
SW1# show running-config
```

Check the `hostname` entry in the configuration.

## 3. Configure Interface Description

The `description` command adds a text label to an interface to identify its purpose or connected device.

### Configuration

```bash
SW1(config)# interface gigabitEthernet 0/1
SW1(config-if)# description Uplink-to-R1
SW1(config-if)# exit
```

### Verification

```bash
SW1# show interfaces description
```

Alternatively, display the configuration of a specific interface:

```bash
SW1# show running-config interface gigabitEthernet 0/1
```

## 4. Configure IP Address on Router Interface

Router interfaces can be assigned IP addresses to enable communication between different IP networks.

### Example

| Parameter | Value |
|---|---|
| Interface | GigabitEthernet0/0 |
| IP Address | 192.168.10.1 |
| Subnet Mask | 255.255.255.0 |

### Configuration

```bash
R1(config)# interface gigabitEthernet 0/0
R1(config-if)# ip address 192.168.10.1 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# exit
```

### Verification

```bash
R1# show ip interface brief
```

Expected output:

```text
Interface              IP-Address      OK? Method Status  Protocol
GigabitEthernet0/0     192.168.10.1    YES manual up      up
```

### Important Notes

- Router interfaces may be administratively disabled by default.
- Use `no shutdown` to enable an interface.
- `up/up` indicates that the physical interface and its line protocol are operational.
- The IP address and subnet mask must match the intended network design.
- An interface configured with an IP address does not automatically establish connectivity with every remote network.

## 5. Switch Virtual Interface (SVI)

A Switch Virtual Interface (SVI) is a virtual Layer 3 interface associated with a VLAN.

On Layer 2 switches, an SVI is commonly used for remote management. On Layer 3 switches, SVIs can also provide inter-VLAN routing.

### 5.1 Configure VLAN 1 SVI

Example:

| Parameter | Value |
|---|---|
| VLAN | 1 |
| IP Address | 192.168.10.2 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.10.1 |

### Configuration

```bash
SW1(config)# interface vlan 1
SW1(config-if)# ip address 192.168.10.2 255.255.255.0
SW1(config-if)# no shutdown
SW1(config-if)# exit
```

Configure the management default gateway:

```bash
SW1(config)# ip default-gateway 192.168.10.1
```

### Verification

```bash
SW1# show ip interface brief
SW1# show interfaces vlan 1
SW1# show running-config
```

### Important Notes

- An SVI is a virtual interface, not a physical switch port.
- A Layer 2 switch commonly uses an SVI for management connectivity.
- The associated VLAN must exist and have at least one active Layer 2 port in an appropriate forwarding state for the SVI to become operational.
- `no shutdown` enables the SVI administratively but does not guarantee that its operational status will be up.
- `ip default-gateway` allows a Layer 2 switch with IP routing disabled to communicate with devices outside its local subnet.
- A Layer 3 switch can use SVIs for inter-VLAN routing when `ip routing` is enabled.

### 5.2 Configure an SVI for VLAN 10

Example:

| Parameter | Value |
|---|---|
| VLAN | 10 |
| VLAN Name | MANAGEMENT |
| IP Address | 192.168.20.2 |
| Subnet Mask | 255.255.255.0 |

Create the VLAN:

```bash
SW1(config)# vlan 10
SW1(config-vlan)# name MANAGEMENT
SW1(config-vlan)# exit
```

Configure its SVI:

```bash
SW1(config)# interface vlan 10
SW1(config-if)# ip address 192.168.20.2 255.255.255.0
SW1(config-if)# no shutdown
SW1(config-if)# exit
```

### Verification

```bash
SW1# show vlan brief
SW1# show ip interface brief
SW1# show interfaces vlan 10
```

**Important:** VLAN 10 must have an active member port in an appropriate forwarding state for the SVI to become operational.

## 6. Configure Interface Speed and Duplex

Speed and duplex settings determine how an Ethernet interface communicates with its connected device.

### 6.1 Automatic Negotiation

Automatic negotiation is generally recommended when both connected devices support it.

```bash
SW1(config)# interface fastEthernet 0/1
SW1(config-if)# speed auto
SW1(config-if)# duplex auto
```

### 6.2 Manually Configure Speed and Duplex

Example: Configure FastEthernet0/1 to operate at 100 Mbps with full duplex.

```bash
SW1(config)# interface fastEthernet 0/1
SW1(config-if)# speed 100
SW1(config-if)# duplex full
```

### Verification

```bash
SW1# show interfaces fastEthernet 0/1
```

Check the interface output for:

```text
Full-duplex, 100Mb/s
```

### Important Notes

- Supported speed values depend on the interface hardware.
- Both ends of a connection should use compatible speed and duplex settings.
- A duplex mismatch can cause collisions, errors, and poor performance.
- Gigabit Ethernet interfaces may have different configuration restrictions depending on the device model.
- Use `show interfaces` to inspect input errors, CRC errors, collisions, and interface status.
- Automatic negotiation is generally preferred unless a specific requirement requires manual configuration.

## 7. Cisco Discovery Protocol (CDP)

Cisco Discovery Protocol (CDP) is a Cisco proprietary Layer 2 discovery protocol.

It allows Cisco devices to discover directly connected neighboring devices and exchange information such as device identity, platform, interface, and software version.

### 7.1 Enable CDP Globally

```bash
SW1(config)# cdp run
```

### 7.2 Disable CDP Globally

```bash
SW1(config)# no cdp run
```

### 7.3 Enable CDP on an Interface

```bash
SW1(config)# interface gigabitEthernet 0/1
SW1(config-if)# cdp enable
```

### 7.4 Disable CDP on an Interface

```bash
SW1(config)# interface gigabitEthernet 0/1
SW1(config-if)# no cdp enable
```

### 7.5 Verify CDP

Display CDP status:

```bash
SW1# show cdp
```

Display discovered neighbors:

```bash
SW1# show cdp neighbors
```

Display detailed neighbor information:

```bash
SW1# show cdp neighbors detail
```

Display CDP interface information:

```bash
SW1# show cdp interface gigabitEthernet 0/1
```

### Important Notes

- CDP discovers directly connected Cisco devices.
- CDP is commonly enabled by default on supported Cisco platforms, depending on the device and configuration.
- CDP advertisements can reveal device names, software versions, platform information, and network addresses.
- Disable CDP on interfaces connected to untrusted networks when discovery is not required.
- CDP operates independently of IP addressing.

## 8. Link Layer Discovery Protocol (LLDP)

Link Layer Discovery Protocol (LLDP) is a vendor-neutral Layer 2 neighbor discovery protocol.

It allows compatible devices from different vendors to exchange identification, interface, and device information.

### 8.1 Enable LLDP Globally

```bash
SW1(config)# lldp run
```

### 8.2 Enable Transmit and Receive

```bash
SW1(config)# interface gigabitEthernet 0/1
SW1(config-if)# lldp transmit
SW1(config-if)# lldp receive
```

### 8.3 Enable Transmit Only

```bash
SW1(config)# interface gigabitEthernet 0/1
SW1(config-if)# lldp transmit
SW1(config-if)# no lldp receive
```

### 8.4 Enable Receive Only

```bash
SW1(config)# interface gigabitEthernet 0/1
SW1(config-if)# no lldp transmit
SW1(config-if)# lldp receive
```

### 8.5 Disable LLDP on an Interface

```bash
SW1(config)# interface gigabitEthernet 0/1
SW1(config-if)# no lldp transmit
SW1(config-if)# no lldp receive
```

### 8.6 Disable LLDP Globally

```bash
SW1(config)# no lldp run
```

### Verification

Display LLDP status:

```bash
SW1# show lldp
```

Display discovered neighbors:

```bash
SW1# show lldp neighbors
```

Display detailed neighbor information:

```bash
SW1# show lldp neighbors detail
```

Display LLDP interface status:

```bash
SW1# show lldp interface gigabitEthernet 0/1
```

### Important Notes

- LLDP must be enabled globally before it operates.
- `lldp transmit` enables sending LLDP advertisements.
- `lldp receive` enables processing received LLDP advertisements.
- Both functions are required for bidirectional neighbor discovery.
- LLDP support and default interface behavior depend on the Cisco platform.
- LLDP is useful in multi-vendor network environments.

## 9. Save Configuration

Cisco IOS maintains two main configuration files:

- **Running Configuration:** The active configuration stored in RAM.
- **Startup Configuration:** The configuration loaded during device startup, stored in NVRAM or equivalent persistent storage.

Save the current running configuration to startup configuration.

### Save Configuration

```bash
SW1# copy running-config startup-config
```

Alternative command:

```bash
SW1# write memory
```

### Important Notes

- Configuration changes affect the running configuration immediately.
- Unsaved changes may be lost after a device restart.
- Saving the configuration ensures that changes are retained after reboot.

## 10. Verification Checklist

Run the following commands after completing the configuration.

### Verification Commands

```bash
show running-config
show startup-config
show ip interface brief
show interfaces status
show interfaces description
show vlan brief
show cdp neighbors detail
show lldp neighbors detail
```

### Configuration Checklist

- [ ] Hostname is configured correctly.
- [ ] Interface descriptions are correct.
- [ ] Router IP addresses are configured correctly.
- [ ] Router interfaces are enabled.
- [ ] Switch management SVI is operational.
- [ ] Management default gateway is configured when required.
- [ ] VLANs are created and assigned correctly.
- [ ] Speed and duplex settings are compatible.
- [ ] CDP discovers expected neighbors.
- [ ] LLDP discovers expected neighbors.
- [ ] Configuration is saved to startup configuration.

## 11. Troubleshooting

### Common Problems

| Problem | Verification / Solution |
|---|---|
| Interface is administratively down | Apply `no shutdown` |
| Interface is down/down | Check the cable, physical connection, and remote interface |
| Interface is up/down | Check the line protocol and Layer 2 connectivity |
| SVI is down/down | Check VLAN existence and active member ports |
| Cannot manage switch from another subnet | Verify `ip default-gateway` and management connectivity |
| CDP neighbors are not displayed | Check `cdp run`, interface-level CDP settings, and neighbor support |
| LLDP neighbors are not displayed | Check `lldp run`, transmit, and receive settings |
| Interface performance is poor | Check speed, duplex, and interface errors |
| Incorrect interface IP address | Verify `show ip interface brief` and interface configuration |

### Useful Troubleshooting Commands

```bash
show interfaces
show interfaces counters errors
show interfaces status
show ip interface brief
show vlan brief
show cdp neighbors detail
show lldp neighbors detail
show running-config
```

### Troubleshooting Procedure

1. Check the physical connection and interface status.
2. Verify the interface IP address and subnet mask when applicable.
3. Check whether the interface is administratively enabled.
4. Verify VLAN membership and SVI operational status.
5. Inspect speed, duplex, and interface error counters.
6. Verify CDP and LLDP configuration when neighbor discovery is required.
7. Check the running configuration for incorrect or missing settings.
