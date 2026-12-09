# Cisco Device Access Security

## 1. Secure Management Access

Cisco devices can be accessed through different management methods.

The main access methods are:

- Console: Physical access through a console connection.
- VTY: Remote access through virtual terminal lines.
- Telnet: Remote CLI access without encryption.
- SSH: Encrypted remote CLI access.

The objective is to protect management access against unauthorized login attempts and insecure connections.

---

## 2. Secure Console Access

The Console port provides direct physical access to the Cisco CLI.

Console access is commonly used for initial configuration, troubleshooting, and device recovery.

### 2.1 Access Console Line Configuration

    Router> enable
    Router# configure terminal
    Router(config)# line console 0
    Router(config-line)#

### 2.2 Configure Console Password

    Router(config-line)# password Console@123
    Router(config-line)# login
    Router(config-line)# exit

| Command | Purpose |
|---|---|
| `line console 0` | Enters console line configuration mode |
| `password` | Defines the console line password |
| `login` | Enables password verification |
| `exit` | Returns to Global Configuration mode |

**Important:** The `password` command alone does not enforce password authentication. The `login` command is required.

### 2.3 Use Local Username Authentication

A more flexible method is to create a local user account and authenticate console access against the local username database.

Create a local administrator:

    Router(config)# username admin privilege 15 secret Admin@123

Configure console authentication:

    Router(config)# line console 0
    Router(config-line)# login local
    Router(config-line)# exit

| Command | Purpose |
|---|---|
| `username` | Creates a local user account |
| `privilege 15` | Assigns the highest standard privilege level |
| `secret` | Stores a protected password credential |
| `login local` | Uses the local username database for authentication |

### 2.4 Configure Console Session Timeout

Automatically terminate inactive console sessions.

    Router(config)# line console 0
    Router(config-line)# exec-timeout 5 0

This configuration disconnects an inactive session after 5 minutes.

Syntax:

    exec-timeout minutes seconds

To restore the default timeout:

    Router(config-line)# no exec-timeout

Avoid `exec-timeout 0 0` on production devices because it disables automatic session termination.

### 2.5 Enable Synchronous Logging

System messages can interrupt commands while working in the CLI.

Use `logging synchronous` to keep console input readable.

    Router(config)# line console 0
    Router(config-line)# logging synchronous

### 2.6 Complete Console Security Configuration

    Router(config)# username admin privilege 15 secret Admin@123

    Router(config)# line console 0
    Router(config-line)# login local
    Router(config-line)# exec-timeout 5 0
    Router(config-line)# logging synchronous
    Router(config-line)# exit

### Verification

    Router# show running-config
    Router# show users
    Router# show line

**Security Notes:**

- Protect physical access to the Console port.
- Use individual administrator accounts where possible.
- Prefer `secret` over plaintext password configuration.
- Set an appropriate session timeout.
- Console authentication does not replace physical security.

---

## 3. Virtual Terminal Lines (VTY)

VTY stands for Virtual Terminal.

VTY lines provide remote access to the Cisco CLI over the network.

Unlike the Console port, VTY access does not require a physical connection to the device.

Common VTY access protocols include:

- Telnet
- SSH

### 3.1 Identify Available VTY Lines

The number of available VTY lines depends on the device model and IOS version.

Check available lines:

    Router# show line

Common configurations include:

    Router(config)# line vty 0 4

or:

    Router(config)# line vty 0 15

Always verify the available line range before configuration.

### 3.2 Configure Local Authentication for VTY

Create a local account:

    Router(config)# username admin privilege 15 secret Admin@123

Configure VTY authentication:

    Router(config)# line vty 0 4
    Router(config-line)# login local
    Router(config-line)# exec-timeout 5 0
    Router(config-line)# exit

The device now uses its local username database to authenticate remote management sessions.

### 3.3 Verify VTY Configuration

    Router# show running-config
    Router# show users
    Router# show line

---

## 4. Telnet

Telnet is a remote terminal protocol that allows administrators to access a Cisco device through the network.

It uses TCP port 23.

**Security limitation:** Telnet does not encrypt login credentials or CLI traffic. It should not be used for production device management.

### 4.1 Enable Telnet Access

Create a local user:

    Router(config)# username admin privilege 15 secret Admin@123

