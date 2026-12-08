# 02 - Basic Router and Switch Configuration

## 1. Cisco IOS Initial Setup

Cisco IOS provides an interactive configuration wizard called the **System Configuration Dialog**. It is used to perform initial device configuration without manually entering every command.

### 1.1 Initial Configuration Dialog

When a Cisco device starts without a saved startup configuration, it may display the following prompt:

```text
Would you like to enter the initial configuration dialog? [yes/no]:
```

Two options are available:

| Option | Description |
|---|---|
| `yes` | Start the interactive configuration wizard |
| `no` | Skip the wizard and enter the CLI |

Example:

```text
Would you like to enter the initial configuration dialog? [yes/no]: no

Press RETURN to get started!

Router>
```

**When to select Yes:**

- Initial device configuration.
- Guided configuration without entering every command manually.
- Setting basic management parameters through an interactive wizard.

**When to select No:**

- Manual Cisco IOS configuration.
- Practicing CLI commands.
- Following a specific configuration procedure.

### 1.2 Run Setup Command Manually

The `setup` command launches the System Configuration Dialog from Privileged EXEC mode.

```bash
Router> enable
Router# setup
```

Example prompts:

```text
--- System Configuration Dialog ---

Would you like to enter basic management setup? [yes/no]: yes

Enter host name [Router]: R1

Enter enable secret: ********
```

The actual prompts depend on the device model and IOS version.

To exit the dialog without completing it, press:

```text
Ctrl + C
```

**Important Notes:**

- `setup` is an EXEC command.
- It must be executed from Privileged EXEC mode.
- It is an alternative to manual CLI configuration.
- Setup prompts and available options vary by platform.
- Selecting `no` at the startup prompt does not erase an existing configuration.

## 2. Enter Cisco IOS Configuration Modes

Cisco IOS uses different command modes for device administration.

### 2.1 User EXEC Mode

```bash
Router>
```

Provides access to basic monitoring commands.

### 2.2 Privileged EXEC Mode

```bash
Router> enable
Router#
```

Provides access to administrative and verification commands.

### 2.3 Global Configuration Mode

```bash
Router# configure terminal
Router(config)#
```

Used to configure global device settings.

### 2.4 Interface Configuration Mode

```bash
Router(config)# interface gigabitEthernet 0/0
Router(config-if)#
```

Used to configure a specific interface.

### Common IOS Commands

| Command | Purpose |
|---|---|
| `enable` | Enter Privileged EXEC mode |
| `configure terminal` | Enter Global Configuration mode |
| `exit` | Exit the current configuration mode |
| `end` | Return to Privileged EXEC mode |
| `show running-config` | Display active configuration |
| `show startup-config` | Display saved configuration |
| `copy running-config startup-config` | Save configuration |

## 3. Configure Hostname

The `hostname` command changes the device name displayed in the CLI prompt.

### 3.1 Configure Switch Hostname

```bash
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW1
SW1(config)#
```

### 3.2 Configure Router Hostname

```bash
Router> enable
Router# configure terminal
Router(config)# hostname R1
R1(config)#
```

### Verification

```bash
SW1# show running-config
```

Expected configuration:

```text
hostname SW1
```

## 4. Configure Interface Description

The `description` command adds a text label to an interface.

It helps identify connected devices and the purpose of network connections.

### 4.1 Configure Interface Description

Example: Identify the connection between SW1 and R1.

```bash
SW1(config)# interface gigabitEthernet 0/1
SW1(config-if)# description Uplink-to-R1
SW1(config-if)# exit
```

### 4.2 Configure Multiple Interface Descriptions

```bash
SW1(config)# interface fastEthernet 0/1
SW1(config-if)# description Connection-to-PC1
SW1(config-if)# exit

SW1(config)# interface fastEthernet 0/2
SW1(config-if)# description Connection-to-PC2
SW1(config-if)# exit
```

### Verification

Display descriptions for all interfaces:

```bash
SW1# show interfaces description
```

Display a specific interface configuration:

```bash
SW1# show running-config interface gigabitEthernet 0/1
```

### Remove Interface Description

```bash
SW1(config)# interface gigabitEthernet 0/1
SW1(config-if)# no description
```

## 5. Configure IP Addresses

IP addressing allows network devices to communicate with other devices in an IP network.

In a network lab, IP addresses may need to be configured on:

- End devices such as PCs.
- Physical router interfaces.
- Switch Virtual Interfaces (SVIs).

### 5.1 Configure IPv4 Address on Windows PC

A PC connected to a network needs an appropriate IP configuration to communicate with other devices.

Windows allows IPv4 settings to be configured through the graphical interface.

#### Step 1: Open Network Connections

Navigate to:

