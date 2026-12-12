````
# Cisco Device Management and Recovery

## 1. Device Management Overview

Cisco device management includes maintaining configurations, recovering administrative access, restoring IOS software, and protecting configuration backups.

This document covers:

- Router Password Recovery
- Switch Password Recovery
- Cisco IOS Software Recovery
- Configuration Backup
- Configuration Restore
- Configuration Migration Between Devices
- IOS Image Backup and Restore
- Troubleshooting

> **Important:** Recovery procedures depend on the hardware model, bootloader, and IOS/IOS XE version. Always verify the platform-specific procedure before performing recovery operations. Some procedures can cause configuration loss or service interruption.

---

## 2. Router Password Recovery

Router password recovery is used when an administrator loses access to a Cisco router because of a forgotten password.

On supported traditional Cisco IOS routers, recovery may be performed through the Console port and ROMMON.

### 2.1 Requirements

- Authorized physical access to the router.
- Console cable and terminal emulator.
- Ability to restart the router.
- Platform-supported password recovery procedure.
- An approved maintenance window, if the router is in production.

### 2.2 Recovery Process Overview

The general recovery workflow is:

1. Connect to the router through the Console port.
2. Restart the router.
3. Enter the platform's recovery environment.
4. Use the supported recovery procedure to regain administrative access.
5. Preserve and review the original configuration.
6. Configure new credentials.
7. Restore normal boot settings.
8. Save and verify the recovered configuration.

### 2.3 Enter ROMMON Mode

On supported platforms, ROMMON (ROM Monitor) provides a recovery environment used for troubleshooting and boot operations.

Connect to the router using a terminal emulator and follow the model-specific procedure to enter ROMMON.

The prompt may appear as:

```text
rommon 1 >
```

The method for entering ROMMON differs between router families and software versions.

### 2.4 Recovery Configuration

On some traditional IOS routers, the configuration register controls how the device boots.

The commonly used normal configuration register value is:

```text
0x2102
```

Some older recovery procedures use a temporary configuration-register setting to bypass the saved startup configuration. The exact recovery sequence is platform-dependent and should only be performed using the manufacturer's documented procedure.

### 2.5 Configure New Credentials

After regaining authorized administrative access, configure new credentials.

Enter Global Configuration mode:

```text
Router# configure terminal
```

Configure a new enable secret:

```text
Router(config)# enable secret NewEnable@123
```

Create a local administrator:

```text
Router(config)# username admin privilege 15 secret NewAdmin@123
```

Configure console authentication:

```text
Router(config)# line console 0
Router(config-line)# login local
Router(config-line)# exit
```

### 2.6 Restore Normal Boot Settings

On supported traditional IOS routers, the normal configuration register is commonly:

```text
Router(config)# config-register 0x2102
```

Verify the expected configuration-register value for the specific platform before applying it.

### 2.7 Save and Verify

```text
Router(config)# end
Router# copy running-config startup-config
```

Verify the recovered configuration:

```text
Router# show version
Router# show running-config
Router# show startup-config
```

**Important Notes:**

- Password recovery procedures are platform-specific.
- Some devices have password recovery disabled through security settings.
- Do not overwrite the original startup configuration with an incomplete configuration.
- Confirm that the normal boot settings have been restored.
- Test the new credentials before ending the maintenance session.
- Protect the device's physical Console access.

---

## 3. Switch Password Recovery

Switch password recovery is used when an administrator loses access to a Cisco Catalyst switch.

Recovery procedures vary significantly between Catalyst families. Older Catalyst models and newer Catalyst platforms may use different bootloader and recovery mechanisms.

### 3.1 Requirements

- Authorized physical access to the switch.
- Console connection.
- Terminal emulator.
- Access to the switch power source.
- Platform-specific recovery documentation.
- An approved maintenance window.

### 3.2 Identify the Switch Platform

Before attempting recovery, identify the switch model and software version when possible.

Useful commands, if the device is accessible:

```text
Switch# show version
Switch# show inventory
```

The recovery procedure for a legacy Catalyst 2960 should not automatically be applied to Catalyst 9000 or other newer platforms.

### 3.3 Legacy Catalyst Recovery Considerations

Some older Catalyst switches use a bootloader prompt and a flash filesystem for recovery.

The bootloader prompt may look like:

```text
switch:
```

The available commands and recovery options depend on the exact switch model and bootloader version.

### 3.4 Preserve the Original Configuration

On some legacy platforms, the saved configuration is stored in a file named:

```text
config.text
```