Configure VTY lines:

    Router(config)# line vty 0 4
    Router(config-line)# login local
    Router(config-line)# transport input telnet
    Router(config-line)# exit

### 4.2 Understand transport input

The `transport input` command specifies which protocols are allowed for incoming VTY connections.

| Command | Purpose |
|---|---|
| `transport input telnet` | Allows incoming Telnet connections |
| `transport input ssh` | Allows incoming SSH connections |
| `transport input telnet ssh` | Allows both protocols |
| `transport input all` | Allows all supported incoming transport protocols |
| `transport input none` | Disables incoming VTY transport connections |

### 4.3 Connect to the Device Using Telnet

From a Windows PC, open Command Prompt:

    telnet 10.10.10.254

Enter the configured username and password when prompted.

The Telnet client must be available on the PC, and network connectivity to the device must exist.

### 4.4 Verify Telnet Access

On the Cisco device:

    Router# show users
    Router# show line

Check the VTY configuration:

    Router# show running-config

### 4.5 Disable Telnet and Allow SSH Only

After completing the Telnet lab, restrict VTY access to SSH:

    Router(config)# line vty 0 4
    Router(config-line)# transport input ssh
    Router(config-line)# exit

---

## 5. Secure Shell (SSH)

SSH stands for Secure Shell.

It provides encrypted remote access to the Cisco CLI.

SSH is preferred over Telnet because it protects authentication credentials and management traffic during transmission.

SSH commonly uses TCP port 22.

### 5.1 Requirements for SSH Configuration

Before enabling SSH, configure:

1. A hostname.
2. An IP domain name.
3. A local username and secret.
4. An RSA key pair.
5. SSH version 2.
6. VTY authentication and transport settings.

### 5.2 Configure Hostname and Domain Name

    Router(config)# hostname R1
    R1(config)# ip domain name lab.local

The hostname and domain name are used when generating the RSA identity for SSH.

### 5.3 Create a Local Administrator Account

    R1(config)# username admin privilege 15 secret Admin@123

### 5.4 Generate RSA Keys

    R1(config)# crypto key generate rsa modulus 2048

RSA keys are used by the SSH server for cryptographic operations.

The supported key sizes depend on the platform and IOS version.

Use a key size that meets the device's security policy and capabilities.

### 5.5 Enable SSH Version 2

    R1(config)# ip ssh version 2

SSH version 2 is preferred over SSH version 1.

### 5.6 Configure VTY for SSH

    R1(config)# line vty 0 4
    R1(config-line)# login local
    R1(config-line)# transport input ssh
    R1(config-line)# exec-timeout 5 0
    R1(config-line)# exit

### 5.7 Complete SSH Configuration

    R1(config)# hostname R1
    R1(config)# ip domain name lab.local

    R1(config)# username admin privilege 15 secret Admin@123

    R1(config)# crypto key generate rsa modulus 2048
    R1(config)# ip ssh version 2

    R1(config)# line vty 0 4
    R1(config-line)# login local
    R1(config-line)# transport input ssh
    R1(config-line)# exec-timeout 5 0
    R1(config-line)# exit

### 5.8 Connect to the Device Using SSH

From Windows PowerShell or Command Prompt:

    ssh -l admin 10.10.10.254

Enter the local administrator password when prompted.

### 5.9 Verify SSH Configuration

    R1# show ip ssh
    R1# show ssh
    R1# show users
    R1# show running-config

### 5.10 Disable SSH Access

To prevent incoming SSH connections through VTY:

    R1(config)# line vty 0 4
    R1(config-line)# transport input none

To remove the SSH RSA keys, use the platform-supported RSA key removal command. Removing the keys also affects SSH server operation.

**Important Notes:**

- SSH requires IP connectivity to the device.
- SSH version 2 should be used.
- `transport input ssh` prevents incoming Telnet connections on the configured VTY lines.
- The VTY line range must cover all remote access lines.
- Do not close the existing management session until a new SSH session has been tested.

---

## 6. Transport Input and Transport Output

The `transport` command controls the protocols used by terminal lines.

It is configured under line configuration mode.

### 6.1 Transport Input

`transport input` controls incoming connections to the Cisco device.

Example:

    Router(config)# line vty 0 4
    Router(config-line)# transport input ssh

Only SSH connections are permitted through these VTY lines.

### 6.2 Transport Output

`transport output` controls outgoing connections initiated from the device through a terminal line.