```text
Control Panel
    > Network and Internet
        > Network Connections
```

#### Step 2: Open Ethernet Properties

1. Locate the Ethernet network adapter.
2. Right-click the adapter.
3. Select Properties.

#### Step 3: Open IPv4 Properties

1. Select Internet Protocol Version 4 (TCP/IPv4).
2. Click Properties.

#### Step 4: Configure Static IP Address

Select:

```text
Use the following IP address
```

Enter the following example configuration:

| Field | Value |
|---|---|
| IP Address | 10.10.10.1 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 10.10.10.254 |
| Preferred DNS | Leave empty if not required |
| Alternate DNS | Leave empty if not required |

Click OK to apply the settings.

**Important Notes:**

- The IP address must belong to the correct subnet.
- The default gateway should be configured when the PC needs to communicate with devices outside its local subnet.
- A default gateway is not required for communication within the same subnet.
- DNS is required for hostname resolution, not basic communication between devices using IP addresses.

### 5.2 Verify Windows IP Configuration

Open Command Prompt:

```cmd
ipconfig
```

For detailed information:

```cmd
ipconfig /all
```

Example output:

```text
Ethernet adapter Ethernet:

IPv4 Address. . . . . . : 10.10.10.1
Subnet Mask . . . . . . : 255.255.255.0
Default Gateway . . . . : 10.10.10.254
```

### 5.3 Configure IP Address on Router Interface

A router uses Layer 3 interfaces to connect different IP networks.

Example:

| Parameter | Value |
|---|---|
| Device | R1 |
| Interface | GigabitEthernet0/0 |
| IP Address | 10.10.10.254 |
| Subnet Mask | 255.255.255.0 |
| Network | 10.10.10.0/24 |

#### Configuration

```bash
R1> enable
R1# configure terminal

R1(config)# interface gigabitEthernet 0/0
R1(config-if)# ip address 10.10.10.254 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# exit
```

#### Command Explanation

| Command | Purpose |
|---|---|
| `interface gigabitEthernet 0/0` | Select the router interface |
| `ip address` | Assign an IPv4 address and subnet mask |
| `no shutdown` | Enable the interface |
| `exit` | Return to Global Configuration mode |

### 5.4 Configure Another Router Interface

Example:

| Parameter | Value |
|---|---|
| Interface | GigabitEthernet0/1 |
| IP Address | 192.168.20.1 |
| Subnet Mask | 255.255.255.0 |

```bash
R1(config)# interface gigabitEthernet 0/1
R1(config-if)# ip address 192.168.20.1 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# exit
```

### 5.5 Verify Router IP Configuration

```bash
R1# show ip interface brief
```

Example output:

```text
Interface              IP-Address      OK? Method Status  Protocol
GigabitEthernet0/0     10.10.10.254    YES manual up      up
GigabitEthernet0/1     192.168.20.1    YES manual up      up
```

Check a specific interface:

```bash
R1# show running-config interface gigabitEthernet 0/0
```

### 5.6 Test Connectivity Between PC and Router

From the Windows PC, open Command Prompt:

```cmd
ping 10.10.10.254
```

A successful response indicates IP connectivity between the PC and the router interface.

Example:

```text
Reply from 10.10.10.254: bytes=32 time<1ms TTL=255
```

### Important Notes

- The PC and router interface must have addresses in the same subnet for direct communication.
- The router interface must be enabled using `no shutdown`.
- The subnet mask must be configured correctly.
- A successful ping verifies connectivity but does not prove that every network service is working.

## 6. Switch Virtual Interface (SVI)

A Switch Virtual Interface (SVI) is a logical Layer 3 interface associated with a VLAN.

On a Layer 2 switch, an SVI is commonly used for remote management.

On a Layer 3 switch, SVIs can also provide inter-VLAN routing.

### 6.1 Configure VLAN 1 SVI

Example:

| Parameter | Value |
|---|---|
| Device | SW1 |
| VLAN | 1 |
| IP Address | 10.10.10.2 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 10.10.10.254 |

#### Configuration

```bash
SW1> enable
SW1# configure terminal

SW1(config)# interface vlan 1
SW1(config-if)# ip address 10.10.10.2 255.255.255.0
SW1(config-if)# no shutdown
SW1(config-if)# exit
```

#### Configure Management Default Gateway

```bash
SW1(config)# ip default-gateway 10.10.10.254
```

This command specifies the gateway used by a Layer 2 switch when communicating with devices outside its local subnet while IP routing is disabled.

#### Verification

```bash
SW1# show ip interface brief
SW1# show interfaces vlan 1
```

### 6.2 Configure SVI for VLAN 10

Example:

| Parameter | Value |
|---|---|
| VLAN ID | 10 |
| VLAN Name | MANAGEMENT |
| IP Address | 192.168.20.2 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.20.1 |