Before making changes, identify and preserve the original configuration using the recovery procedure documented for that switch.

Do not delete or overwrite configuration files unless the platform-specific recovery instructions explicitly require it.

### 3.5 Configure New Credentials

After authorized access has been restored, configure new credentials.

```text
Switch# configure terminal
```

Set a new enable secret:

```text
Switch(config)# enable secret NewEnable@123
```

Create a local administrator:

```text
Switch(config)# username admin privilege 15 secret NewAdmin@123
```

Configure console authentication:

```text
Switch(config)# line console 0
Switch(config-line)# login local
Switch(config-line)# exit
```

### 3.6 Save and Verify

```text
Switch(config)# end
Switch# copy running-config startup-config
```

Verify:

```text
Switch# show running-config
Switch# show startup-config
Switch# show version
Switch# show users
```

**Important Notes:**

- The recovery method depends on the Catalyst model and bootloader.
- Legacy `config.text` procedures are not universal.
- Do not apply legacy recovery instructions to Catalyst 9000 devices without checking their platform-specific documentation.
- Preserve the original configuration before making changes.
- Password recovery may be disabled by device security settings.

---

## 4. Cisco IOS Software Recovery

Cisco IOS is the operating system responsible for controlling Cisco network devices.

IOS recovery may be required when a device cannot boot normally because its system image is missing, damaged, or incorrectly configured.

### 4.1 Identify the Current IOS Version

```text
Router# show version
```

This command displays information such as:

- IOS or IOS XE version.
- Hardware model.
- System image information.
- Memory information.
- Configuration register.

### 4.2 Check Available Flash Storage

```text
Router# dir flash:
```

Example:

```text
Directory of flash:/

isr4300-universalk9.16.12.04.SPA.bin
```

The image filename depends on the device model and software release.

### 4.3 Check Boot Configuration

```text
Router# show boot
```

Check whether the configured system image exists in flash.

The available boot verification commands vary by platform.

### 4.4 Back Up the Existing IOS Image

Before replacing or recovering an IOS image, keep a verified copy of the existing image whenever possible.

Example:

```text
Router# copy flash: tftp:
```

Follow the prompts:

```text
Source filename []? isr4300-universalk9.16.12.04.SPA.bin
Address or name of remote host []? 192.168.10.100
Destination filename []? isr4300-backup.bin
```

The TFTP server must be reachable from the router.

### 4.5 Transfer a New IOS Image to Flash

Example:

| Parameter | Value |
|---|---|
| TFTP Server | 192.168.10.100 |
| Destination | flash: |
| IOS Image | new-ios-image.bin |

On platforms supporting the traditional copy operation:

```text
Router# copy tftp: flash:
```

Enter the TFTP server address:

```text
Address or name of remote host []? 192.168.10.100
```

Enter the source filename:

```text
Source filename []? new-ios-image.bin
```

Enter the destination filename when prompted.

Wait until the transfer completes successfully.

### 4.6 Verify the IOS Image

Check flash contents:

```text
Router# dir flash:
```

Where supported, verify the image checksum:

```text
Router# verify /md5 flash:new-ios-image.bin
```

Compare the calculated checksum with the checksum published by Cisco for the exact image.

A successful transfer does not automatically guarantee that the image is valid or compatible.

> **Security note:** MD5 is useful for detecting accidental file corruption when comparing against a trusted published checksum, but it is not suitable for modern cryptographic security. Prefer a stronger checksum or signature verification method when supported and provided by the vendor.

### 4.7 Configure the Boot System

On platforms supporting the traditional IOS boot system command:

```text
Router(config)# boot system flash:new-ios-image.bin
```

Verify the boot configuration:

```text
Router# show boot
```

The exact boot command and filesystem syntax vary by platform.

Some IOS XE devices use package-based installation and different boot configuration methods.

### 4.8 Save and Reload

After verifying the image and boot configuration:

```text
Router# copy running-config startup-config
Router# reload
```

After rebooting, verify:

```text
Router# show version
Router# show boot
Router# dir flash:
```

**Important Notes:**

- Always use an IOS image compatible with the exact hardware model.
- Check available flash storage before transferring an image.
- Never interrupt an IOS image transfer.
- Keep a verified backup of the existing image.
- Verify the image checksum or signature using a trusted vendor-provided value.
- Some IOS XE platforms use package-based installation rather than traditional monolithic image booting.
- Bootloader recovery and TFTP recovery commands are platform-specific.

---

## 5. Configuration Backup