Example:

    Router(config)# line vty 0 4
    Router(config-line)# transport output ssh

### 6.3 Input vs Output

| Command | Direction | Purpose |
|---|---|---|
| `transport input` | Toward the device | Controls incoming remote connections |
| `transport output` | From the device | Controls outgoing terminal connections |

### 6.4 Disable Incoming and Outgoing Connections

    Router(config)# line vty 0 4
    Router(config-line)# transport input none
    Router(config-line)# transport output none

**Note:** `transport input` and `transport output` control different directions. Restricting one does not automatically restrict the other.

---

## 7. Access Control List (ACL) for VTY Access

An Access Control List (ACL) is used to permit or deny network traffic based on defined conditions.

For device management, a standard ACL can restrict which source IP addresses are allowed to establish VTY sessions.

### 7.1 Management Access Scenario

Assume the following network:

| Device | IP Address |
|---|---|
| Router R1 | 10.10.10.254 |
| Administrator PC | 10.10.10.10 |
| Management Network | 10.10.10.0/24 |

Requirement:

Only the management network should be allowed to access the device through VTY.

### 7.2 Create a Standard ACL

    R1(config)# access-list 10 permit 10.10.10.0 0.0.0.255

The wildcard mask `0.0.0.255` matches addresses in the `10.10.10.0/24` subnet.

An implicit deny exists at the end of the ACL.

### 7.3 Apply ACL to VTY Lines

    R1(config)# line vty 0 4
    R1(config-line)# access-class 10 in
    R1(config-line)# exit

The `access-class` command applies an ACL to incoming or outgoing VTY connections.

### 7.4 Verify ACL Configuration

    R1# show access-lists
    R1# show running-config

### 7.5 Remove ACL from VTY Lines

    R1(config)# line vty 0 4
    R1(config-line)# no access-class 10 in

### Important Notes

- A standard ACL filters based on source IPv4 addresses.
- `access-class` is used for controlling VTY access.
- `ip access-group` is used to apply an ACL to an interface for packet filtering; it is not a replacement for VTY `access-class`.
- Apply the ACL to all VTY lines used for remote management.
- Verify that the administrator's source IP is permitted before applying the ACL.

---

## 8. Combined Secure SSH and ACL Configuration

This scenario combines local authentication, SSH, session timeout, and source IP filtering.

### Network Scenario

| Parameter | Value |
|---|---|
| Router | R1 |
| Router Management IP | 10.10.10.254 |
| Administrator PC | 10.10.10.10 |
| Management Subnet | 10.10.10.0/24 |
| SSH Version | 2 |

### Step 1: Configure Hostname and Domain

    R1(config)# hostname R1
    R1(config)# ip domain name lab.local

### Step 2: Create Local Administrator

    R1(config)# username admin privilege 15 secret Admin@123

### Step 3: Generate RSA Keys

    R1(config)# crypto key generate rsa modulus 2048
    R1(config)# ip ssh version 2

### Step 4: Create Management ACL

    R1(config)# access-list 10 permit 10.10.10.0 0.0.0.255

### Step 5: Secure VTY Lines

    R1(config)# line vty 0 4
    R1(config-line)# login local
    R1(config-line)# transport input ssh
    R1(config-line)# access-class 10 in
    R1(config-line)# exec-timeout 5 0
    R1(config-line)# exit

### Step 6: Verify Configuration

    R1# show ip ssh
    R1# show access-lists
    R1# show users
    R1# show running-config

### Step 7: Test SSH Connectivity

From the authorized administrator PC:

    ssh -l admin 10.10.10.254

Test access from a source outside the permitted subnet as well. That connection should be denied by the VTY ACL.

---

## 9. Authentication, Authorization, and Accounting (AAA)

AAA is a security framework used to control access to network devices and track administrative activity.

AAA consists of three independent functions.

### 9.1 Authentication

**Question: Who wants to access the network device?**

Authentication verifies the identity of a user.

Example:

    Username: admin
    Password: ********

### 9.2 Authorization

**Question: What is the user allowed to do?**

Authorization determines which services, commands, or resources an authenticated user can access.

### 9.3 Accounting

**Question: What did the user do?**

Accounting records user activity, such as:

- Login and logout events.
- EXEC session activity.
- Administrative command execution.
- Session duration.