#### Step 1: Create VLAN 10

```bash
SW1(config)# vlan 10
SW1(config-vlan)# name MANAGEMENT
SW1(config-vlan)# exit
```

#### Step 2: Assign a Physical Port to VLAN 10

```bash
SW1(config)# interface fastEthernet 0/1
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 10
SW1(config-if)# no shutdown
SW1(config-if)# exit
```

#### Step 3: Configure SVI

```bash
SW1(config)# interface vlan 10
SW1(config-if)# ip address 192.168.20.2 255.255.255.0
SW1(config-if)# no shutdown
SW1(config-if)# exit
```

#### Step 4: Configure Default Gateway

```bash
SW1(config)# ip default-gateway 192.168.20.1
```

#### Step 5: Verify Configuration

```bash
SW1# show vlan brief
SW1# show ip interface brief
SW1# show interfaces vlan 10
```

### Important Notes

- An SVI is a virtual interface, not a physical Ethernet port.
- The VLAN must exist before its SVI can become operational.
- The SVI generally requires an active VLAN with an operational member port in the forwarding state, or an appropriate active trunk carrying that VLAN.
- `no shutdown` enables the SVI administratively but does not guarantee operational status.
- A Layer 2 switch commonly uses `ip default-gateway` for remote management.
- A Layer 3 switch can use SVIs for inter-VLAN routing when `ip routing` is enabled.

### 6.3 Router Interface vs Switch SVI

| Feature | Router Interface | Switch SVI |
|---|---|---|
| Interface Type | Physical | Logical |
| Configuration | `interface gigabitEthernet 0/0` | `interface vlan 10` |
| IP Address | Assigned to physical interface | Assigned to VLAN interface |
| Main Purpose | Routing between networks | Management or inter-VLAN routing |

## 7. Configure Interface Speed and Duplex

Speed and duplex determine how an Ethernet interface communicates with its connected device.

- **Speed:** Data transmission rate.
- **Duplex:** Determines whether communication can occur in one or both directions simultaneously.

### 7.1 Configure Automatic Negotiation

Automatic negotiation is generally recommended when both devices support it.

```bash
SW1(config)# interface fastEthernet 0/1
SW1(config-if)# speed auto
SW1(config-if)# duplex auto
SW1(config-if)# exit
```

### 7.2 Manually Configure Speed and Duplex

Example: Configure FastEthernet0/1 to operate at 100 Mbps, full duplex.

```bash
SW1(config)# interface fastEthernet 0/1
SW1(config-if)# speed 100
SW1(config-if)# duplex full
SW1(config-if)# exit
```

### 7.3 Restore Default Settings

```bash
SW1(config)# interface fastEthernet 0/1
SW1(config-if)# no speed
SW1(config-if)# no duplex
```

These commands restore the interface's default negotiation behavior.

### Verification

```bash
SW1# show interfaces fastEthernet 0/1
```

Look for information similar to:

```text
Full-duplex, 100Mb/s
```

### Important Notes

- Automatic negotiation is generally preferred.
- Both ends should use compatible speed and duplex settings.
- A duplex mismatch can cause collisions, errors, and poor performance.
- Supported speed values depend on the hardware.
- Gigabit Ethernet interfaces have platform-specific restrictions.

## 8. Cisco Discovery Protocol (CDP)

CDP is a Cisco proprietary Layer 2 discovery protocol.

It allows directly connected devices to exchange information about themselves.

### 8.1 Enable CDP Globally

```bash
SW1(config)# cdp run
```

### 8.2 Disable CDP Globally

```bash
SW1(config)# no cdp run
```

### 8.3 Enable CDP on an Interface

```bash
SW1(config)# interface gigabitEthernet 0/1
SW1(config-if)# cdp enable
SW1(config-if)# exit
```

### 8.4 Disable CDP on an Interface

```bash
SW1(config)# interface gigabitEthernet 0/1
SW1(config-if)# no cdp enable
SW1(config-if)# exit
```

### 8.5 Verify CDP

Display CDP information:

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

Display interface information:

```bash
SW1# show cdp interface gigabitEthernet 0/1
```

### Important Notes

- CDP is Cisco proprietary.
- It discovers directly connected devices.
- CDP must be enabled globally and on the relevant interface.
- CDP can reveal device names, platform information, software versions, and network addresses.
- Disable CDP on interfaces connected to untrusted networks when discovery is not required.

## 9. Link Layer Discovery Protocol (LLDP)

LLDP is a vendor-neutral Layer 2 neighbor discovery protocol.

It allows devices from different vendors to exchange identification and interface information.

### 9.1 Enable LLDP Globally