Configuration backup protects device settings against accidental deletion, device failure, and configuration errors.

Cisco devices maintain two important configuration files.

### 5.1 Running Configuration

The running configuration is the active configuration stored in RAM.

Display it:

```text
Router# show running-config
```

Changes made to the running configuration take effect immediately, but they may be lost after a reload if they have not been saved.

### 5.2 Startup Configuration

The startup configuration is stored in non-volatile storage and loaded during device startup.

Display it:

```text
Router# show startup-config
```

### 5.3 Save Running Configuration

After making configuration changes:

```text
Router# copy running-config startup-config
```

Alternative:

```text
Router# write memory
```

| Command | Purpose |
|---|---|
| `show running-config` | Displays the active configuration |
| `show startup-config` | Displays the saved startup configuration |
| `copy running-config startup-config` | Saves active changes for the next boot |
| `write memory` | Saves the running configuration on supported platforms |

### 5.4 Back Up Running Configuration to TFTP

Example:

| Parameter | Value |
|---|---|
| Router | R1 |
| TFTP Server | 192.168.10.100 |
| Backup Filename | R1-running-backup.cfg |

Execute:

```text
R1# copy running-config tftp:
```

Follow the prompts:

```text
Address or name of remote host []? 192.168.10.100
Destination filename [R1-confg]? R1-running-backup.cfg
```

Wait for the transfer to complete.

### 5.5 Back Up Startup Configuration to TFTP

```text
R1# copy startup-config tftp:
```

Enter:

```text
Address or name of remote host []? 192.168.10.100
Destination filename [R1-confg]? R1-startup-backup.cfg
```

This creates a separate backup of the saved configuration.

### 5.6 Back Up Configuration to Local Flash

On platforms supporting the required filesystem and copy operations:

```text
R1# copy running-config flash:R1-backup.cfg
```

Verify the file:

```text
R1# dir flash:
```

### 5.7 Back Up Configuration Using SCP

SCP provides encrypted file transfer over SSH.

On platforms supporting SCP server functionality:

```text
R1(config)# ip scp server enable
```

Configure the required SSH settings and a local user account.

The actual SCP transfer syntax depends on the device platform and SCP client.

**Important Notes:**

- Back up both running-config and startup-config when appropriate.
- Protect backup files because they may contain sensitive network information.
- TFTP does not encrypt file transfers.
- Prefer secure transfer methods such as SCP where supported.
- Store backups in a protected location.
- Verify that backup files can be accessed and restored.

---

## 6. Restore Configuration from Backup

Configuration restoration is used when a device needs to recover a previous configuration or when settings must be transferred to another compatible device.

### 6.1 Restore Configuration from TFTP to Startup Configuration

Example:

| Parameter | Value |
|---|---|
| TFTP Server | 192.168.10.100 |
| Backup File | R1-startup-backup.cfg |

Execute:

```text
Router# copy tftp: startup-config
```

Enter:

```text
Address or name of remote host []? 192.168.10.100
Source filename []? R1-startup-backup.cfg
Destination filename [startup-config]?
```

This replaces the saved startup configuration with the backup file.

Reload the device during an approved maintenance window:

```text
Router# reload
```

The restored startup configuration will be loaded during boot.

### 6.2 Restore Configuration Directly to Running Configuration

```text
Router# copy tftp: running-config
```

Enter the TFTP server address and backup filename.

This applies configuration commands to the active running configuration.

> **Important:** Copying a configuration file into running-config generally merges configuration commands. It does not necessarily remove settings that are absent from the backup file.

### 6.3 Restore Configuration from Local Flash

On supported platforms:

```text
Router# copy flash:R1-backup.cfg running-config
```

This applies the saved file to the active configuration.

### 6.4 Save the Restored Configuration

After reviewing the restored settings:

```text
Router# copy running-config startup-config
```

### 6.5 Verify Restoration

```text
Router# show running-config
Router# show startup-config
Router# show ip interface brief
Router# show vlan brief
Router# show interfaces status
```

Check that important settings, including IP addresses, VLANs, routing, and management access, have been restored correctly.

---

## 7. Backup and Restore Configuration Between Devices

Configuration migration is useful when replacing a failed device or deploying a similar configuration on another router.

### 7.1 Back Up the Original Device

On the original router:

```text
Router1# copy running-config tftp:
```

Example:

```text
Address or name of remote host []? 192.168.10.100
Destination filename []? Router1-backup.cfg
```

### 7.2 Review the Backup File

Before applying the file to another device:

- Check interface names.
- Check IP addresses.
- Check the hostname.
- Check VLAN and routing configuration.
- Review authentication and AAA commands.
- Remove or adapt device-specific settings when necessary.
- Review certificates, keys, and other device-specific information.
- Protect passwords and other sensitive information.

### 7.3 Restore on the New Device

On the destination router:

```text
Router2# copy tftp: running-config
```

Enter:

```text
Address or name of remote host []? 192.168.10.100
Source filename []? Router1-backup.cfg
```

Review the resulting configuration carefully.

### 7.4 Save the New Configuration

```text
Router2# copy running-config startup-config
```

### 7.5 Verify the New Device

```text
Router2# show running-config
Router2# show ip interface brief
Router2# show version
```

**Important:** A configuration from one device model may not be fully compatible with another model. Interface names, available commands, and hardware capabilities must be checked before migration.

---

## 8. TFTP Connectivity Troubleshooting

Before performing a backup or restore operation, verify connectivity to the TFTP server.

### 8.1 Test Connectivity

```text
Router# ping 192.168.10.100
```

A successful response confirms basic IP connectivity.

It does not guarantee that the TFTP service is available.

### 8.2 Check the Routing Table

```text
Router# show ip route
```

Verify that the device has a valid route to the TFTP server.

### 8.3 Check Interface Status

```text
Router# show ip interface brief
```

Verify that the relevant interface is operational and has the expected IP address.

### 8.4 Common Problems

| Problem | Possible Cause | Solution |
|---|---|---|
| TFTP server unreachable | Routing or IP configuration issue | Check IP address, gateway, and routes |
| File transfer fails | TFTP service is unavailable | Check the TFTP server and firewall |
| File not found | Incorrect filename or directory | Verify the source filename and server directory |
| Not enough flash space | Insufficient storage | Check `dir flash:` |
| IOS image fails verification | Corrupted or incorrect image | Compare the checksum and obtain a valid image |
| Restored configuration causes errors | Device incompatibility | Review platform-specific commands |
| Configuration changes disappear after reboot | Running configuration was not saved | Use `copy running-config startup-config` |
| SCP transfer fails | SSH or SCP service is not configured | Check SSH settings, SCP support, and user permissions |

---

## 9. Useful Device Management Commands

| Command | Purpose |
|---|---|
| `show version` | Displays IOS version and hardware information |
| `show running-config` | Displays active configuration |
| `show startup-config` | Displays saved configuration |
| `show boot` | Displays boot configuration on supported platforms |
| `dir flash:` | Lists files in flash storage |
| `copy running-config startup-config` | Saves current configuration |
| `copy running-config tftp:` | Backs up running configuration |
| `copy startup-config tftp:` | Backs up startup configuration |
| `copy tftp: running-config` | Applies a remote configuration to RAM |
| `copy tftp: startup-config` | Replaces the saved startup configuration |
| `copy flash: running-config` | Applies a local configuration file |
| `verify /md5` | Calculates an MD5 checksum on supported platforms |
| `reload` | Restarts the device |
| `show ip interface brief` | Displays interface IP addresses and status |
| `show ip route` | Displays the routing table |

---

## 10. Final Device Management Checklist

### Password Recovery

- [ ] Authorized Console access is available.
- [ ] Router recovery procedure is verified for the platform.
- [ ] Switch recovery procedure is verified for the platform.
- [ ] Original configuration is preserved.
- [ ] New administrator credentials are configured.
- [ ] Normal boot settings are restored.
- [ ] Recovered configuration is saved.
- [ ] Administrative access is tested.

### IOS Recovery

- [ ] Correct IOS image is selected.
- [ ] Hardware compatibility is checked.
- [ ] Available flash storage is verified.
- [ ] Image transfer completes successfully.
- [ ] Image checksum or signature is verified.
- [ ] Boot configuration points to the correct image.
- [ ] Device boots successfully.
- [ ] IOS version is verified after reboot.

### Configuration Backup

- [ ] Running configuration is backed up.
- [ ] Startup configuration is backed up.
- [ ] Backup files are stored securely.
- [ ] Backup files are verified.
- [ ] Sensitive information is protected.
- [ ] A restoration procedure is available.

### Configuration Restore

- [ ] Correct backup file is selected.
- [ ] Device compatibility is checked.
- [ ] Existing configuration is protected.
- [ ] Configuration is restored successfully.
- [ ] Interfaces and services are verified.
- [ ] Restored configuration is saved.
- [ ] Management access is tested.
````
