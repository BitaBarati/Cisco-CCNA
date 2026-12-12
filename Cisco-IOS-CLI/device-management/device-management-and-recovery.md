
# Cisco Device Management and Recovery

## 1. Device Management Overview

This document covers practical Cisco device management and recovery procedures.

Topics:

- Router Password Recovery
- Switch Password Recovery
- Cisco IOS Software Recovery
- Configuration Backup
- Configuration Restore
- IOS Image Backup and Restore
- Verification and Troubleshooting

> Important: Recovery procedures depend on the hardware model, bootloader, and IOS version. Always verify the platform-specific procedure before performing recovery.

---

## 2. Router Password Recovery

### 2.1 Requirements

Before starting:

- Physical access to the router.
- Console cable.
- Terminal emulator such as PuTTY.
- Knowledge of the router model and IOS version.

### 2.2 Enter ROMMON Mode

1. Connect to the router using the console port.
2. Open the terminal emulator.
3. Restart the router.
4. Send a Break signal during the boot process.
5. Wait for the ROMMON prompt.

Example:

```text
rommon 1 >
```

### 2.3 Password Recovery Procedure

Password recovery procedures differ by router platform and security configuration.

On compatible legacy Cisco routers, the recovery process involves:

1. Entering ROMMON.
2. Temporarily bypassing the startup configuration.
3. Booting IOS.
4. Loading the original configuration.
5. Updating administrative credentials.
6. Restoring the normal configuration register.
7. Saving and verifying the configuration.

For the exact recovery commands, use the official Cisco procedure for the specific router model and IOS release.

### 2.4 Verify Router Configuration

```text
Router> enable
Router# show version
Router# show running-config
Router# show startup-config
Router# show ip interface brief
```

### 2.5 Configure New Administrative Credentials

After authorized recovery access has been established:

```text
Router# configure terminal

Router(config)# enable secret NewEnablePassword

Router(config)# username admin privilege 15 secret NewAdminPassword

Router(config)# line console 0
Router(config-line)# login local
Router(config-line)# exit
```

Configure SSH-based VTY authentication:

```text
Router(config)# line vty 0 4
Router(config-line)# login local
Router(config-line)# transport input ssh
Router(config-line)# exit
```

> Note: Configure SSH prerequisites, including hostname, domain name, and RSA keys, before enabling SSH access. The supported VTY range depends on the platform.

Save the configuration:

```text
Router(config)# end
Router# copy running-config startup-config
```

Verify:

```text
Router# show running-config
Router# show startup-config
Router# show version
```

---

## 3. Switch Password Recovery

### 3.1 Requirements

Before starting:

- Physical access to the switch.
- Console cable.
- Terminal emulator.
- Exact switch model identification.

### 3.2 Recovery Overview

Traditional Catalyst switches and newer Catalyst platforms may use different bootloader recovery procedures.

The recovery process generally involves:

1. Connecting through the console port.
2. Entering the platform-specific bootloader.
3. Preserving the existing configuration.
4. Booting the switch.
5. Restoring the saved configuration when supported.
6. Updating administrative credentials.
7. Saving and verifying the configuration.

> Important: Do not assume that the MODE-button procedure for Catalyst 2960 switches applies to Catalyst 9000 or other platforms.

### 3.3 Verify Switch Configuration

```text
Switch> enable

Switch# show version
Switch# show running-config
Switch# show startup-config
Switch# show vlan brief
Switch# show interfaces status
```

### 3.4 Configure New Administrative Credentials

After authorized recovery access has been established:

```text
Switch# configure terminal

Switch(config)# enable secret NewEnablePassword

Switch(config)# username admin privilege 15 secret NewAdminPassword

Switch(config)# line console 0
Switch(config-line)# login local
Switch(config-line)# exit
```

Configure VTY authentication:

```text
Switch(config)# line vty 0 15
Switch(config-line)# login local
Switch(config-line)# transport input ssh
Switch(config-line)# exit
```

> Note: Verify the available VTY line range on the switch before configuration.

Save:

```text
Switch(config)# end
Switch# copy running-config startup-config
```

Verify:

```text
Switch# show running-config
Switch# show startup-config
Switch# show version
```

### 3.5 Important Notes

- Password recovery depends on the switch model and bootloader.
- Some switches have password recovery protection enabled.
- Do not delete `config.text` or `vlan.dat` unless a factory reset is explicitly intended.
- A factory reset can remove VLAN information and other configuration data.