```bash
SW1(config)# lldp run
```

### 9.2 Enable Transmit and Receive

```bash
SW1(config)# interface gigabitEthernet 0/1
SW1(config-if)# lldp transmit
SW1(config-if)# lldp receive
SW1(config-if)# exit
```

| Command | Purpose |
|---|---|
| `lldp transmit` | Sends LLDP advertisements |
| `lldp receive` | Processes received LLDP advertisements |

Both functions are required for bidirectional neighbor discovery.

### 9.3 Enable Transmit Only

```bash
SW1(config)# interface gigabitEthernet 0/1
SW1(config-if)# lldp transmit
SW1(config-if)# no lldp receive
SW1(config-if)# exit
```

The interface sends LLDP advertisements but does not process received advertisements.

### 9.4 Enable Receive Only

```bash
SW1(config)# interface gigabitEthernet 0/1
SW1(config-if)# no lldp transmit
SW1(config-if)# lldp receive
SW1(config-if)# exit
```

The interface processes received LLDP advertisements but does not send its own advertisements.

### 9.5 Disable LLDP on an Interface

```bash
SW1(config)# interface gigabitEthernet 0/1
SW1(config-if)# no lldp transmit
SW1(config-if)# no lldp receive
SW1(config-if)# exit
```

### 9.6 Disable LLDP Globally

```bash
SW1(config)# no lldp run
```

### Verification

Display global LLDP information:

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

Display interface information:

```bash
SW1# show lldp interface gigabitEthernet 0/1
```

### Important Notes

- LLDP must be enabled globally using `lldp run`.
- Transmit and Receive are independently configurable.
- Both functions are required for bidirectional neighbor discovery.
- LLDP can discover compatible devices from different vendors.
- LLDP support and default interface behavior depend on the platform and IOS version.
- LLDP advertisements can contain device identification, port information, capabilities, and management addresses.

## 10. Save Configuration

Cisco IOS maintains two important configuration files:

- **Running Configuration:** The active configuration stored in RAM.
- **Startup Configuration:** The saved configuration used during device startup.

### 10.1 Display Running Configuration

```bash
SW1# show running-config
```

### 10.2 Display Startup Configuration

```bash
SW1# show startup-config
```

### 10.3 Save Running Configuration

```bash
SW1# copy running-config startup-config
```

When prompted for the destination filename, press Enter to accept the default.

Alternative command:

```bash
SW1# write memory
```

### Important Notes

- Configuration changes are immediately applied to the running configuration.
- Unsaved changes may be lost after a reload or power interruption.
- Save the configuration after verifying the changes.

## 11. Configuration Verification Checklist

Run the following commands after completing the configuration.

### Device Configuration

```bash
show running-config
show startup-config
```

### Interface Configuration

```bash
show ip interface brief
show interfaces status
show interfaces description
show interfaces
```

### VLAN and SVI Configuration

```bash
show vlan brief
show interfaces vlan 1
show interfaces vlan 10
```

### Neighbor Discovery

```bash
show cdp neighbors detail
show lldp neighbors detail
```

### Verification Checklist

- [ ] Hostname is configured correctly.
- [ ] Router interface IP addresses are correct.
- [ ] Router interfaces are enabled.
- [ ] Switch management SVI is configured correctly.
- [ ] Management VLAN exists and is active.
- [ ] Management default gateway is configured when required.
- [ ] Interface descriptions are correct.
- [ ] Speed and duplex settings are compatible.
- [ ] CDP discovers expected neighbors.
- [ ] LLDP discovers expected neighbors.
- [ ] Running configuration is saved to startup configuration.

## 12. Troubleshooting

| Problem | Verification / Solution |
|---|---|
| Interface is administratively down | Apply `no shutdown` |
| Interface is down/down | Check cable, physical connection, and remote interface |
| Interface is up/down | Check Layer 2 encapsulation, keepalives, and remote interface |
| Incorrect IP address | Check `show ip interface brief` and interface configuration |
| SVI is down/down | Check VLAN existence and active member ports |
| Cannot manage switch from another subnet | Verify `ip default-gateway` and management VLAN connectivity |
| VLAN is missing | Check `show vlan brief` and create the required VLAN |
| CDP neighbors are not displayed | Check `cdp run` and `cdp enable` |
| LLDP neighbors are not displayed | Check `lldp run`, transmit, and receive settings |
| Interface performance is poor | Check speed, duplex, CRC errors, and collisions |
| Configuration disappears after reload | Save using `copy running-config startup-config` |

### Useful Troubleshooting Commands

```bash
show interfaces
show interfaces counters errors
show interfaces status
show ip interface brief
show vlan brief
show running-config
show cdp neighbors detail
show lldp neighbors detail
```