### 9.4 AAA Architecture

                Administrator
                      |
                      | Access Request
                      v
              +---------------+
              | Network Device|
              | Router / SW1  |
              +---------------+
                      |
                      | AAA Request
                      v
              +---------------+
              |   AAA Server  |
              | Cisco ISE     |
              +---------------+
                      |
              Authentication
              Authorization
              Accounting
                      |
                      v
                Access Decision

### 9.5 AAA Components

| Component | Purpose |
|---|---|
| AAA Server | Centralized identity and access policy service |
| AAA-Configured Device | Router or switch requesting AAA services |
| AAA Mechanism | Authentication, authorization, and accounting |
| Access Request | Request sent to verify a user's access |

### 9.6 Common AAA Protocols

Two common protocols used for AAA services are RADIUS and TACACS+.

| Feature | RADIUS | TACACS+ |
|---|---|---|
| Transport | UDP | TCP |
| Default Authentication Port | 1812 | 49 |
| Default Accounting Port | 1813 | 49 |
| Main Use | Network access authentication | Network device administration |
| Encryption | Protects the password field; other packet attributes are not generally encrypted | Encrypts the packet body, apart from the header |
| Command Authorization | Limited compared with TACACS+ | Supports granular command authorization |

**Typical use cases:**

- RADIUS: End-user network access, VPN authentication, and network access control.
- TACACS+: Administrator access to Cisco routers and switches, including command-level authorization.

### 9.7 Cisco Identity Services Engine (ISE)

Cisco Identity Services Engine (ISE) is Cisco's centralized identity and network access policy platform.

It can provide services such as:

- RADIUS authentication.
- Network access authorization.
- Device administration using TACACS+.
- Policy enforcement.
- Access activity and accounting.

ISE can integrate with external identity stores.

### 9.8 LDAP

LDAP stands for Lightweight Directory Access Protocol.

It is used to access and query directory information.

In network environments, LDAP can provide identity information to centralized authentication systems.

For example, Cisco ISE can integrate with an external LDAP identity source.

**Important distinction:**

- LDAP is a directory access protocol.
- RADIUS and TACACS+ are commonly used to exchange AAA information between network devices and AAA services.
- LDAP is not a direct replacement for RADIUS or TACACS+ in standard Cisco device-management configurations.

---

## 10. Configure AAA with Local Authentication

Before using an external AAA server, it is useful to understand local AAA authentication.

### 10.1 Enable AAA

    Router(config)# aaa new-model

This command enables the AAA framework globally.

### 10.2 Create a Local User

    Router(config)# username admin privilege 15 secret Admin@123

### 10.3 Configure Local AAA Authentication

    Router(config)# aaa authentication login default local

This creates the default login authentication method list and uses the local user database.

### 10.4 Apply AAA Authentication to Console

    Router(config)# aaa authentication login CONSOLE local

    Router(config)# line console 0
    Router(config-line)# login authentication CONSOLE
    Router(config-line)# exit

### 10.5 Apply AAA Authentication to VTY

    Router(config)# line vty 0 4
    Router(config-line)# login authentication default
    Router(config-line)# transport input ssh
    Router(config-line)# exit

### 10.6 Verify AAA Configuration

    Router# show running-config
    Router# show users

**Important:** Configure and test a working authentication path before disconnecting an existing administrative session.

---

## 11. Configure AAA with TACACS+

TACACS+ allows a network device to communicate with a centralized server for administrator authentication, authorization, and accounting.

The following example uses a TACACS+ server at `10.10.10.100`.

### 11.1 Define the TACACS+ Server

    Router(config)# tacacs server TAC1
    Router(config-server-tacacs)# address ipv4 10.10.10.100
    Router(config-server-tacacs)# key TACACS-Shared-Key
    Router(config-server-tacacs)# exit

### 11.2 Create a TACACS+ Server Group

    Router(config)# aaa group server tacacs+ TAC-GROUP
    Router(config-sg-tacacs+)# server name TAC1
    Router(config-sg-tacacs+)# exit

### 11.3 Enable AAA

    Router(config)# aaa new-model

### 11.4 Configure Authentication

    Router(config)# aaa authentication login default group TAC-GROUP local

The device first attempts authentication through TACACS+.

If the TACACS+ server is unavailable or returns an error, the local user database is used as the fallback method.

A rejected username or password does not normally trigger fallback to the next method.