---

## 4. Cisco IOS Software Recovery

### 4.1 Identify the Current IOS Image

Display the IOS version:

```text
Router# show version
```

Check flash contents:

```text
Router# dir flash:
```

Check boot configuration:

```text
Router# show boot
```

Identify:

- Current IOS version.
- IOS image filename.
- Available flash storage.
- Configured boot image.

### 4.2 Verify Flash Storage

```text
Router# dir flash:
```

Check whether the required IOS image exists.

Example:

```text
c1900-universalk9-mz.SPA.bin
```

### 4.3 Configure the Boot System

On platforms supporting the classic IOS boot system configuration:

```text
Router# configure terminal

Router(config)# no boot system
Router(config)# boot system flash:c1900-universalk9-mz.SPA.bin

Router(config)# end
```

Save:

```text
Router# copy running-config startup-config
```

Verify:

```text
Router# show running-config | include boot
Router# show boot
```

### 4.4 Copy an IOS Image from a TFTP Server

Example network:

| Device | IP Address |
|---|---|
| Router | 192.168.10.1 |
| TFTP Server | 192.168.10.100 |

Test connectivity:

```text
Router# ping 192.168.10.100
```

Copy the IOS image:

```text
Router# copy tftp: flash:
```

Example interactive session:

```text
Address or name of remote host []? 192.168.10.100

Source filename []? c1900-universalk9-mz.SPA.bin

Destination filename []? c1900-universalk9-mz.SPA.bin
```

Verify the transferred image:

```text
Router# dir flash:
```

### 4.5 Verify IOS Image Integrity

If supported:

```text
Router# verify /md5 flash:c1900-universalk9-mz.SPA.bin
```

Compare the checksum with the official Cisco checksum for the exact IOS image.

### 4.6 Important Notes

- Use an IOS image compatible with the exact hardware model.
- Verify flash capacity before transferring an image.
- Never delete the existing bootable image before verifying the replacement.
- ROMMON commands and image recovery methods vary by platform.
- Follow the official Cisco recovery procedure for the device model.

---

## 5. Configuration Backup

### 5.1 Save Running Configuration

The running configuration is stored in RAM.

Save it to startup configuration:

```text
Router# copy running-config startup-config
```

Short form:

```text
Router# copy run start
```

### 5.2 Display Configurations

Display active configuration:

```text
Router# show running-config
```

Display saved configuration:

```text
Router# show startup-config
```

### 5.3 Backup Configuration to a TFTP Server

Example network:

| Device | IP Address |
|---|---|
| Router | 192.168.10.1 |
| TFTP Server | 192.168.10.100 |

Test connectivity:

```text
Router# ping 192.168.10.100
```

Backup the running configuration:

```text
Router# copy running-config tftp:
```

Example:

```text
Address or name of remote host []? 192.168.10.100

Destination filename [router-confg]? Router-Backup.cfg
```

The configuration file is transferred to the TFTP server.

### 5.4 Backup Startup Configuration

```text
Router# copy startup-config tftp:
```

Enter the TFTP server address and destination filename when prompted.

### 5.5 Backup Configuration to Local Flash

On supported platforms:

```text
Router# copy running-config flash:Router-Backup.cfg
```

Verify:

```text
Router# dir flash:
```

### 5.6 Verify Backup

- Confirm that the file exists on the TFTP server.
- Verify the filename.
- Confirm that the transfer completed successfully.
- Check the saved configuration on the device.

```text
Router# show startup-config
```

---

## 6. Configuration Restore

### 6.1 Restore Configuration from TFTP to Running Configuration

Test connectivity:

```text
Router# ping 192.168.10.100
```

Restore:

```text
Router# copy tftp: running-config
```

Example:

```text
Address or name of remote host []? 192.168.10.100

Source filename []? Router-Backup.cfg

Destination filename [running-config]?
```

This operation merges configuration commands into the current running configuration.

### 6.2 Restore Configuration to Startup Configuration

```text
Router# copy tftp: startup-config
```

Example:

```text
Address or name of remote host []? 192.168.10.100

Source filename []? Router-Backup.cfg

Destination filename [startup-config]?
```

This replaces the saved startup configuration with the downloaded backup.

The restored configuration is loaded during the next normal boot.

### 6.3 Restore from Local Flash

Restore into running configuration:

```text
Router# copy flash:Router-Backup.cfg running-config
```

Restore into startup configuration:

```text
Router# copy flash:Router-Backup.cfg startup-config
```

### 6.4 Save and Verify

After restoring into running configuration:

```text
Router# copy running-config startup-config
```

Verify:

```text
Router# show running-config
Router# show startup-config
Router# show ip interface brief
Router# show ip route
```

### 6.5 Important Command Differences

| Command | Function |
|---|---|
| `copy running-config startup-config` | Saves active configuration |
| `copy startup-config running-config` | Loads saved configuration into RAM |
| `copy tftp: running-config` | Merges downloaded configuration |
| `copy tftp: startup-config` | Replaces saved startup configuration |
| `copy flash:filename running-config` | Loads local backup into active configuration |

> Important: Loading a configuration into running-config does not automatically remove existing commands that are absent from the backup.

---

## 7. IOS Image Backup and Restore

### 7.1 Identify the IOS Image

```text
Router# show version
Router# dir flash:
Router# show boot
```

Identify the correct IOS image filename.

Example:

```text
c1900-universalk9-mz.SPA.bin
```

### 7.2 Backup IOS Image to TFTP

Test connectivity:

```text
Router# ping 192.168.10.100
```

Copy the IOS image:

```text
Router# copy flash:c1900-universalk9-mz.SPA.bin tftp:
```

Example:

```text
Address or name of remote host []? 192.168.10.100

Destination filename [c1900-universalk9-mz.SPA.bin]?
```

Wait for the transfer to complete.

Verify that the image exists on the TFTP server.

### 7.3 Restore IOS Image from TFTP

Check available flash storage:

```text
Router# dir flash:
```

Copy the image:

```text
Router# copy tftp: flash:
```

Example:

```text
Address or name of remote host []? 192.168.10.100

Source filename []? c1900-universalk9-mz.SPA.bin

Destination filename []? c1900-universalk9-mz.SPA.bin
```

Verify:

```text
Router# dir flash:
```

Check integrity:

```text
Router# verify /md5 flash:c1900-universalk9-mz.SPA.bin
```

### 7.4 Configure the Boot Image

On supported classic IOS platforms:

```text
Router# configure terminal

Router(config)# no boot system
Router(config)# boot system flash:c1900-universalk9-mz.SPA.bin

Router(config)# end
```

Save:

```text
Router# copy running-config startup-config
```

Verify:

```text
Router# show running-config | include boot
Router# show boot
Router# show version
```

### 7.5 Verify After Reload

Perform this step only during an approved maintenance window:

```text
Router# reload
```

After reboot:

```text
Router> enable

Router# show version
Router# show boot
Router# dir flash:
```

Confirm that the expected IOS image is running.

---

## 8. Troubleshooting and Verification

### 8.1 Common Problems

| Problem | Possible Cause | Verification |
|---|---|---|
| Router does not enter ROMMON | Break signal not recognized | Check console connection |
| Password recovery unavailable | Recovery protection enabled | Check platform recovery policy |
| Switch does not enter bootloader | Incorrect recovery procedure | Verify switch model |
| TFTP transfer fails | Connectivity or filename issue | Use ping and verify server settings |
| IOS image does not boot | Invalid or incompatible image | Verify image compatibility |
| Configuration restore fails | Incorrect filename or server connectivity | Verify TFTP server |
| Configuration is lost after reload | Running configuration was not saved | Check startup-config |
| Router boots with incorrect image | Incorrect boot configuration | Check show boot |

### 8.2 Useful Verification Commands

```text
show version
show running-config
show startup-config
show flash:
dir flash:
show boot
show ip interface brief
show ip route
show logging
```

### 8.3 Recovery Checklist

- [ ] Verify hardware model and IOS version.
- [ ] Confirm console access.
- [ ] Preserve the original configuration.
- [ ] Verify administrative credentials.
- [ ] Check the configuration register when applicable.
- [ ] Confirm the correct IOS image.
- [ ] Verify image integrity when supported.
- [ ] Save the running configuration.
- [ ] Verify the startup configuration.
- [ ] Confirm normal boot behavior.
- [ ] Test network connectivity.

---

## 9. Operational Recommendations

- Maintain external configuration backups.
- Keep a verified copy of the correct IOS image.
- Test recovery procedures in a lab before production deployment.
- Use secure file transfer methods where supported.
- Protect backup files because they may contain sensitive configuration information.
- Avoid deleting flash files without understanding their purpose.
- Document device models, IOS versions, backup filenames, and recovery procedures.
