
# Cisco Local and Connected Routes — CLI Configuration and Verification

## 1. Overview

Cisco routers automatically add two important route types to the routing table when an interface has an IP address and is operational:

- **Connected Route (C):** Represents the network directly connected to an active router interface.
- **Local Route (L):** Represents the router's own IP address configured on that interface.

These routes are installed automatically. You do not need to configure them manually.

## 2. Lab Scenario

In this lab, configure two router interfaces and verify the automatically generated Local and Connected routes.

| Interface | IP Address | Subnet Mask | Connected Network |
|---|---|---|---|
| G0/0 | 192.168.10.1 | 255.255.255.0 | 192.168.10.0/24 |
| G0/1 | 192.168.20.1 | 255.255.255.0 | 192.168.20.0/24 |

**Expected routing table entries:**

| Route Type | Destination |
|---|---|
| Connected (C) | 192.168.10.0/24 |
| Local (L) | 192.168.10.1/32 |
| Connected (C) | 192.168.20.0/24 |
| Local (L) | 192.168.20.1/32 |

> Interface names may vary depending on the router model. Check the available interfaces before configuring them.

## 3. Check Router Interfaces

Enter Privileged EXEC mode:

```text
Router> enable
Router#
```

Display interface status and IP addresses:

```text
Router# show ip interface brief
```

This command displays:
- Interface names
- Assigned IP addresses
- Interface status
- Protocol status

Check detailed interface information:

```text
Router# show interfaces
```

Check the configuration of a specific interface:

```text
Router# show running-config interface gigabitEthernet 0/0
```

## 4. Configure Router Interfaces

Enter Global Configuration mode:

```text
Router# configure terminal
Router(config)#
```

### Configure G0/0

```text
Router(config)# interface gigabitEthernet 0/0
Router(config-if)# description LAN_10
Router(config-if)# ip address 192.168.10.1 255.255.255.0
Router(config-if)# no shutdown
Router(config-if)# exit
```

### Configure G0/1

```text
Router(config)# interface gigabitEthernet 0/1
Router(config-if)# description LAN_20
Router(config-if)# ip address 192.168.20.1 255.255.255.0
Router(config-if)# no shutdown
Router(config-if)# exit
```

Save the configuration:

```text
Router(config)# end
Router# copy running-config startup-config
```

**Why these commands are used:**

| Command | Purpose |
|---|---|
| `interface gigabitEthernet 0/0` | Selects the interface |
| `description LAN_10` | Adds an interface description |
| `ip address` | Assigns an IPv4 address and subnet mask |
| `no shutdown` | Enables the interface |
| `exit` | Returns to the previous configuration mode |
| `copy running-config startup-config` | Saves the configuration |

## 5. Verify Connected and Local Routes

Display the complete IPv4 routing table:

```text
Router# show ip route
```

Example output:

```text
C    192.168.10.0/24 is directly connected, GigabitEthernet0/0
L    192.168.10.1/32 is directly connected, GigabitEthernet0/0
C    192.168.20.0/24 is directly connected, GigabitEthernet0/1
L    192.168.20.1/32 is directly connected, GigabitEthernet0/1
```

**Route codes:**

| Code | Meaning |
|---|---|
| C | Connected |
| L | Local |

### Display Only Connected Routes

```text
Router# show ip route connected
```

Use this command when you want to inspect only directly connected networks.

### Display Only Local Routes

```text
Router# show ip route local
```

Use this command to inspect the router's own interface IP addresses installed in the routing table.

### Check a Specific Network

```text
Router# show ip route 192.168.10.0
```

This command displays routing information for the specified network.

### Check a Specific IP Address

```text
Router# show ip route 192.168.10.1
```

This helps identify the route used to reach a specific destination address.

## 6. Important Difference Between Local and Connected

| Feature | Connected (C) | Local (L) |
|---|---|---|
| Represents | Directly connected network | Router's own interface IP |
| Prefix | Usually the interface subnet | /32 for IPv4 |
| Created automatically | Yes | Yes |
| Requires manual route configuration | No | No |
| Used for | Reaching devices on a directly connected network | Identifying traffic destined for the router itself |

**Example:**

If an interface is configured with:

```text
ip address 192.168.10.1 255.255.255.0
```

The router installs:

```text
C 192.168.10.0/24
L 192.168.10.1/32
```

- `192.168.10.0/24` represents the directly connected network.
- `192.168.10.1/32` represents the router's own interface IP address.

## 7. Troubleshooting

### Problem 1: Connected Route Is Missing

Check the interface:

```text
Router# show ip interface brief
```

Check detailed interface status:

```text
Router# show interfaces gigabitEthernet 0/0
```

Possible causes:
- The interface is administratively down.
- The interface has no IP address.
- The physical connection is unavailable.
- The interface or line protocol is not operational.

If the interface is administratively down:

```text
Router# configure terminal
Router(config)# interface gigabitEthernet 0/0
Router(config-if)# no shutdown
Router(config-if)# end
```

### Problem 2: Interface Has No IP Address

Configure the correct IP address:

```text
Router# configure terminal
Router(config)# interface gigabitEthernet 0/0
Router(config-if)# ip address 192.168.10.1 255.255.255.0
Router(config-if)# no shutdown
Router(config-if)# end
```

### Problem 3: Verify the Routing Table Again

```text
Router# show ip route
```

Confirm that the expected `C` and `L` entries are present.

## 8. Additional Useful CLI Commands

| Command | Purpose |
|---|---|
| `show ip route` | Displays the IPv4 routing table |
| `show ip route connected` | Displays connected routes |
| `show ip route local` | Displays local routes |
| `show ip interface brief` | Displays interface IP addresses and status |
| `show interfaces` | Displays detailed interface information |
| `show running-config` | Displays the active configuration |
| `show running-config interface g0/0` | Displays a specific interface configuration |
| `show ip protocols` | Displays routing protocol information |
| `ping 192.168.10.1` | Tests IP reachability to a destination |
| `traceroute 192.168.10.10` | Displays the Layer 3 path toward a destination |

## 9. Practical Verification Checklist

- [ ] Configure the IP address on G0/0.
- [ ] Configure the IP address on G0/1.
- [ ] Enable both interfaces using `no shutdown`.
- [ ] Verify interface status using `show ip interface brief`.
- [ ] Display the routing table using `show ip route`.
- [ ] Identify routes marked with `C`.
- [ ] Identify routes marked with `L`.
- [ ] Verify the `/24` Connected routes.
- [ ] Verify the `/32` Local routes.
- [ ] Save the configuration.

## 10. Key Points

- Connected routes are created automatically for directly connected networks.
- Local routes are created automatically for the router's own interface IP addresses.
- Both route types appear in the routing table when the relevant interface is operational.
- Local IPv4 routes use a `/32` prefix.
- Connected IPv4 routes use the subnet prefix configured on the interface.
- Use `show ip route` to inspect routing information.
- Use `show ip interface brief` to troubleshoot interface status.