### 11.5 Configure EXEC Authorization

    Router(config)# aaa authorization exec default group TAC-GROUP local if-authenticated

This requests authorization for the user's EXEC session.

The exact authorization result depends on the server policy and the configured fallback methods.

### 11.6 Configure Accounting

    Router(config)# aaa accounting exec default start-stop group TAC-GROUP

Record privileged-level command activity:

    Router(config)# aaa accounting commands 15 default start-stop group TAC-GROUP

### 11.7 Apply AAA to VTY

    Router(config)# line vty 0 4
    Router(config-line)# login authentication default
    Router(config-line)# transport input ssh
    Router(config-line)# exit

### 11.8 Verify TACACS+ Configuration

    Router# show running-config
    Router# show aaa servers
    Router# show users

Depending on IOS version, additional TACACS+ statistics and debugging commands may be available.

**Important Notes:**

- The TACACS+ server must have the network device registered as a client.
- The shared secret must match on both sides.
- The server must have appropriate administrator policies.
- Network reachability between the device and server is required.
- Keep a working local or console recovery path while testing AAA.

---

## 12. Configure AAA with RADIUS

RADIUS is commonly used for centralized authentication of end users and network access services.

The following example defines a RADIUS server at `10.10.10.101`.

### 12.1 Define the RADIUS Server

    Router(config)# radius server RAD1
    Router(config-radius-server)# address ipv4 10.10.10.101 auth-port 1812 acct-port 1813
    Router(config-radius-server)# key RADIUS-Shared-Key
    Router(config-radius-server)# exit

### 12.2 Create a RADIUS Server Group

    Router(config)# aaa group server radius RAD-GROUP
    Router(config-sg-radius)# server name RAD1
    Router(config-sg-radius)# exit

### 12.3 Enable AAA

    Router(config)# aaa new-model

### 12.4 Configure Authentication

    Router(config)# aaa authentication login default group RAD-GROUP local

The device first attempts authentication through the RADIUS server and uses the local database if the server is unavailable.

### 12.5 Configure EXEC Authorization

    Router(config)# aaa authorization exec default group RAD-GROUP local if-authenticated

### 12.6 Configure Accounting

    Router(config)# aaa accounting exec default start-stop group RAD-GROUP

### 12.7 Apply AAA to VTY

    Router(config)# line vty 0 4
    Router(config-line)# login authentication default
    Router(config-line)# transport input ssh
    Router(config-line)# exit

### 12.8 Verify RADIUS Configuration

    Router# show running-config
    Router# show aaa servers
    Router# show users

**Important Notes:**

- RADIUS uses UDP.
- The shared secret must match the server configuration.
- The RADIUS server must recognize the network device as an authorized client.
- Authentication and accounting policies must be configured on the server.
- Server reachability and firewall rules must permit the required traffic.

---

## 13. Configure Security Banner

A banner displays a warning or notification when someone connects to a Cisco device.

Banners are commonly used to notify users that access is restricted to authorized personnel.

### 13.1 Configure Message of the Day (MOTD) Banner

    Router(config)# banner motd #Authorized access only. Unauthorized use is prohibited.#

The `#` character is the delimiter marking the beginning and end of the message.

### 13.2 Configure Login Banner

    Router(config)# banner login #Access is restricted to authorized users only.#

The login banner is displayed before authentication.

### 13.3 Configure EXEC Banner

    Router(config)# banner exec #Administrative session started.#

This banner is displayed after a user starts an EXEC session.

### 13.4 Remove a Banner

    Router(config)# no banner motd

Other banners can be removed using their corresponding `no banner` commands.

### 13.5 Verify Banner Configuration

    Router# show running-config

**Important Notes:**

- Choose a delimiter that does not appear in the banner text.
- A banner is a warning, not an authentication mechanism.
- Avoid displaying sensitive device or network information in banners.

---

## 14. Network Time Protocol (NTP)

NTP stands for Network Time Protocol.

It synchronizes the system clock of network devices with a reliable time source.

Accurate time is important for:

- Log analysis.
- Security event investigation.
- AAA accounting records.
- Troubleshooting.
- Coordinating events across multiple devices.

NTP commonly uses UDP port 123.

### 14.1 Configure NTP Server

Assume the NTP server address is:

    10.10.10.100

Configure the Cisco device:

    Router(config)# ntp server 10.10.10.100

The device will attempt to synchronize its clock with the configured server.

### 14.2 Verify NTP Status

    Router# show clock
    Router# show ntp status
    Router# show ntp associations

### 14.3 Configure NTP Authentication

NTP authentication helps verify that time updates come from a trusted source.

Example using a shared key:

    Router(config)# ntp authenticate
    Router(config)# ntp authentication-key 10 hmac-sha2-256 NTP-Shared-Key
    Router(config)# ntp trusted-key 10
    Router(config)# ntp server 10.10.10.100 key 10

The NTP server must be configured with the matching authentication key and algorithm.

### 14.4 Verify NTP Authentication

    Router# show running-config
    Router# show ntp status
    Router# show ntp associations

### Important Notes

- NTP synchronizes device clocks; it does not authenticate CLI users.
- The NTP server must be reachable over the network.
- NTP authentication support depends on the platform and IOS version.
- Use a trusted internal or approved external time source.
- Accurate time improves the reliability of security logs and AAA accounting.

---

## 15. Final Secure Device Management Configuration

This example combines the main management security controls.

### Scenario

| Parameter | Value |
|---|---|
| Device | R1 |
| Management IP | 10.10.10.254 |
| Management Network | 10.10.10.0/24 |
| Administrator | admin |
| Remote Protocol | SSH |
| SSH Version | 2 |
| Session Timeout | 5 Minutes |

### Configuration

    ! Hostname and domain
    hostname R1
    ip domain name lab.local

    ! Local administrator
    username admin privilege 15 secret Admin@123

    ! Privileged EXEC protection
    enable secret Enable@123

    ! SSH
    ip ssh version 2
    crypto key generate rsa modulus 2048

    ! Management ACL
    access-list 10 permit 10.10.10.0 0.0.0.255

    ! Console security
    line console 0
    login local
    exec-timeout 5 0
    logging synchronous
    exit

    ! VTY security
    line vty 0 4
    login local
    transport input ssh
    access-class 10 in
    exec-timeout 5 0
    exit

    ! Security banner
    banner motd #Authorized access only.#

    ! NTP
    ntp server 10.10.10.100

    ! Save configuration
    end
    copy running-config startup-config

### Verification Commands

    show running-config
    show ip ssh
    show users
    show line
    show access-lists
    show clock
    show ntp status
    show ntp associations

---

## 16. Troubleshooting

| Problem | Possible Cause | Solution |
|---|---|---|
| Console does not request a password | Missing login authentication | Configure `login local` or `login` |
| Telnet connection fails | Telnet not permitted on VTY | Check `transport input` |
| SSH connection fails | RSA keys or SSH configuration missing | Check hostname, domain, RSA keys, and SSH version |
| SSH login rejected | Incorrect local credentials | Verify local username configuration |
| SSH connection is refused | VTY transport does not allow SSH | Configure `transport input ssh` |
| Administrator cannot connect remotely | ACL blocks the source IP | Check `show access-lists` |
| AAA authentication fails | Incorrect server address or shared secret | Verify server and device configuration |
| AAA server is unreachable | Routing or firewall issue | Check IP connectivity and required ports |
| NTP is not synchronized | Server unreachable or authentication mismatch | Check NTP associations and server settings |
| Sessions remain open too long | Timeout not configured | Configure `exec-timeout` |

### Useful Troubleshooting Commands

    show running-config
    show users
    show line
    show ip ssh
    show ssh
    show access-lists
    show aaa servers
    show clock
    show ntp status
    show ntp associations
    show logging

---

## 17. Security Verification Checklist

- [ ] Console authentication is configured.
- [ ] Local administrator accounts use `secret`.
- [ ] Console session timeout is configured.
- [ ] VTY authentication is configured.
- [ ] Telnet is disabled for production management.
- [ ] SSH version 2 is enabled.
- [ ] RSA keys are generated.
- [ ] VTY access is restricted using an ACL.
- [ ] Incoming VTY transport is restricted to SSH.
- [ ] Appropriate session timeouts are configured.
- [ ] AAA authentication is configured when required.
- [ ] TACACS+ or RADIUS server connectivity is verified.
- [ ] AAA authorization policies are tested.
- [ ] Accounting is configured where required.
- [ ] Security banners are configured.
- [ ] NTP synchronization is verified.
- [ ] Configuration is saved to startup configuration..
