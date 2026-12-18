
# SUBJECT — LINUX
# COMPLETE INTERVIEW QUESTIONS AND ANSWERS

# SECTION 1 — LINUX FUNDAMENTALS

## Q1. What is Linux? Explain Linux architecture and the role of the Linux kernel.

**Answer:**

Linux is an open-source, Unix-like operating system based on the Linux kernel.

It acts as an interface between applications and computer hardware. It manages system resources such as CPU, memory, storage devices and network interfaces.

Linux is widely used in:

- Servers.
- Enterprise storage systems.
- Cloud infrastructure.
- Embedded systems.
- Desktop computers.
- Networking devices.

### Linux Architecture

Linux architecture can be understood through the following layers:

1. **Hardware Layer:** Contains physical components such as CPU, RAM, storage devices and network interfaces.
2. **Kernel Layer:** The kernel manages hardware resources, memory, processes, filesystems and device drivers.
3. **Shell Layer:** The shell provides an interface through which users execute commands and interact with the operating system.
4. **Application and Utility Layer:** Contains applications, utilities and system tools.
5. **User Layer:** Users interact with the operating system through applications or command-line interfaces.

### Architecture Representation

```text
             Users
                |
          Applications
                |
              Shell
                |
             Kernel
                |
             Hardware
        CPU | RAM | Storage
```

### Role of Linux Kernel

The kernel is the core component of Linux.

Its responsibilities include:

- Process management.
- Memory management.
- Device management.
- Filesystem management.
- Hardware communication.
- Resource allocation.

**Example:**

When we execute the `lsblk` command, the application requests information from the operating system. The kernel provides information about the available block devices, and the command displays it.

---

## Q2. What is the difference between Single-User and Multi-User Operating Systems?

**Answer:**

### 1. Single-User Operating System

A single-user operating system is designed primarily for one user to use the system at a time.

Example: Traditional single-user operating system environments.

### 2. Multi-User Operating System

A multi-user operating system allows multiple users to access system resources, potentially simultaneously, with separate accounts and permissions.

Examples:

- Linux.
- Unix.
- Server operating systems.

### Difference

| Single-User OS | Multi-User OS |
|---|---|
| Primarily designed for one user at a time | Supports multiple user accounts and concurrent access |
| Limited multi-user resource management | Provides user isolation and permission management |
| Common in traditional personal computing environments | Common in servers and enterprise environments |

**Interview clarification:**

Modern Windows and Linux systems both support multiple user accounts. Linux is particularly well known for its multi-user administration and remote-access capabilities.

---

## Q3. What is the difference between Linux and Windows? Also explain Desktop OS vs Server OS.

**Answer:**

### Linux vs Windows

| Linux | Windows |
|---|---|
| Open-source kernel and commonly distributed as open-source operating systems | Proprietary operating system developed by Microsoft |
| Available through GUI and CLI | Available through GUI and command-line tools |
| Commonly used in servers and enterprise infrastructure | Commonly used in desktops and servers |
| Case-sensitive filenames in typical Linux filesystems | Typical Windows filesystems are case-preserving and case-insensitive by default |
| Supports multiple users and permissions | Supports multiple users and permissions |
| Uses filesystems such as ext4 and XFS | Commonly uses NTFS and FAT variants |
| Strong shell and command-line administration capabilities | PowerShell and Command Prompt provide command-line administration |

### Desktop OS

A Desktop OS is designed primarily for personal computing and interactive user activities.

Examples:

- Windows 10/11.
- Ubuntu Desktop.
- macOS.

### Server OS

A Server OS is designed to provide services and resources to other systems over a network.

Examples:

- Red Hat Enterprise Linux.
- Ubuntu Server.
- Windows Server.

| Desktop OS | Server OS |
|---|---|
| Focuses on personal computing | Focuses on providing network services |
| Used for browsing, office applications and multimedia | Used for web servers, databases and file sharing |
| Often includes desktop GUI | Often administered through CLI or remote management |
| Optimized for interactive user experience | Optimized for stability, availability and server workloads |

---

# SECTION 2 — LINUX INSTALLATION AND BOOTING

## Q4. What are the different ways to install a Linux Operating System?

**Answer:**

Linux can be installed using different methods depending on the server hardware and environment.

The methods covered in our notes are:

1. Bootable USB/Pen Drive.
2. BMC Virtual Media.
3. Network/PXE Boot.
4. SAN Boot.
5. Virtual Machine Installation.

### 1. Bootable USB Installation

We create a bootable USB containing the Linux ISO and boot the server from that USB device.

### 2. BMC Virtual Media Installation

We log in to the server's BMC management interface and mount the Linux ISO using virtual media.

The server detects it as a virtual CD/DVD device and boots from it.

### 3. PXE/Network Installation

PXE stands for Preboot Execution Environment.

The server boots using its network interface and obtains the required boot information and installation files from a network-based installation server.

### 4. SAN Boot

In SAN boot, the server boots its operating system from a boot LUN provided by an external storage array.

The server accesses the boot LUN through its HBA and SAN connectivity.

### 5. Virtual Machine Installation

We create a VM using a virtualization platform such as VMware or VirtualBox and install Linux using an ISO image.

---

## Q5. Explain the steps to install Linux using a Bootable USB.

**Answer:**

The steps are:

1. Download the required Linux ISO image.
2. Connect a USB drive to a workstation.
3. Use a tool such as Rufus to create a bootable USB.
4. Shut down the server.
5. Insert the bootable USB into the server's USB port.
6. Power on the server.
7. Enter the Boot Menu using the appropriate key, such as F11 or F12, depending on the server.
8. Select the USB device as the boot device.
9. Press Enter.
10. The Linux installation screen will appear.
11. Select the installation language and other required settings.
12. Select the installation disk and configure partitions.
13. Configure the hostname, user account and password.
14. Start the installation.
15. Wait until the installation completes.
16. Remove the USB device.
17. Reboot the server.
18. Verify that Linux boots successfully from the installed disk.

**Important:**

Before selecting the installation disk, verify its identity and capacity carefully. Selecting the wrong disk may destroy existing data.

---

## Q6. Explain how to install Linux using BMC Virtual Media.

**Answer:**

BMC Virtual Media allows us to mount an ISO image remotely without physically inserting a USB drive into the server.

### Steps

1. Connect the workstation to the network through which the BMC is accessible.
2. Identify the BMC IP address.
3. Open a browser and enter the BMC IP address.
4. Log in using the authorized credentials.
5. Open the Virtual Console or Remote Console.
6. Navigate to Virtual Media.
7. Select the virtual CD/DVD option.
8. Browse and select the required Linux ISO.
9. Connect or mount the ISO.
10. Open BIOS/Boot Settings.
11. Configure the virtual CD/DVD as the one-time boot device.
12. Save the changes and reboot the server.
13. The server should boot from the mounted ISO.
14. Follow the normal Linux installation procedure.
15. After installation completes, disconnect or unmount the virtual media.
16. Reboot the server.
17. Verify that the operating system boots from the installed disk.

### Why is BMC Virtual Media useful?

It is useful when servers are located in remote data centers or when physical access to the server is unavailable.

---

## Q7. What is PXE Boot? Explain Linux installation using PXE.

**Answer:**

PXE stands for Preboot Execution Environment.

It allows a server to boot from a network instead of depending on a locally attached USB drive or optical disk.

It is useful when multiple servers need to be installed over a network.

### PXE Installation Steps

1. Power on the server.
2. Enter the Boot Menu.
3. Select Network Boot/PXE Boot.
4. The server sends a DHCP request to obtain network configuration and boot information.
5. The DHCP/PXE infrastructure provides the required network and boot server details.
6. The server downloads the boot files from the PXE server, commonly using TFTP.
7. The Linux installer starts.
8. Select the language, time zone and keyboard layout.
9. Select the installation disk.
10. Configure partitions, hostname and password.
11. Start the installation.
12. After installation completes, reboot the server.
13. Disable PXE boot as the first boot option if it is no longer required.
14. Verify that the server boots from the installed operating system.

**Why do we use PXE Boot?**

PXE is useful for centralized and large-scale OS deployment because administrators can install operating systems on multiple servers through the network.

---

## Q8. What is SAN Boot? Explain the steps to install Linux using SAN Boot.

**Answer:**

SAN Boot means booting a server operating system from a boot LUN provided by an external Storage Area Network.

Instead of booting from an internal server disk, the server accesses its operating system through the SAN infrastructure.

### SAN Boot Installation Steps

1. Create a dedicated Boot LUN on the storage array.
2. Create a host group for the server.
3. Add the server HBA WWPNs to the host group.
4. Map the Boot LUN to the host group.
5. Configure SAN zoning between the server HBA WWPN and storage target port WWPN.
6. Verify that the server can detect the mapped Boot LUN.
7. Open the HBA BIOS during server boot.
8. Configure the mapped Boot LUN as the primary boot device.
9. Mount the Linux ISO using USB, BMC Virtual Media or PXE.
10. Start the Linux installation.
11. When asked to select the installation disk, choose the SAN Boot LUN.
12. Complete the operating system installation.
13. Reboot the server.
14. Verify that the server boots successfully through the SAN path.

### SAN Boot Path

```text
Server
   |
  HBA
   |
SAN Switch
   |
Storage Array
   |
Boot LUN
   |
Linux Operating System
```

**Important interview point:**

In SAN boot environments, correct zoning, LUN mapping, masking and HBA boot configuration are essential.

---

## Q9. Explain the complete Linux Booting Process in a server environment, starting from standby power and ending at the Linux login prompt.

**Answer:**

The Linux booting process in a server environment involves both hardware initialization and operating-system startup.

It begins when AC power is connected to the server and ends when the Linux login prompt appears.

### Stage 1 — AC Power and Standby Power

First, when AC power is connected to the server, the Power Supply Unit (PSU) provides standby power to selected motherboard circuits, including the Baseboard Management Controller (BMC).

The BMC starts its own independent management firmware.

This allows administrators to:

- Monitor server health.
- Check hardware sensors.
- View hardware events.
- Remotely control the server.
- Access supported management functions even when the main host is switched OFF.

### Stage 2 — Main Server Power-On Sequence

When we press the physical power button or send a remote power-on command through the BMC, the motherboard starts the host power-on sequence.

On many server platforms, a Complex Programmable Logic Device (CPLD) coordinates this process.

The CPLD requests the PSU to enable its main power outputs.

The PSU supplies power to the motherboard, and the Voltage Regulator Modules (VRMs) convert it into the required voltage levels for components such as the CPU and memory.

Meanwhile, the PSU monitors its output voltages.

Once they become stable, it sends a Power Good signal, commonly called PWR_OK, to the platform power-control logic.

The CPLD then continues the power sequencing process, enabling the required voltage regulators and checking their Power Good signals.

Once the required power rails and clock signals are stable, the platform releases the necessary hardware reset signals.

This allows the CPU to begin its startup process and PCIe devices to proceed with their initialization.

**Note:** The exact power sequence and the responsibility of the CPLD depend on the server platform.

### Stage 3 — PCIe Link Training

In a server, devices such as NVMe SSDs, RAID controllers and network cards are connected through PCIe.

The PCIe Root Complex provides Root Ports through which these devices connect as Endpoints.

Once the required power and reference clock are available and the PCIe reset signal is released, the Root Port and connected Endpoint begin a process called PCIe link training.

This is controlled by the Link Training and Status State Machine, or LTSSM.

The LTSSM progresses through states such as:

1. Detect.
2. Polling.
3. Configuration.
4. L0.

During this process, the connected devices detect each other, exchange training information and establish the available link width and speed.

Once the training succeeds, the link reaches the active L0 state.

At this point, the physical PCIe connection is established.

This process happens at the hardware level and does not require Linux or its drivers.

PCIe link training can take place alongside the CPU's early startup and firmware execution.

### Stage 4 — CPU Startup and BIOS/UEFI Execution

After the CPU is released from reset, it begins executing instructions from a predefined initial location called the Reset Vector.

This leads to the execution of the motherboard firmware, which can be either Legacy BIOS or modern UEFI.

The firmware first prepares the system hardware.

It initializes components such as:

- System memory.
- Chipset and I/O controllers.
- Supported platform devices.

It also performs hardware checks through a process called POST, which stands for Power-On Self-Test.

During this initialization, the firmware also performs PCIe enumeration.

**Important difference:**

- Link training establishes the physical PCIe connection.
- Enumeration discovers and configures the connected devices.

The firmware scans the PCIe bus hierarchy, reads the devices' configuration information and allocates the required system resources.

This allows it to identify connected devices such as NVMe SSDs and communicate with supported boot devices using its firmware-level drivers.

After hardware initialization, the firmware reads its saved configuration settings and determines the boot priority.

For example, it may be configured to attempt booting from an NVMe SSD first, followed by a USB drive or SATA disk.

### Stage 5 — Bootloader Discovery and Loading

Now the firmware needs to locate and load the bootloader.

This is where Legacy BIOS and UEFI follow different approaches.

**Legacy BIOS Boot:**

In a traditional Legacy BIOS system, the firmware reads the first sector of the selected boot device, called the Master Boot Record or MBR.

It loads the initial boot code into system memory and transfers execution control to it.

When GRUB is installed, this initial component locates and loads the remaining GRUB components until the complete bootloader is available.

**UEFI Boot:**

In a modern UEFI system, the firmware uses boot entries stored in NVRAM.

These entries identify the storage device, partition and EFI application that needs to be executed.

The firmware locates the EFI System Partition, reads the required EFI application and loads it into memory.

When Secure Boot is enabled, the firmware may first execute a trusted intermediate bootloader called shim before launching GRUB.

Although Legacy BIOS and UEFI use different methods to load the bootloader, both paths can reach GRUB.

### Stage 6 — GRUB Bootloader Execution

Once GRUB starts executing, it reads its configuration file, called `grub.cfg`.

This file contains:

- Available operating-system entries.
- Default boot selection.
- Timeout settings.
- Kernel boot parameters.

GRUB displays the boot menu and selects the Linux entry based on the user's selection or the configured default.

After the Linux entry is selected, GRUB loads two important components into system RAM:

1. The Linux kernel image, usually called `vmlinuz`.
2. The initial RAM filesystem image, called `initramfs`.

GRUB also passes the required kernel command-line parameters, including information about the location of the actual root filesystem.

Finally, it transfers execution control to the Linux kernel.

### Stage 7 — Linux Kernel Initialization

Now the Linux kernel begins its initialization.

It prepares:

- Memory management.
- CPU scheduling.
- Interrupt handling.
- Essential kernel components.

It also initializes its PCI subsystem and the appropriate device drivers so that Linux can communicate with the connected hardware.

However, the kernel still needs to locate and access the actual Linux root filesystem.

This is where initramfs becomes important.

### Stage 8 — initramfs and Root Filesystem Discovery

GRUB has already loaded the initramfs image into RAM along with the kernel.

The kernel unpacks this image and uses it as a temporary filesystem environment containing:

- Additional device drivers.
- Utilities.
- Startup scripts.

The kernel then executes a special program called `/init` from this temporary environment.

This program identifies the storage device and partition containing the actual Linux installation.

Depending on the server's storage configuration, it may also prepare components such as:

- Software RAID.
- LVM.
- Encrypted volumes.
- Multipath storage.

Once the correct root partition is identified, the system mounts the actual Linux root filesystem.

In RHEL-based systems, it is commonly mounted at a temporary location called `/sysroot`.

This allows the temporary initramfs environment to access the actual Linux installation while preparing the remaining startup operations.

### Stage 9 — switch_root

Once everything is ready, the system performs an operation called `switch_root`.

This makes the filesystem mounted at `/sysroot` the new root filesystem, represented by `/`.

The filesystem is not copied or moved.

The system simply transitions from the temporary initramfs environment to the actual Linux installation.

### Stage 10 — systemd and System Services

After this transition, the normal Linux startup continues under its main initialization manager.

On most modern Linux distributions, this is called systemd, which manages the system as the first main userspace process, identified by Process ID 1, or PID 1.

Systemd performs operations such as:

- Starting essential services.
- Mounting required filesystems.
- Managing service dependencies.
- Bringing the server into its configured operating state.

In a typical enterprise server, this is generally a multi-user command-line environment.

### Stage 11 — Login Prompt

Finally, systemd starts the appropriate login service.

For a text-based console, a service called `getty` displays the Linux login prompt.

When the user enters their username and password, Linux verifies the credentials.

After successful authentication, it starts the user's configured shell, such as Bash.

At this point, the Linux boot process has completed, and the server is ready for normal operation.

### Complete Boot Sequence

```text
AC Power Connected
        |
Standby Power Available
        |
BMC Initialization
        |
Server Power-On Command
        |
CPLD / Platform Power Sequencing
        |
PSU Main Power Outputs
        |
VRM Power Rails and PWR_OK
        |
Clock and Reset Release
        |
PCIe Link Training (LTSSM)
        |
CPU Reset Vector
        |
BIOS / UEFI Execution
        |
POST and Hardware Initialization
        |
PCIe Enumeration
        |
Boot Device Selection
        |
Legacy BIOS / UEFI Boot Path
        |
GRUB Bootloader
        |
Kernel + initramfs Loaded
        |
Linux Kernel Initialization
        |
initramfs /init
        |
Root Device Discovery
        |
Root Filesystem Mounted at /sysroot
        |
switch_root
        |
systemd (PID 1)
        |
Services and Filesystems
        |
getty
        |
Linux Login Prompt
```

**Important interview distinctions:**

1. Standby power allows selected management circuits to operate while the host is OFF.
2. The PSU provides the required main power outputs when the platform enables them.
3. PCIe link training establishes the physical link; enumeration discovers and configures PCIe devices.
4. BIOS/UEFI initializes the platform and selects a boot device.
5. GRUB loads the kernel and initramfs.
6. initramfs helps the kernel discover and mount the actual root filesystem.
7. systemd manages normal userspace startup and services.

---

## Q10. What is BIOS? What is UEFI? Explain their differences and POST.

**Answer:**

### BIOS

BIOS stands for Basic Input/Output System.

It is firmware that initializes hardware during the boot process and helps the system locate and load the bootloader.

It is traditionally stored in firmware memory on the motherboard.

### UEFI

UEFI stands for Unified Extensible Firmware Interface.

It is a modern firmware interface designed to replace legacy BIOS.

It supports features such as GPT booting, larger boot disks, Secure Boot and EFI boot applications.

### POST

POST stands for Power-On Self-Test.

It is performed during the early startup process to check important hardware components.

If a component fails, the system may generate a POST error code or diagnostic message.

### BIOS vs UEFI

| BIOS | UEFI |
|---|---|
| Traditional firmware interface | Modern firmware interface |
| Commonly uses MBR booting | Commonly used with GPT booting |
| Limited legacy boot capabilities | Supports modern boot features |
| Uses legacy boot code | Loads EFI applications |
| Limited preboot interface capabilities | Supports more advanced preboot capabilities |
| Does not provide UEFI Secure Boot | Supports Secure Boot |

**Important:**

UEFI and GPT are commonly used together, but GPT does not itself mean that every system must boot through UEFI. Firmware configuration and boot mode matter.

---

## Q11. What is MBR and GPT? Explain their differences.

**Answer:**

MBR stands for Master Boot Record.

GPT stands for GUID Partition Table.

Both are partitioning schemes used to define partitions on a storage device.

### MBR

MBR stores boot code and partition information in the first sector of the disk.

In the traditional MBR layout, a 512-byte sector contains:

| Component | Size |
|---|---:|
| Boot code | 446 bytes |
| Partition table | 64 bytes |
| Boot signature | 2 bytes |
| Total | 512 bytes |

The partition table contains four entries, each 16 bytes in size.

Traditionally, MBR supports:

- Up to four primary partition entries.
- Or three primary partitions and one extended partition containing logical partitions.
- Disk sizes up to approximately 2 TB with standard 512-byte logical sectors.

### GPT

GPT is the modern partitioning scheme used for larger storage devices.

It provides:

- Support for large-capacity disks.
- A large number of partitions, depending on the operating system.
- Primary and backup partition metadata.
- Unique partition identifiers.
- Metadata checksums for detecting corruption.

### Difference

| MBR | GPT |
|---|---|
| Master Boot Record | GUID Partition Table |
| Traditional partitioning scheme | Modern partitioning scheme |
| Supports four primary entries | Supports many partitions |
| Extended/logical partition structure is possible | Does not use extended/logical partitions |
| Approximately 2 TB disk-size limitation with standard sectors | Supports much larger disks |
| Commonly paired with BIOS boot | Commonly paired with UEFI boot |

---

## Q12. What is GRUB? Explain the roles of the Linux Kernel, initramfs and systemd during the boot process.

**Answer:**

### GRUB

GRUB stands for GRand Unified Bootloader.

It is a bootloader commonly used in Linux distributions.

Responsibilities:

- Displays the boot menu.
- Provides operating system selection.
- Loads the selected Linux kernel.
- Passes boot parameters to the kernel.

Its configuration is commonly managed through files under `/boot/grub2/` or the EFI boot configuration, depending on the system.

### Kernel

The Linux kernel is the core component of the operating system.

It acts as an interface between software and hardware.

Responsibilities:

- Process management.
- Memory management.
- Device driver management.
- Filesystem management.
- Hardware resource management.

### initramfs

initramfs stands for initial RAM filesystem.

It is a temporary filesystem loaded into memory during the early boot process.

It provides the drivers and tools needed to access the actual root filesystem.

For example, it may contain storage drivers or device-mapper components required to find the root filesystem.

### Init and systemd

Init is traditionally the first userspace process started by the Linux kernel.

It has PID 1.

Modern Linux distributions commonly use systemd as the init system and service manager.

Responsibilities include:

- Starting system services.
- Managing system targets.
- Handling dependencies between services.
- Supporting system startup and shutdown.

**Important interview point:**

The traditional init system and run-level model are still useful to understand, but modern RHEL systems use systemd targets.

---

# SECTION 3 — FILESYSTEM AND USER MANAGEMENT

## Q13. Explain the Linux Filesystem Hierarchy.

**Answer:**

Linux follows a hierarchical filesystem structure.

All files and directories are organized under a common root directory `/`.

Important directories include:

| Directory | Purpose |
|---|---|
| `/` | Root directory of the complete filesystem |
| `/root` | Home directory of the root user |
| `/home` | Home directories of regular users |
| `/etc` | System configuration files |
| `/boot` | Kernel, initramfs and bootloader-related files |
| `/bin` | Essential user commands |
| `/sbin` | System administration commands |
| `/lib` | Essential shared libraries and kernel modules, depending on distribution layout |
| `/usr` | User applications, libraries and utilities |
| `/var` | Variable data such as logs and spool files |
| `/dev` | Device files representing hardware and virtual devices |
| `/proc` | Virtual filesystem exposing process and kernel information |
| `/sys` | Virtual filesystem exposing kernel and device information |
| `/run` | Runtime system data |
| `/tmp` | Temporary files |
| `/mnt` | Commonly used as a temporary mount point |
| `/media` | Common mount location for removable media |
| `/opt` | Optional application software |
| `/lost+found` | Filesystem recovery directory, commonly found at the root of ext filesystems |

### Important Configuration Files

**1. /etc/passwd**

Contains user account information.

```bash
cat /etc/passwd
```

**2. /etc/shadow**

Stores password hashes and password-related account information.

```bash
sudo cat /etc/shadow
```

**3. /etc/group**

Contains group information.

**4. /etc/hostname**

Contains the system hostname on systems using this configuration.

**5. /etc/hosts**

Contains local hostname-to-IP address mappings.

**6. /etc/fstab**

Contains filesystem mount configuration used during system startup.

**7. /etc/ssh/sshd_config**

Contains SSH server configuration.

### Important Log Directory

```text
/var/log/
```

Contains Linux system and application logs.

### Important Virtual Filesystem Examples

CPU information:

```bash
cat /proc/cpuinfo
```

Memory information:

```bash
cat /proc/meminfo
```

The `/proc` and `/sys` filesystems provide runtime information from the kernel. They are not ordinary disk-backed directories.

---

## Q14. Explain Linux File Permissions. What are chmod, chown and chgrp?

**Answer:**

Linux provides file permissions to control who can read, modify or execute files and directories.

There are three basic permissions:

| Permission | Symbol | Numeric Value | Purpose |
|---|---|---:|---|
| Read | r | 4 | View file contents |
| Write | w | 2 | Modify file contents |
| Execute | x | 1 | Execute a file or access a directory |

There are three permission categories:

1. Owner.
2. Group.
3. Others.

### Example

```bash
ls -l file.txt
```

Example output:

```text
-rwxr-xr-- 1 user group 1024 Dec 18 file.txt
```

Here:

- Owner has read, write and execute permissions.
- Group has read and execute permissions.
- Others have read permissions.

### 1. chmod

`chmod` is used to change file permissions.

Example:

```bash
chmod 755 file.txt
```

This gives:

- Owner: read, write and execute.
- Group: read and execute.
- Others: read and execute.

Other examples:

```bash
chmod 644 file.txt
chmod 600 file.txt
chmod u+x file.sh
```

### 2. chown

`chown` is used to change file ownership.

Example:

```bash
chown user1 file.txt
```

Change both owner and group:

```bash
chown user1:group1 file.txt
```

### 3. chgrp

`chgrp` is used to change the group ownership of a file.

Example:

```bash
chgrp group1 file.txt
```

---

## Q15. Explain Linux User Management and Groups. What is an inode?

**Answer:**

Linux is a multi-user operating system. It allows multiple users to access system resources with separate permissions.

### User Management Commands

**1. Create a user**

```bash
useradd -m username
```

The `-m` option creates the user's home directory.

**2. Set a password**

```bash
passwd username
```

**3. Modify a user**

```bash
usermod username
```

Add a user to an existing supplementary group:

```bash
usermod -aG group1 username
```

**4. Delete a user**

```bash
userdel username
```

To remove the user's home directory as well:

```bash
userdel -r username
```

### Group Management Commands

Create a group:

```bash
groupadd group1
```

Add a user to a group:

```bash
usermod -aG group1 username
```

Delete a group:

```bash
groupdel group1
```

Display user and group information:

```bash
id username
groups username
```

### Other User Commands

Display the current username:

```bash
whoami
```

Display currently logged-in users:

```bash
who
```

Display usernames currently logged in:

```bash
users
```

### Important User Information Files

| File | Purpose |
|---|---|
| `/etc/passwd` | Contains user account information |
| `/etc/shadow` | Stores password hashes and password-related information |
| `/etc/group` | Contains group information |

### What is an inode?

An inode is a data structure used by a Linux filesystem to store metadata about a file.

It contains information such as:

- File type.
- Permissions.
- Owner ID.
- Group ID.
- File size.
- Timestamps.
- Disk block locations.

An inode does not normally store the file's name or its actual content.

To view inode numbers:

```bash
ls -i
```

To display detailed file information:

```bash
stat file.txt
```

A directory stores filenames and their corresponding inode references.

---

## Q16. What is the difference between Soft Link and Hard Link?

**Answer:**

### Soft Link (Symbolic Link)

A soft link is a file that points to the path of another file or directory.

Create a soft link:

```bash
ln -s original-file softlink-file
```

Important points:

- Has a different inode from the original file.
- Stores a reference to the original path.
- Can point to files or directories.
- Can cross filesystem boundaries.
- If the original target is deleted or moved, the link may become broken.

### Hard Link

A hard link is another directory entry referring to the same inode as the original file.

Create a hard link:

```bash
ln original-file hardlink-file
```

Important points:

- Original and hard link share the same inode.
- Both refer to the same underlying file data.
- Deleting one filename does not remove the data while another hard link remains.
- Cannot normally be created across different filesystems.
- Creating hard links to directories is generally restricted.

### Difference

| Feature | Hard Link | Soft Link |
|---|---|---|
| Points to | Same inode | Original file path |
| Inode number | Same as original | Different |
| Can cross filesystems | No | Yes |
| Can link directories | Generally not allowed | Yes |
| If original filename is deleted | Other hard link still works | May become broken |

---

# SECTION 4 — DISK, STORAGE AND FILESYSTEM MANAGEMENT

## Q17. What is a Disk Partition? Explain Primary and Extended Partitions and the fdisk command.

**Answer:**

A partition is a logical division of a physical storage device.

A physical disk can be divided into multiple partitions so that different filesystems or operating systems can use separate portions of the disk.

### Types of Partitions in MBR

**1. Primary Partition**

- Can contain a filesystem and data.
- Traditional MBR supports up to four primary partition entries.

**2. Extended Partition**

- Used to overcome the four-primary-partition limit in MBR.
- Acts as a container for logical partitions.

**3. Logical Partition**

- Created inside an extended partition.
- Used to create additional partitions beyond the four primary entries.

GPT uses a different partition structure and does not require extended and logical partitions.

### fdisk Command

`fdisk` is a Linux utility used to manage disk partition tables.

List disks and partitions:

```bash
fdisk -l
```

Open a disk:

```bash
fdisk /dev/sdb
```

Common interactive options:

| Option | Purpose |
|---|---|
| `n` | Create a new partition |
| `p` | Display the partition table |
| `d` | Delete a partition |
| `t` | Change a partition type |
| `w` | Write changes and exit |
| `q` | Exit without saving changes |

Verify the partition layout:

```bash
lsblk
fdisk -l /dev/sdb
```

**Important:** Always verify the correct disk before modifying its partition table. Partition changes can destroy existing data.

---

## Q18. What is a Filesystem? Explain different filesystem types.

**Answer:**

A filesystem is a set of structures and rules followed by an operating system to organize, store and retrieve data on a storage device or partition.

It manages information such as:

- Files and directories.
- File metadata.
- Storage allocation.
- Free space.
- File permissions.

### Common Filesystem Types

**1. ext2**

- An older Linux filesystem.
- Does not use journaling.
- Commonly found in older Linux environments.

**2. ext3**

- An extension of ext2.
- Supports journaling.
- Improves recovery after unexpected shutdowns.

**3. ext4**

- A commonly used Linux filesystem.
- Supports journaling.
- Supports large files and filesystems.
- Provides improvements in performance and reliability compared with earlier ext versions.

**4. XFS**

- A high-performance journaling filesystem.
- Commonly used in enterprise Linux environments.
- Supports large filesystems and files.

**5. ZFS**

- Combines filesystem and storage-management features.
- Supports features such as checksumming, snapshots and storage pools.
- Availability and integration depend on the operating system and distribution.

**6. NTFS**

- Commonly used by Windows.
- Supports permissions, journaling and large files.
- Linux can access NTFS using supported drivers and utilities.

**7. FAT32**

- An older filesystem commonly used on USB drives and removable media.
- Has limitations, including a maximum individual file size of approximately 4 GB.

**8. NFS**

NFS stands for Network File System.

- Used to access a remote directory over a network.
- Allows a Linux server to mount a directory exported by another system.
- Commonly used for shared storage access.

NFS is a network filesystem protocol rather than a local disk filesystem like ext4 or XFS.

**9. VMFS**

VMFS stands for Virtual Machine File System.

- Developed by VMware.
- Used by VMware ESXi to store virtual machine files in datastores.
- Designed for virtual machine storage environments.

### Verify Filesystem Type

```bash
lsblk -f
```

Or:

```bash
blkid
```

---

## Q19. What is Multipathing in Linux? How do you verify multiple storage paths using multipath commands?

**Answer:**

Multipathing is a technology that provides multiple physical paths between a Linux server and a storage device.

It is commonly used in SAN environments.

A server may connect to a storage array through multiple HBAs, SAN switches and storage target ports.

### Why do we use Multipathing?

1. **High Availability:** If one path fails, another path can continue providing access to the storage device.
2. **Path Redundancy:** Multiple paths provide alternative connectivity.
3. **Load Balancing:** Depending on the multipath policy and storage configuration, I/O may be distributed across available paths.
4. **Fault Tolerance:** It reduces the impact of an individual path failure.

### Example SAN Path

```text
             Linux Server
              /       \
            HBA1      HBA2
             |          |
         SAN Switch 1  SAN Switch 2
             |          |
         Storage Port  Storage Port
              \        /
              Storage LUN
```

### Device Mapper Multipath

Linux commonly uses Device Mapper Multipath to manage multiple paths to the same storage device.

It creates a single multipath device representing the underlying storage LUN.

### Important Commands

**1. Check multipath devices**

```bash
multipath -ll
```

This displays multipath devices, WWIDs and their available paths.

**2. Check multipath service status**

```bash
systemctl status multipathd
```

**3. List block devices**

```bash
lsblk
```

**4. List SCSI devices**

```bash
lsscsi
```

**5. Inspect multipath daemon information**

```bash
multipathd show maps
multipathd show paths
```

### What should we verify?

- Whether the expected storage LUN is detected.
- Whether multiple paths are visible.
- Whether paths are active or failed.
- Whether the multipath device is created.
- Whether a path failure causes I/O to continue through an available path.

**Example:**

If a server is connected to a SAN LUN through four paths, `multipath -ll` should show the multipath device and the associated paths.

If one path fails, the remaining healthy paths should continue providing access according to the configured multipath policy.

A Storage QA Engineer should verify both normal path availability and path-failure recovery.

---

# SECTION 5 — PROCESS, MEMORY AND SERVICE MANAGEMENT

## Q20. What is a Process? How do you list and monitor running processes in Linux?

**Answer:**

A process is an instance of a running program.

Whenever we start an application or execute a command, the operating system creates a process.

Each process has a unique Process ID (PID).

### Important Process Commands

**1. List running processes**

```bash
ps
```

**2. Display all running processes**

```bash
ps -ef
```

**3. Display detailed process information**

```bash
ps aux
```

**4. Search for a particular process**

```bash
ps -ef | grep sshd
```

**5. Monitor processes in real time**

```bash
top
```

**6. Find a process by name**

```bash
pgrep sshd
```

**7. Display process information**

```bash
ps -p <PID> -f
```

**8. Display threads of a process**

```bash
ps -T -p <PID>
```

### Important Process Terms

- PID: Process ID.
- PPID: Parent Process ID.
- UID: User ID associated with the process.

These commands help identify running processes and troubleshoot high CPU or memory utilization.

---

## Q21. What is the difference between kill, kill -9 and pkill?

**Answer:**

These commands are used to terminate running processes.

### 1. kill

The `kill` command sends a signal to a process using its PID.

Example:

```bash
kill 1234
```

By default, it sends SIGTERM (signal 15).

SIGTERM requests the process to terminate gracefully, allowing it to perform cleanup.

### 2. kill -9

```bash
kill -9 1234
```

It sends SIGKILL (signal 9).

It forcibly terminates the process.

The process cannot catch or ignore SIGKILL and cannot perform its normal cleanup.

### 3. pkill

`pkill` terminates processes based on their name or other matching criteria.

Example:

```bash
pkill sshd
```

### Difference

| Command | Purpose |
|---|---|
| `kill PID` | Sends SIGTERM by default |
| `kill -9 PID` | Forces process termination |
| `pkill process_name` | Selects processes by name or matching criteria |

**Important:** We should normally try graceful termination first. Use `kill -9` only when necessary.

---

## Q22. What is RAM and Swap Memory? Explain free and nice commands.

**Answer:**

### RAM

RAM stands for Random Access Memory.

It is the main working memory used by the operating system and running applications.

- It is volatile.
- It stores currently used programs and data.
- Data is normally lost when power is removed.
- It provides much faster access than disk-based storage.

### Swap Memory

Swap is disk-based space used by Linux as an extension of virtual memory.

When memory pressure increases, Linux may move less frequently used memory pages from RAM into swap space.

Swap can help the system manage memory pressure, but it is much slower than physical RAM.

### Check Memory Usage

```bash
free -h
```

It displays:

- Total memory.
- Used memory.
- Available memory.
- Swap information.

Check active swap:

```bash
swapon --show
```

Enable a swap device or file:

```bash
swapon /swapfile
```

Disable it:

```bash
swapoff /swapfile
```

### What is nice?

`nice` is used to start a process with a selected scheduling nice value.

Example:

```bash
nice -n 10 command
```

The nice value influences the scheduling priority of normal processes.

A higher nice value generally means lower scheduling priority.

---

## Q23. What is a Linux Service? Explain service management using systemctl.

**Answer:**

A Linux service is a background process or system component that provides functionality to the operating system or other applications.

Examples:

- SSH service.
- Network service.
- Firewall service.
- Storage-related services.

### Important systemctl Commands

**1. Check service status**

```bash
systemctl status sshd
```

**2. Start a service**

```bash
systemctl start sshd
```

**3. Stop a service**

```bash
systemctl stop sshd
```

**4. Restart a service**

```bash
systemctl restart sshd
```

**5. Enable a service at boot**

```bash
systemctl enable sshd
```

**6. Disable automatic startup**

```bash
systemctl disable sshd
```

**7. List running services**

```bash
systemctl list-units --type=service --state=running
```

### Older service Command

Older Linux administration notes and scripts may use the `service` command.

Examples:

```bash
service sshd status
service sshd start
service sshd stop
service sshd restart
```

Modern RHEL systems use systemd and `systemctl`. The `service` command is retained for compatibility on supported systems.

### Important Difference

- `start` starts the service immediately.
- `stop` stops the service.
- `restart` stops and starts the service again.
- `enable` configures the service to start automatically during boot.
- `disable` prevents automatic startup.

**Example:**

If SSH access is unavailable because the SSH service is stopped, we can investigate it using:

```bash
systemctl status sshd
```

---

## Q24. What are Linux Run Levels? Explain the different run levels and systemd targets.

**Answer:**

Run levels traditionally represent different operating modes of a Linux system.

They define which services and system functions are available.

### Traditional Linux Run Levels

| Run Level | Purpose |
|---|---|
| 0 | Halt / Power off |
| 1 | Single-user or rescue mode |
| 2 | Multi-user mode, depending on distribution |
| 3 | Multi-user text mode |
| 4 | Unused or user-defined |
| 5 | Multi-user graphical mode |
| 6 | Reboot |

### What are systemd targets?

Modern Linux distributions such as RHEL use systemd targets instead of traditional run levels.

Important systemd targets:

| Target | Purpose |
|---|---|
| `poweroff.target` | Shut down the system |
| `rescue.target` | Enter rescue mode |
| `multi-user.target` | Multi-user command-line mode |
| `graphical.target` | Multi-user graphical mode |
| `reboot.target` | Reboot the system |

### Important Commands

Check the default target:

```bash
systemctl get-default
```

Set multi-user mode as the default:

```bash
systemctl set-default multi-user.target
```

Set graphical mode as the default:

```bash
systemctl set-default graphical.target
```

Check the current run level in compatible environments:

```bash
runlevel
```

---

# SECTION 6 — PACKAGE, LOG AND KERNEL MANAGEMENT

## Q25. What are RPM, YUM/DNF and APT? Explain package installation and management.

**Answer:**

Package managers are tools used to install, update, remove and manage software packages in Linux.

### 1. RPM

RPM stands for RPM Package Manager.

It is commonly used in Red Hat-based distributions such as RHEL, CentOS and Fedora.

It manages individual `.rpm` package files.

Install an RPM package:

```bash
rpm -ivh package.rpm
```

Upgrade or install a package:

```bash
rpm -Uvh package.rpm
```

List installed packages:

```bash
rpm -qa
```

Check a specific package:

```bash
rpm -qa | grep package_name
```

Remove a package:

```bash
rpm -e package_name
```

### 2. YUM

YUM stands for Yellowdog Updater Modified.

It is a package-management tool used in older Red Hat-based Linux distributions.

It downloads packages from configured repositories and handles dependencies.

Examples:

```bash
yum install package_name
yum update
yum remove package_name
yum list installed
yum repolist
```

### 3. DNF

DNF stands for Dandified YUM.

It is the modern package manager used by RHEL 8 and RHEL 9.

Examples:

Install:

```bash
dnf install package_name
```

Update:

```bash
dnf update
```

Remove:

```bash
dnf remove package_name
```

Search:

```bash
dnf search package_name
```

List installed packages:

```bash
dnf list installed
```

List configured repositories:

```bash
dnf repolist
```

### 4. APT

APT stands for Advanced Package Tool.

It is commonly used in Debian-based distributions such as Ubuntu.

Examples:

```bash
apt update
apt install package_name
apt remove package_name
apt list --installed
```

### Difference

| RPM | YUM/DNF | APT |
|---|---|---|
| Manages individual RPM packages | Repository-based package management | Repository-based package management |
| Common in RHEL-based systems | Common in RHEL-based systems | Common in Debian/Ubuntu |
| Lower-level package tool | Handles dependencies and repositories | Handles dependencies and repositories |

**Important interview point:**

For RHEL 9, DNF is the standard package-management tool. YUM compatibility may also be available.

---

## Q26. What are Linux Logs? Which logs do you collect during system crashes or hardware failures?

**Answer:**

Linux logs contain information about system activities, services, hardware events, errors and other operating-system operations.

They are important for troubleshooting and Root Cause Analysis.

### Important Linux Log Locations

| Log | Purpose |
|---|---|
| `/var/log/messages` | General system messages on RHEL-family systems |
| `/var/log/secure` | Authentication and security-related messages |
| `/var/log/boot.log` | Boot-related messages, where configured |
| `/var/log/dmesg` | Kernel messages, if saved as a file |
| `/var/log/` | Directory containing multiple system and application logs |

Modern RHEL systems also store logs in the systemd journal.

### Important Commands

View kernel messages:

```bash
dmesg
```

View kernel messages with readable timestamps:

```bash
dmesg -T
```

View system logs:

```bash
journalctl
```

View logs from the current boot:

```bash
journalctl -b
```

View logs from the previous boot:

```bash
journalctl -b -1
```

View kernel logs:

```bash
journalctl -k
```

View service-specific logs:

```bash
journalctl -u sshd
```

Follow a log file:

```bash
tail -f /var/log/messages
```

### Logs to Collect During a Server Crash

As a tester, I would collect:

1. System messages.
2. Kernel messages.
3. Boot logs.
4. Authentication logs, if relevant.
5. Service-specific logs.
6. Crash dumps or core dumps, if generated.
7. BMC System Event Log (SEL), for hardware-related failures.

### Why do we collect these logs?

- To identify the failure time.
- To identify hardware or software errors.
- To find kernel panic messages.
- To identify device driver problems.
- To correlate operating system errors with BMC events.
- To investigate the root cause.

**Example:**

If an NVMe drive disappears during testing, I would check:

```bash
dmesg -T
journalctl -k
lsblk
lspci
```

I would also collect relevant BMC events if hardware or PCIe issues are suspected.

---

## Q27. What is a Kernel Module? Explain lsmod, insmod and modprobe.

**Answer:**

A kernel module is a piece of code that can be loaded into or unloaded from the Linux kernel to provide additional functionality.

Device drivers are commonly implemented as kernel modules.

Examples include drivers for:

- Storage controllers.
- Network adapters.
- USB devices.
- Other hardware components.

### 1. lsmod

Displays currently loaded kernel modules.

```bash
lsmod
```

### 2. insmod

Used to insert a kernel module directly.

```bash
insmod module_name.ko
```

It does not automatically resolve module dependencies.

### 3. modprobe

Used to load a kernel module and resolve dependencies using the module dependency information.

```bash
modprobe module_name
```

To remove a module using modprobe:

```bash
modprobe -r module_name
```

### 4. rmmod

Used to remove a kernel module by its module name.

```bash
rmmod module_name
```

It generally does not resolve dependencies automatically.

### Difference between insmod and modprobe

| insmod | modprobe |
|---|---|
| Directly inserts a module | Loads a module using module dependency information |
| Does not automatically resolve dependencies | Handles dependencies |
| Requires module file path | Usually uses module name |
| More manual | More convenient for normal administration |

**Example:**

If a required hardware driver is not loaded, we can inspect the loaded modules using `lsmod` and investigate whether the appropriate driver needs to be loaded.

**Important:** Removing an active storage or network driver may disrupt access to devices or services. We must verify dependencies and system impact before removing a module.

---

# SECTION 7 — NETWORKING AND REMOTE ACCESS

## Q28. What is an IP Address and MAC Address? Explain IPv4, IPv6, Static IP, Dynamic IP and IP Classes.

**Answer:**

### IP Address

An IP address is a logical address assigned to a network interface.

It is used to identify a device and enable communication across IP networks.

Example:

```text
192.168.1.10
```

### MAC Address

MAC stands for Media Access Control address.

It is a link-layer address associated with a network interface.

Example:

```text
00:1A:2B:3C:4D:5E
```

### IP Address vs MAC Address

| IP Address | MAC Address |
|---|---|
| Logical network address | Link-layer hardware address |
| Used for communication across IP networks | Used for local network frame delivery |
| Can change based on network configuration | Generally assigned to the network interface, though it can be changed or spoofed |
| Example: 192.168.1.10 | Example: 00:1A:2B:3C:4D:5E |

### IPv4 vs IPv6

| IPv4 | IPv6 |
|---|---|
| 32-bit address | 128-bit address |
| Written in dotted-decimal format | Written in hexadecimal notation |
| Example: 192.168.1.10 | Example: 2001:db8::1 |
| Smaller address space | Much larger address space |

### Static IP

A static IP address is manually configured or reserved so that it remains consistent.

Commonly used for:

- Servers.
- Storage systems.
- Network devices.
- Management interfaces.

### Dynamic IP

A dynamic IP address is automatically assigned, commonly through DHCP.

It may change when the device reconnects or when the DHCP lease changes.

### IP Classes

Traditional classful IPv4 addressing divides addresses into classes.

| Class | First Octet Range | Traditional Default Subnet Mask | Usage |
|---|---|---|---|
| A | 1–126 | 255.0.0.0 | Large networks |
| B | 128–191 | 255.255.0.0 | Medium networks |
| C | 192–223 | 255.255.255.0 | Smaller networks |
| D | 224–239 | Not applicable | Multicast |
| E | 240–255 | Not applicable | Experimental/reserved |

**Important clarification:**

Classful addressing is a historical concept. Modern networks primarily use CIDR and subnet prefixes such as `/24` rather than depending on traditional address classes.

---

## Q29. What is a Subnet Mask, Default Gateway, DNS and Port Number?

**Answer:**

### 1. Subnet Mask

A subnet mask is used to identify the network portion and host portion of an IPv4 address.

Example:

```text
IP Address:   192.168.1.10
Subnet Mask:  255.255.255.0
Prefix:       /24
```

In this example:

- Network address: 192.168.1.0/24
- Host address: 192.168.1.10

### 2. Default Gateway

A default gateway is the router or next-hop device used to reach destinations outside the local network.

Example:

```text
IP Address:      192.168.1.10
Default Gateway: 192.168.1.1
```

When the Linux server wants to communicate with another network, it sends traffic to the default gateway.

### 3. DNS

DNS stands for Domain Name System.

It translates domain names into IP addresses.

Example:

```text
www.google.com
```

DNS resolves the domain name into an IP address so the system can establish communication.

### 4. Port Number

A port number identifies a particular service or application endpoint on a host.

Examples:

- SSH – 22.
- Telnet – 23.
- HTTP – 80.
- HTTPS – 443.
- DNS – 53.
- FTP control – 21.
- RDP – 3389.
- Rlogin – 513.

**Example:**

When we connect to a Linux server using SSH, we commonly connect to TCP port 22.

---

## Q30. What is DHCP? Explain how DHCP assigns an IP address.

**Answer:**

DHCP stands for Dynamic Host Configuration Protocol.

It automatically assigns network configuration to devices.

DHCP can provide:

- IP address.
- Subnet mask or prefix.
- Default gateway.
- DNS server information.
- Lease duration.

### DHCP Working Process — DORA

DHCP commonly follows four steps called DORA.

### 1. Discover

The client sends a DHCP Discover message to locate available DHCP servers.

### 2. Offer

The DHCP server responds with a DHCP Offer containing an available IP address and other configuration information.

### 3. Request

The client sends a DHCP Request indicating that it wants to use the offered configuration.

### 4. Acknowledgement

The DHCP server sends a DHCP ACK confirming the lease.

### DORA Flow

```text
Client                 DHCP Server
  |                         |
  |------ Discover -------->|
  |                         |
  |<------- Offer ----------|
  |                         |
  |------- Request -------->|
  |                         |
  |<-------- ACK -----------|
```

**Why do we use DHCP?**

It reduces manual IP configuration and helps centrally manage network addressing.

---

## Q31. How do you configure or change an IP address in Linux?

**Answer:**

We can configure an IP address temporarily using the `ip` command or persistently using NetworkManager tools such as `nmcli`.

### 1. Identify Network Interfaces

```bash
ip link show
```

Display IP configuration:

```bash
ip addr show
```

### 2. Temporarily Assign an IP Address

Example:

```bash
ip addr add 192.168.1.50/24 dev ens160
```

Add a default route:

```bash
ip route add default via 192.168.1.1
```

This configuration is generally runtime-only and may not survive reboot or network profile reload.

### 3. Configure a Persistent Static IP Using nmcli

Identify connection names:

```bash
nmcli connection show
```

Configure the connection:

```bash
nmcli connection modify "Wired connection 1" \
ipv4.method manual \
ipv4.addresses 192.168.1.50/24 \
ipv4.gateway 192.168.1.1 \
ipv4.dns 8.8.8.8
```

Activate the connection:

```bash
nmcli connection up "Wired connection 1"
```

Verify:

```bash
ip addr show
ip route
```

### 4. Configure DHCP

```bash
nmcli connection modify "Wired connection 1" ipv4.method auto
nmcli connection up "Wired connection 1"
```

### 5. Older ifcfg Configuration Method

Older RHEL systems used network interface configuration files such as:

```text
/etc/sysconfig/network-scripts/ifcfg-ens160
```

A simplified example:

```text
DEVICE=ens160
BOOTPROTO=none
ONBOOT=yes
IPADDR=192.168.1.50
PREFIX=24
GATEWAY=192.168.1.1
DNS1=8.8.8.8
```

**Important:**

The `ifcfg` method is a legacy configuration method. Modern RHEL 9 systems generally use NetworkManager profiles, managed through `nmcli` or graphical tools.

The actual connection name and interface name may differ. We must identify them before executing commands.

---

## Q32. How do you troubleshoot network connectivity using ping, traceroute and nslookup?

**Answer:**

We use different commands to identify network connectivity and name-resolution problems.

### 1. ping

Used to check whether a destination is reachable through ICMP Echo messages.

Example:

```bash
ping 192.168.1.1
```

Send a limited number of packets:

```bash
ping -c 5 192.168.1.1
```

If replies are received, it indicates successful ICMP communication with that destination.

However, a failed ping does not always mean the destination is down because ICMP may be filtered.

### 2. traceroute

Used to identify the network path taken by packets toward a destination.

Example:

```bash
traceroute 8.8.8.8
```

It helps identify where packets may be getting delayed or stopped along the route.

### 3. nslookup

Used to query DNS and resolve domain names.

Example:

```bash
nslookup google.com
```

It displays DNS resolution information.

### 4. Additional Network Commands

Check network interfaces:

```bash
ip addr
```

Check the routing table:

```bash
ip route
```

Check listening TCP/UDP sockets:

```bash
ss -tulnp
```

The older `netstat` command can also be used when installed.

### Basic Troubleshooting Sequence

1. Check whether the network interface is up.
2. Verify the configured IP address.
3. Verify subnet mask or prefix.
4. Verify the default gateway.
5. Ping the local gateway.
6. Ping a known remote IP address.
7. Test DNS using `nslookup`.
8. Use `traceroute` to investigate the network path.

---

## Q33. What is SSH and Telnet? Explain remote access using PuTTY.

**Answer:**

### SSH

SSH stands for Secure Shell.

It is a secure protocol used to access and administer remote Linux systems.

It provides encrypted communication.

Default port:

```text
TCP 22
```

Example:

```bash
ssh username@192.168.1.100
```

### Telnet

Telnet is a remote login protocol used to access another system over a network.

Default port:

```text
TCP 23
```

Unlike SSH, traditional Telnet does not encrypt the session, so credentials and data can be exposed.

### Difference

| SSH | Telnet |
|---|---|
| Secure remote access protocol | Traditional unencrypted remote access protocol |
| Encrypts communication | Does not encrypt communication by default |
| Default port 22 | Default port 23 |
| Preferred for remote administration | Generally avoided for production administration |

### PuTTY

PuTTY is a remote access client commonly used from Windows systems.

It supports protocols such as SSH and Telnet.

**Steps to connect using PuTTY:**

1. Open PuTTY.
2. Enter the Linux server IP address.
3. Select SSH.
4. Specify port 22.
5. Click Open.
6. Enter the username.
7. Enter the password or use the configured authentication method.
8. After successful authentication, the remote terminal opens.

**Important interview point:**

SSH is preferred over Telnet because it provides encrypted communication.

---

## Q34. How do you transfer files from Linux to Windows and Windows to Linux? Explain SCP, SFTP, WinSCP and SMB/CIFS.

**Answer:**

Files can be transferred between Linux and Windows systems using different methods.

### 1. SCP — Secure Copy

SCP is used to securely copy files between systems over SSH.

Linux to another Linux or SSH-enabled Windows system:

```bash
scp file.txt username@192.168.1.100:/home/username/
```

Copy a file from a remote Linux server to the local system:

```bash
scp username@192.168.1.100:/home/username/file.txt .
```

Copy a directory:

```bash
scp -r directory username@192.168.1.100:/home/username/
```

### 2. SFTP — SSH File Transfer Protocol

SFTP is used to transfer and manage files over an encrypted SSH connection.

Connect:

```bash
sftp username@192.168.1.100
```

Common SFTP commands:

```text
put file.txt
get file.txt
ls
pwd
exit
```

### 3. WinSCP

WinSCP is a Windows application used to transfer files between Windows and Linux.

It supports protocols such as:

- SFTP.
- SCP.
- FTP.

Basic procedure:

1. Open WinSCP.
2. Enter the Linux server IP.
3. Select SFTP.
4. Enter username and password.
5. Connect to the server.
6. Browse local and remote folders.
7. Drag and drop the files.

### 4. SMB/CIFS

SMB stands for Server Message Block.

CIFS is an older dialect of SMB.

It is commonly used for file sharing between Windows and Linux systems.

Linux can access supported Windows network shares using SMB/CIFS utilities and mounts.

**Important distinction:**

- SCP and SFTP use SSH for secure file transfer.
- WinSCP provides a graphical interface for file transfer.
- SMB/CIFS provides network file sharing.
- PuTTY is mainly used for remote terminal access, not ordinary file transfer.

---

# SECTION 8 — ADDITIONAL LINUX COMMANDS

## Q35. Explain tar, zip, wget, uptime, date, uname, hostname and crontab.

**Answer:**

### 1. tar

Used to archive multiple files or directories.

Create a tar archive:

```bash
tar -cvf backup.tar file1 file2
```

Create a compressed gzip archive:

```bash
tar -czvf backup.tar.gz directory/
```

Extract a tar archive:

```bash
tar -xvf backup.tar
```

Extract a gzip-compressed tar archive:

```bash
tar -xzvf backup.tar.gz
```

### 2. zip

Used to compress files into a ZIP archive.

```bash
zip backup.zip file1 file2
```

Extract:

```bash
unzip backup.zip
```

### 3. wget

Used to download files from a URL.

```bash
wget https://example.com/file.iso
```

### 4. uptime

Displays how long the system has been running since the last boot.

```bash
uptime
```

It also displays load average values.

### 5. date

Displays the current system date and time.

```bash
date
```

### 6. uname

Displays operating system and kernel information.

Examples:

```bash
uname
uname -a
uname -r
```

`uname -r` displays the kernel release version.

### 7. hostname

Displays the system hostname.

```bash
hostname
```

Change the hostname:

```bash
hostnamectl set-hostname new-hostname
```

### 8. crontab

Used to schedule commands or scripts to execute automatically at specified times.

Edit the current user's cron jobs:

```bash
crontab -e
```

List cron jobs:

```bash
crontab -l
```

Remove the current user's cron jobs:

```bash
crontab -r
```

### Cron Syntax

```text
minute hour day-of-month month day-of-week command
```

Example:

```bash
0 2 * * * /home/user/backup.sh
```

This schedules the script to run every day at 2:00 AM.

### 9. man and --help

To view the manual page:

```bash
man ls
```

To view command help:

```bash
ls --help
```

### 10. clear

Clears the terminal screen.

```bash
clear
```

### 11. exit

Terminates the current shell session or exits the current shell.

```bash
exit
```

### 12. reboot

Reboots the server.

```bash
reboot
```

An equivalent systemd command is:

```bash
systemctl reboot
```

### 13. shutdown

Shuts down the server.

```bash
shutdown -h now
```

Reboots the server:

```bash
shutdown -r now
```

**Important:** Shutdown and reboot commands affect the entire server. They must be used only with proper authorization, especially in enterprise environments.

---

# SECTION 9 — PRACTICAL LINUX STORAGE TROUBLESHOOTING

## Q36. A Linux server is unable to detect a newly connected storage drive. How would you troubleshoot the issue?

**Answer:**

As a Storage QA Engineer, I would troubleshoot the issue layer by layer instead of immediately concluding that the drive is defective.

### Step 1 — Check Physical Connectivity

- Verify the drive is seated correctly.
- Verify the slot and backplane connections.
- Check the drive power and indicator status.
- Check whether the issue is limited to one slot.

### Step 2 — Check BIOS/UEFI

- Enter BIOS/UEFI.
- Check whether the drive is detected.
- Verify controller and storage configuration.
- Check whether the drive is visible in the expected storage mode.

### Step 3 — Check PCIe or Controller Detection

For PCIe/NVMe devices:

```bash
lspci
```

For SCSI/SAS devices:

```bash
lsscsi
```

### Step 4 — Check Linux Block Devices

```bash
lsblk
```

Also check:

```bash
fdisk -l
```

### Step 5 — Check Kernel Logs

```bash
dmesg -T
```

Or:

```bash
journalctl -k
```

Look for:

- Device detection errors.
- Driver errors.
- Link failures.
- Timeouts.
- Controller errors.

### Step 6 — Check Device Driver

Verify whether the appropriate driver or kernel module is loaded.

```bash
lsmod
```

### Step 7 — Isolate the Failure

- Try another known-good drive in the same slot.
- Try the suspected drive in another supported slot.
- If available, try the drive in another compatible server.

This helps determine whether the failure is related to the drive, slot, backplane, controller or host platform.

### Step 8 — Collect Evidence

Collect:

- `lspci` output.
- `lsblk` output.
- `lsscsi` output.
- `dmesg` output.
- System logs.
- BMC System Event Logs.
- Firmware and hardware configuration details.

Finally, identify the failure source and report the defect with reproducible steps and supporting evidence.

---

# SECTION 10 — ADDITIONAL CLASS NOTE TOPICS

## Q37. What is a Linux Shell? Explain how the Shell, Kernel and Hardware interact. What are the commonly used Linux shells?

**Answer:**

A shell is a command-line interface that allows users to interact with the Linux operating system.

It acts as an interface between the user and the kernel.

When we enter a command in the shell:

1. The shell receives the command.
2. It interprets the command and its arguments.
3. It executes the required program or requests the required operating-system operation.
4. The program interacts with the kernel through system calls when necessary.
5. The kernel manages the required hardware or system resources.
6. The output is returned to the user through the terminal.

### Linux Shells

Commonly used shells include:

**1. Bash**

Bash stands for Bourne Again Shell.

It is widely used in Linux distributions.

**2. sh**

The Bourne shell is a traditional Unix shell.

**3. ksh**

Korn Shell is another Unix shell used for command execution and scripting.

**4. zsh**

Z Shell provides additional interactive features and customization.

### Shell vs Kernel

| Shell | Kernel |
|---|---|
| Provides an interface for users | Core component of the operating system |
| Interprets user commands | Manages hardware and system resources |
| Allows users to execute programs | Manages processes, memory and devices |
| User-facing command interface | Operating-system core |

**Example:**

When we execute:

```bash
lsblk
```

The shell executes the `lsblk` utility. The utility obtains block-device information through the operating system and displays it.

---

## Q38. What is I/O Redirection and Pipe in Linux? Explain grep and how to search for keywords in files and command outputs.

**Answer:**

I/O stands for Input and Output.

Linux uses standard input, standard output and standard error.

- Standard Input (stdin): Usually keyboard input.
- Standard Output (stdout): Normal command output.
- Standard Error (stderr): Error messages.

### 1. Output Redirection

The `>` operator redirects output into a file.

```bash
ls > file.txt
```

It creates or overwrites the file with command output.

### 2. Append Output

The `>>` operator appends output to an existing file.

```bash
date >> file.txt
```

### 3. Input Redirection

The `<` operator takes input from a file.

```bash
command < input.txt
```

### 4. Error Redirection

The `2>` operator redirects standard error.

```bash
command 2> error.txt
```

### 5. Pipe

The pipe symbol `|` sends the output of one command as input to another command.

Example:

```bash
ls -l | grep file
```

The output of `ls -l` is passed to `grep`.

### 6. tee Command

The `tee` command displays output on the terminal and also writes it to a file.

```bash
ls -l | tee output.txt
```

### What is grep?

`grep` is used to search for a particular keyword or pattern in files or command output.

Example:

```bash
grep "error" file.txt
```

Common options:

| Option | Purpose |
|---|---|
| `-i` | Ignore case |
| `-v` | Display lines that do not match |
| `-n` | Display line numbers |
| `-r` | Search recursively |
| `-E` | Use extended regular expressions |
| `-F` | Search for fixed strings instead of regular expressions |

Examples:

Search without case sensitivity:

```bash
grep -i "error" file.txt
```

Display matching line numbers:

```bash
grep -n "failed" file.txt
```

Search recursively:

```bash
grep -r "error" /var/log/
```

Use extended regular expressions:

```bash
grep -E "error|failed|timeout" file.txt
```

Search for a fixed string:

```bash
grep -F "PCIe link down" file.txt
```

Display lines that do not match:

```bash
grep -v "success" file.txt
```

Search command output:

```bash
dmesg -T | grep -i "nvme"
```

`egrep` is the older command equivalent to `grep -E`. Modern scripts generally use `grep -E`.

This is useful when investigating specific errors in Linux logs.

---

## Q39. What is the difference between a Root User and a Normal User? Explain su and sudo commands.

**Answer:**

Linux has different user accounts with different permission levels.

### Root User

The root user is the superuser account in Linux.

It has administrative privileges and can perform system-level operations.

Examples:

- Install and remove packages.
- Modify system configuration.
- Create and delete users.
- Manage services.
- Change file ownership and permissions.

### Normal User

A normal user has permissions limited by the user's ownership, group membership and assigned privileges.

Normal users generally cannot modify protected system files or perform administrative operations without additional authorization.

### Difference

| Root User | Normal User |
|---|---|
| Has administrative privileges | Has restricted permissions |
| Can manage system configuration | Cannot normally modify protected system configuration |
| Can create and delete users | Cannot normally manage other users |
| Can execute privileged commands | Needs authorized elevation for privileged commands |

### 1. su Command

`su` stands for Switch User.

It is used to switch from one user account to another.

Switch to root:

```bash
su -
```

Switch to another user:

```bash
su - username
```

### 2. sudo Command

`sudo` stands for Superuser Do.

It allows an authorized user to execute commands with elevated privileges.

Example:

```bash
sudo dnf install package_name
```

Open a root login shell:

```bash
sudo -i
```

### Difference between su and sudo

- `su` switches to another user account.
- `sudo` executes commands with the privileges of an authorized user, commonly root.

**Important:** Root privileges should be used carefully because incorrect administrative commands can affect the entire server.

---

## Q40. Explain advanced Linux file permissions, including SUID, SGID, Sticky Bit, ACL and umask.

**Answer:**

Linux provides advanced permissions in addition to the basic read, write and execute permissions.

### 1. SUID — Set User ID

SUID is a special permission used primarily with executable files.

When an executable file has SUID set, it runs with the effective user ID of the file owner rather than necessarily the user who executed it.

Example:

```bash
ls -l /usr/bin/passwd
```

The `passwd` utility commonly uses SUID so that regular users can perform supported password changes.

Set SUID:

```bash
chmod u+s filename
```

Numeric form:

```bash
chmod 4755 filename
```

### 2. SGID — Set Group ID

SGID on an executable allows it to run with the effective group ID of the file's group.

On a directory, newly created files and subdirectories inherit the directory's group ownership on typical Linux filesystems.

Set SGID:

```bash
chmod g+s directory_name
```

Numeric form:

```bash
chmod 2755 directory_name
```

### 3. Sticky Bit

The Sticky Bit is commonly used on shared directories.

It restricts deletion or renaming of files within that directory to the file owner, directory owner or a privileged user.

Example:

```bash
ls -ld /tmp
```

The `/tmp` directory commonly has the Sticky Bit enabled.

Set Sticky Bit:

```bash
chmod +t directory_name
```

Numeric form:

```bash
chmod 1777 directory_name
```

### 4. ACL — Access Control List

ACL allows more detailed permissions for individual users and groups beyond the basic owner/group/others permission model.

View ACL:

```bash
getfacl file.txt
```

Set an ACL:

```bash
setfacl -m u:user1:rw file.txt
```

This gives user1 read and write permissions on the file.

### 5. umask

`umask` controls which default permissions are removed when new files and directories are created.

Check current umask:

```bash
umask
```

For example:

```bash
umask 022
```

This commonly results in:

- New files: 644.
- New directories: 755.

The reason is that the usual base permissions are 666 for files and 777 for directories, with the umask removing selected permissions.

### Summary

| Permission | Purpose |
|---|---|
| SUID | Executable uses the file owner's effective user ID |
| SGID | Executable uses the file group's effective group ID; directories can inherit group ownership |
| Sticky Bit | Restricts deletion or renaming of files in shared directories |
| ACL | Provides additional user/group-specific permissions |
| umask | Controls default permission removal for newly created files and directories |

---

## Q41. How do you create a filesystem, mount a disk and check disk usage? Explain mkfs, fsck, mount, umount and df -h.

**Answer:**

After creating a partition, we generally need to create a filesystem before mounting it for normal file access.

### 1. Create a Filesystem

The `mkfs` command is used to create a filesystem on a partition or supported block device.

Create an ext4 filesystem:

```bash
mkfs.ext4 /dev/sdb1
```

Create an XFS filesystem:

```bash
mkfs.xfs /dev/sdb1
```

**Important:** Creating a filesystem can overwrite existing filesystem structures and data. Verify the device before executing the command.

### 2. Check a Filesystem

The `fsck` utility is used to check and, where supported, repair filesystem inconsistencies.

Example:

```bash
fsck /dev/sdb1
```

For XFS, the corresponding repair utility is:

```bash
xfs_repair /dev/sdb1
```

The filesystem must be in the appropriate state, normally unmounted, before repair operations.

### 3. Create a Mount Point

A mount point is a directory where a filesystem is attached to the Linux directory hierarchy.

Example:

```bash
mkdir -p /mnt/data
```

### 4. Mount a Filesystem

```bash
mount /dev/sdb1 /mnt/data
```

Now the filesystem is accessible under `/mnt/data`.

### 5. Verify the Mount

```bash
df -h
```

Or:

```bash
lsblk -f
```

### 6. Unmount a Filesystem

```bash
umount /mnt/data
```

The filesystem should be unmounted before performing operations that require it to be detached.

### 7. Check Disk Usage

Filesystem usage:

```bash
df -h
```

Directory usage:

```bash
du -sh /mnt/data
```

### Difference between df and du

| df | du |
|---|---|
| Displays filesystem space usage | Displays file or directory space usage |
| Reports total, used and available filesystem space | Reports the space occupied by files and directories |
| Useful for checking mounted filesystem capacity | Useful for finding which directories consume space |

### 8. Remote Filesystem Mounting Using NFS

NFS allows a Linux client to access a directory exported by a remote NFS server.

Example:

```bash
mkdir -p /mnt/nfsdata
```

Mount a remote NFS export:

```bash
mount -t nfs <NFS_SERVER_IP>:/exported/path /mnt/nfsdata
```

Verify:

```bash
df -h
mount | grep nfs
```

NFS mounting may require the NFS client utilities, such as `nfs-utils` on RHEL.

### 9. Persistent Mounting

To mount a filesystem automatically during startup, an entry can be configured in:

```text
/etc/fstab
```

A filesystem UUID can be used to identify the partition more reliably than depending on a device name.

---

## Q42. Which Linux commands are used to identify and inspect storage devices and server hardware?

**Answer:**

Linux provides several commands to identify storage devices and inspect hardware components.

### Storage Inspection Commands

**1. lsblk**

Lists block devices and partitions.

```bash
lsblk
```

Display filesystem information:

```bash
lsblk -f
```

**2. blkid**

Displays block-device attributes such as filesystem type, UUID and label.

```bash
blkid
```

**3. lsscsi**

Lists SCSI devices and related information.

```bash
lsscsi
```

**4. fdisk**

Displays and manages partition tables.

```bash
fdisk -l
```

**5. hdparm**

Used to inspect and configure supported ATA/SATA drive parameters.

Display drive information:

```bash
hdparm -I /dev/sda
```

This command is primarily for supported ATA/SATA devices, not a general NVMe inspection command.

**6. smartctl**

SMART stands for Self-Monitoring, Analysis and Reporting Technology.

SMART provides drive-health information and diagnostic attributes for supported devices.

Display SMART information:

```bash
smartctl -a /dev/sda
```

Run a SMART health check:

```bash
smartctl -H /dev/sda
```

For a supported NVMe device:

```bash
smartctl -a /dev/nvme0
```

### Hardware Inventory Commands

**1. lscpu**

Displays CPU architecture and processor information.

```bash
lscpu
```

**2. lsmem**

Displays the system memory layout.

```bash
lsmem
```

**3. lspci**

Lists PCI devices connected to the system.

```bash
lspci
```

For detailed PCI information:

```bash
lspci -vv
```

It is useful for identifying PCIe devices, storage controllers and network adapters.

**4. lsusb**

Lists USB devices.

```bash
lsusb
```

**5. dmidecode**

Displays hardware information obtained from SMBIOS/DMI tables.

Examples:

```bash
dmidecode -t system
dmidecode -t bios
dmidecode -t baseboard
dmidecode -t chassis
dmidecode -t processor
dmidecode -t memory
```

The `-t` option selects the hardware information category.

Some important DMI types include:

| DMI Type | Information |
|---|---|
| 0 | BIOS information |
| 1 | System information |
| 2 | Baseboard information |
| 3 | Chassis information |
| 4 | Processor information |
| 16 | Physical memory array |
| 17 | Memory device / DIMM information |

These commands may require elevated privileges.

### Additional Useful Commands

**lspci**

Lists PCI devices.

**dmesg**

Displays kernel ring-buffer messages.

```bash
dmesg -T
```

Useful for identifying storage detection errors, timeouts and driver issues.

### Summary

| Command | Purpose |
|---|---|
| `lsblk` | List block devices and partitions |
| `blkid` | Display filesystem UUID and type |
| `lsscsi` | List SCSI devices |
| `fdisk -l` | Display partition information |
| `hdparm` | Inspect supported ATA/SATA drive details |
| `smartctl` | Inspect SMART health and diagnostic information |
| `lscpu` | Display CPU information |
| `lsmem` | Display memory information |
| `lspci` | Identify PCIe devices |
| `lsusb` | Identify USB devices |
| `dmidecode` | Display SMBIOS/DMI hardware inventory |
| `dmesg` | Inspect kernel messages |

---

## Q43. What is the difference between Software RAID and Hardware RAID in Linux? Explain mdadm, storcli, perccli and MegaRAID utilities.

**Answer:**

RAID stands for Redundant Array of Independent Disks.

It combines multiple physical drives into a logical storage configuration to provide features such as performance improvement, redundancy or both, depending on the RAID level.

### 1. Software RAID

Software RAID is managed by the operating system.

In Linux, software RAID is commonly implemented using the MD (Multiple Devices) subsystem.

`mdadm` is the utility used to create, manage and monitor Linux software RAID arrays.

Example commands:

View software RAID status:

```bash
cat /proc/mdstat
```

Display details of an array:

```bash
mdadm --detail /dev/md0
```

### 2. Hardware RAID

Hardware RAID is managed by a dedicated RAID controller.

The controller handles RAID operations and presents logical drives to the operating system.

Common controller-management utilities include:

- StorCLI.
- PercCLI.
- MegaRAID management utilities.

These tools can be used to inspect and manage supported RAID controllers.

Examples of controller inspection commands:

```bash
storcli /c0 show
```

```bash
perccli /c0 show
```

The exact syntax depends on the installed utility and controller model.

### Difference

| Software RAID | Hardware RAID |
|---|---|
| Managed by the operating system | Managed by a RAID controller |
| Uses software such as Linux MD | Uses dedicated controller hardware |
| Commonly managed with `mdadm` | Managed with vendor utilities |
| Depends on OS RAID support | Depends on controller firmware and hardware |

### Storage QA Perspective

A Storage QA Engineer should verify:

- RAID configuration.
- Physical drive status.
- Logical drive status.
- RAID degraded state.
- Rebuild status.
- Controller health.
- Data availability after supported drive failures.

**Important:** The exact StorCLI, PercCLI and MegaRAID command syntax depends on the installed controller and utility version.

---

# SECTION 11 — PROCESS MANAGEMENT AND NETWORKING FOLLOW-UPS

## Q44. What is a Zombie Process? How do you identify it? Explain process priority using nice and renice.

**Answer:**

### Zombie Process

A zombie process is a process that has finished execution but still has an entry in the process table because its parent process has not yet collected its exit status.

The process is no longer executing, but its process-table entry remains.

### Identify a Zombie Process

```bash
ps -el
```

A process with the state `Z` is a zombie process.

Another example:

```bash
ps -eo pid,ppid,stat,cmd | grep Z
```

### How is it handled?

A zombie process cannot normally be terminated using `kill -9` because it has already finished execution.

The parent process must collect the child's exit status.

If necessary, the parent process must be investigated or restarted through an appropriate procedure.

### Process Priority

Linux uses scheduling priorities to decide how CPU time is shared among processes.

The nice value influences the priority of normal processes.

Nice values commonly range from:

- -20: Higher priority.
- 0: Default priority.
- +19: Lower priority.

### 1. nice

Starts a command with a selected nice value.

Example:

```bash
nice -n 10 command
```

### 2. renice

Changes the nice value of an existing process.

Example:

```bash
renice 5 -p 1234
```

### Difference

| nice | renice |
|---|---|
| Sets priority when starting a process | Changes priority of an existing process |
| Used with a new command | Used with an existing PID |

A lower nice value generally means higher scheduling priority. Changing a process to a higher priority may require administrative privileges.

---

## Q45. What is the difference between Hub, Switch and Router? What are Public IP, Private IP and VLAN?

**Answer:**

### 1. Hub

A hub is a basic network device that operates at the Physical Layer (Layer 1) of the OSI model.

- It connects multiple network devices.
- It receives incoming signals and repeats them to its other ports.
- It does not intelligently identify the destination device.
- It can create unnecessary network traffic.

### 2. Switch

A network switch commonly operates at the Data Link Layer (Layer 2).

- It connects devices within a local network.
- It learns MAC addresses.
- It forwards frames based on its MAC address table.
- It normally sends a frame to the appropriate destination port.

### 3. Router

A router operates at the Network Layer (Layer 3).

- It connects different IP networks.
- It forwards packets based on IP addresses.
- It uses routing information to select the next hop.
- It commonly acts as a default gateway.

### Difference

| Hub | Switch | Router |
|---|---|---|
| Layer 1 | Layer 2 | Layer 3 |
| Repeats signals | Forwards frames using MAC addresses | Routes packets using IP addresses |
| Does not learn MAC addresses | Maintains MAC address table | Maintains routing information |
| Connects devices at basic physical level | Connects devices within a LAN | Connects different networks |

### 4. Public IP Address

A public IP address is globally routable on the public Internet, subject to routing and network policies.

It is used for communication across public networks.

### 5. Private IP Address

A private IP address is used inside private networks and is not directly routed across the public Internet.

The common private IPv4 ranges are:

| Range | Private Network |
|---|---|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 |

Private addresses commonly access the Internet through NAT.

### 6. VLAN

VLAN stands for Virtual Local Area Network.

It is used to logically separate devices into different Layer 2 networks even when they are connected to the same physical switching infrastructure.

Benefits include:

- Network segmentation.
- Improved traffic isolation.
- Better network management.
- Separation of different network types.

**Example:**

A data center may use separate VLANs for:

- Host/server network.
- Storage network.
- BMC management network.
- Application network.

VLANs help separate network traffic and improve management and security.

---

## Q46. How would you troubleshoot an SSH connection failure in Linux? What would you check regarding sshd, network connectivity, gateway, port and service status?

**Answer:**

If an SSH connection fails, I would troubleshoot the issue layer by layer instead of immediately concluding that the SSH service is defective.

### Step 1 — Check Network Connectivity

Verify the server IP address:

```bash
ip addr
```

Check the default gateway:

```bash
ip route
```

Test connectivity to the server:

```bash
ping <SERVER_IP>
```

A failed ping alone does not prove the server is down because ICMP may be blocked.

### Step 2 — Check the SSH Service

Check SSH service status:

```bash
systemctl status sshd
```

Start the service if it is stopped and authorized to do so:

```bash
systemctl start sshd
```

Enable it during boot if required:

```bash
systemctl enable sshd
```

### Step 3 — Check the SSH Port

SSH commonly uses TCP port 22.

Check whether the server is listening:

```bash
ss -tulnp | grep :22
```

If the service is not listening, investigate the SSH service configuration and logs.

### Step 4 — Check Firewall Configuration

Check the firewall status:

```bash
systemctl status firewalld
```

Check configured rules:

```bash
firewall-cmd --list-all
```

Verify that the SSH service or required TCP port is permitted according to the server's network policy.

### Step 5 — Check SSH Configuration

Check the configuration file:

```bash
vi /etc/ssh/sshd_config
```

Verify relevant settings such as:

- Port.
- PermitRootLogin.
- PasswordAuthentication.
- AllowUsers, if configured.

Do not change security settings without authorization.

### Step 6 — Check SSH Logs

View SSH service logs:

```bash
journalctl -u sshd
```

On RHEL systems, authentication-related messages may also be recorded in:

```text
/var/log/secure
```

### Step 7 — Test the Connection Again

From the client system:

```bash
ssh username@SERVER_IP
```

For detailed connection debugging:

```bash
ssh -v username@SERVER_IP
```

This provides additional information about connection establishment and authentication.

### Storage QA Perspective

During SSH troubleshooting, I would identify whether the failure is related to:

1. Network connectivity.
2. Incorrect IP address or gateway.
3. SSH service status.
4. Port availability.
5. Firewall configuration.
6. Authentication or user permissions.

Finally, I would collect the relevant logs, identify the failure layer and verify SSH connectivity after the corrective action.

---

# SECTION 12 — ADDITIONAL FILE AND DIRECTORY OPERATIONS

## Q47. Explain Linux file and directory operations using touch, ls, mkdir, rmdir, cp, mv, rm, cd and pwd.

**Answer:**

Linux provides several commands to create, list, copy, move, rename and delete files and directories.

### 1. touch

Creates an empty file or updates its timestamps.

```bash
touch file.txt
```

Create multiple files:

```bash
touch file1.txt file2.txt file3.txt
```

### 2. ls

Lists files and directories.

```bash
ls
```

Important options:

| Command | Purpose |
|---|---|
| `ls -l` | Long listing format |
| `ls -a` | Display hidden files |
| `ls -h` | Human-readable sizes when used with long listing |
| `ls -t` | Sort by modification time |
| `ls -r` | Reverse the sort order |
| `ls -R` | List directories recursively |

Examples:

```bash
ls -lh
ls -la
ls -ltr
```

### 3. mkdir

Creates a directory.

```bash
mkdir directory1
```

Create parent directories if required:

```bash
mkdir -p /data/testing/logs
```

### 4. rmdir

Removes an empty directory.

```bash
rmdir directory1
```

### 5. cp

Copies files and directories.

Copy a file:

```bash
cp file1.txt file2.txt
```

Copy a file to another directory:

```bash
cp file.txt /data/
```

Copy a directory recursively:

```bash
cp -r source_dir destination_dir
```

### 6. mv

Moves or renames files and directories.

Rename a file:

```bash
mv old_file.txt new_file.txt
```

Move a file:

```bash
mv file.txt /data/
```

### 7. rm

Removes files.

```bash
rm file.txt
```

Remove multiple files:

```bash
rm file1.txt file2.txt
```

Remove a directory recursively:

```bash
rm -r directory1
```

Force removal:

```bash
rm -rf directory1
```

**Important:** `rm -rf` is destructive. Verify the path before executing it, especially on enterprise servers.

### 8. pwd

Displays the current working directory.

```bash
pwd
```

### 9. cd

Changes the current directory.

Examples:

```bash
cd /var/log
cd ..
cd ~
cd -
```

### Common Navigation Terms

- `.` means the current directory.
- `..` means the parent directory.
- `~` represents the current user's home directory.

---

## Q48. How do you view and edit files in Linux? Explain cat, head, tail, vi/vim and command history.

**Answer:**

Linux provides commands to display, inspect and edit file contents.

### 1. cat

Displays file contents.

```bash
cat file.txt
```

Create a file and enter content:

```bash
cat > file.txt
```

Append content to an existing file:

```bash
cat >> file.txt
```

### 2. head

Displays the first few lines of a file.

```bash
head file.txt
```

By default, it displays the first 10 lines.

Display the first 5 lines:

```bash
head -n 5 file.txt
```

### 3. tail

Displays the last few lines of a file.

```bash
tail file.txt
```

By default, it displays the last 10 lines.

Display the last 20 lines:

```bash
tail -n 20 file.txt
```

Follow a log file in real time:

```bash
tail -f /var/log/messages
```

This is particularly useful when monitoring logs during storage or server testing.

### 4. vi/vim

`vi` and `vim` are text editors used to create and edit files in Linux.

Open a file:

```bash
vi file.txt
```

### Important vi Modes

**1. Command Mode**

This is the default mode used for navigation and editor commands.

**2. Insert Mode**

Used to enter or modify text.

Press:

```text
i
```

to enter insert mode.

Press `Esc` to return to command mode.

**3. Last-Line Mode**

Used to save, exit and execute editor commands.

### Important vi Commands

| Command | Purpose |
|---|---|
| `i` | Insert text |
| `Esc` | Return to command mode |
| `:w` | Save the file |
| `:q` | Quit |
| `:wq` | Save and quit |
| `:q!` | Quit without saving |
| `dd` | Delete the current line |
| `u` | Undo the previous change |
| `/keyword` | Search for a keyword |
| `n` | Find the next match |
| `:set nu` | Display line numbers |

### 5. Command History

Displays previously executed commands.

```bash
history
```

Search command history:

```bash
history | grep ssh
```

This helps quickly locate and reuse previously executed commands.

---

## Q49. How do you use the find command to search for files and directories by name, type, size and location?

**Answer:**

The `find` command is used to search for files and directories based on specific criteria.

### 1. Search by Filename

```bash
find /root -name "file.txt"
```

Search filenames without case sensitivity:

```bash
find /root -iname "file.txt"
```

### 2. Search in the Current Directory

```bash
find . -name "file.txt"
```

The `.` represents the current working directory.

### 3. Search for Files Only

```bash
find . -type f
```

### 4. Search for Directories Only

```bash
find . -type d
```

### 5. Search for Empty Files

```bash
find . -type f -empty
```

### 6. Search for Empty Directories

```bash
find . -type d -empty
```

### 7. Search by File Size

Find files larger than 100 MB:

```bash
find /data -type f -size +100M
```

Find files smaller than 1 MB:

```bash
find /data -type f -size -1M
```

### 8. Search by Location

Search under the root filesystem:

```bash
find / -name "file.txt"
```

Search under a particular directory:

```bash
find /var/log -type f
```

### 9. Find and Delete Empty Files

```bash
find . -type f -empty -delete
```

**Important:** Always verify the search results before using `-delete`, especially when searching across an entire server.

---

## Q50. How do you search and replace text inside a file using Linux commands such as sed?

**Answer:**

`sed` stands for Stream Editor.

It is a command-line utility used to search, replace, delete and modify text in files or command output.

### 1. Search and Replace a String

```bash
sed 's/old/new/' file.txt
```

This replaces the first matching occurrence on each line in the displayed output.

### 2. Replace All Occurrences in Each Line

```bash
sed 's/old/new/g' file.txt
```

The `g` option means global replacement within each line.

### 3. Replace Text and Save the File

```bash
sed -i 's/old/new/g' file.txt
```

The `-i` option modifies the original file.

### 4. Replace Text and Keep a Backup

```bash
sed -i.bak 's/old/new/g' file.txt
```

This creates a backup file before modifying the original.

### 5. Delete Lines Containing a Keyword

```bash
sed '/error/d' file.txt
```

This removes lines matching `error` from the displayed output.

### 6. Use sed with grep or Other Commands

```bash
cat file.txt | sed 's/failed/error/g'
```

### Storage QA Example

Suppose a log contains the text `device failed`, and we need to replace it with `device error` in an output stream:

```bash
sed 's/device failed/device error/g' storage.log
```

**Important:** When modifying an original log or configuration file, keep a backup and verify the replacement. For evidence collection, it is generally safer to preserve the original log and create a modified copy.

---

# FINAL LINUX COMMAND REFERENCE

| Task | Linux Command |
|---|---|
| List files | `ls` |
| Create file | `touch` |
| Display file | `cat` |
| Copy file | `cp` |
| Move/rename file | `mv` |
| Delete file | `rm` |
| Create directory | `mkdir` |
| Remove empty directory | `rmdir` |
| Change directory | `cd` |
| Current directory | `pwd` |
| Search files | `find` |
| Search text | `grep` |
| Replace text | `sed` |
| Edit file | `vi` / `vim` |
| File permissions | `chmod` |
| Change ownership | `chown` |
| Change group | `chgrp` |
| User information | `id` |
| Current user | `whoami` |
| Disk devices | `lsblk` |
| Filesystem UUID | `blkid` |
| SCSI devices | `lsscsi` |
| Partition information | `fdisk -l` |
| Filesystem usage | `df -h` |
| Directory usage | `du -sh` |
| Create filesystem | `mkfs` |
| Check filesystem | `fsck` |
| Mount filesystem | `mount` |
| Unmount filesystem | `umount` |
| Multipath devices | `multipath -ll` |
| SMART information | `smartctl` |
| ATA drive information | `hdparm` |
| Software RAID status | `cat /proc/mdstat` |
| Hardware RAID information | `storcli` / `perccli` |
| Running processes | `ps -ef` |
| Live process monitoring | `top` |
| Terminate process | `kill` |
| Process by name | `pkill` |
| Memory information | `free -h` |
| Swap information | `swapon --show` |
| Service status | `systemctl status` |
| Kernel messages | `dmesg` |
| System logs | `journalctl` |
| PCI devices | `lspci` |
| USB devices | `lsusb` |
| CPU information | `lscpu` |
| Memory layout | `lsmem` |
| Hardware information | `dmidecode` |
| Loaded modules | `lsmod` |
| Load module | `modprobe` |
| Remove module | `rmmod` |
| Network interface details | `ip addr` |
| Routing table | `ip route` |
| Connectivity | `ping` |
| Network path | `traceroute` |
| DNS lookup | `nslookup` |
| SSH connection | `ssh user@IP` |
| File transfer | `scp` / `sftp` |
| Download a file | `wget URL` |
| Kernel version | `uname -r` |
| Hostname | `hostname` |
| Scheduled jobs | `crontab -e` |
| System uptime | `uptime` |
| Archive files | `tar` |
| Compress files | `zip` |
| Display command history | `history` |

# IMPORTANT DIFFERENCES FOR INTERVIEWS

| Topic | Key Difference |
|---|---|
| Linux vs Windows | Open-source Linux ecosystem vs proprietary Windows ecosystem |
| Desktop OS vs Server OS | Personal interactive computing vs network service delivery |
| BIOS vs UEFI | Legacy firmware interface vs modern firmware interface |
| MBR vs GPT | Traditional partition table vs modern GUID partition table |
| Hard Link vs Soft Link | Same inode vs pathname reference |
| chmod vs chown | Change permissions vs change ownership |
| SUID vs SGID | Effective file owner identity vs effective file group identity |
| Sticky Bit | Restricts deletion or renaming in shared directories |
| ACL vs Basic Permissions | Fine-grained access rules vs owner/group/others permissions |
| RAM vs Swap | Physical memory vs disk-backed virtual memory |
| df vs du | Filesystem usage vs directory/file usage |
| ext4 vs XFS | Different Linux journaling filesystems |
| Local Filesystem vs NFS | Locally attached filesystem vs network filesystem access |
| Software RAID vs Hardware RAID | OS-managed RAID vs controller-managed RAID |
| Multipath vs RAID | Multiple storage access paths vs combining drives into a RAID configuration |
| kill vs kill -9 | Graceful termination request vs forced termination |
| nice vs renice | Set priority when starting vs change priority of existing process |
| RPM vs YUM/DNF | Package-level utility vs repository/dependency manager |
| Service start vs enable | Start now vs start automatically during boot |
| insmod vs modprobe | Direct module insertion vs dependency-aware module loading |
| IP vs MAC | Logical network address vs link-layer hardware address |
| IPv4 vs IPv6 | 32-bit vs 128-bit address |
| Static vs Dynamic IP | Manually/reserved configuration vs DHCP assignment |
| SSH vs Telnet | Encrypted remote access vs unencrypted remote access |
| SCP vs SFTP | Secure copy operation vs interactive file-transfer protocol |
| Hub vs Switch vs Router | Signal repetition vs frame forwarding vs IP routing |
| Public IP vs Private IP | Globally routable address vs private network address |
| BIOS/UEFI Enumeration vs PCIe Link Training | Device discovery/configuration vs physical link establishment |
| Kernel vs initramfs | Main operating-system kernel vs temporary early-boot filesystem |
| initramfs vs Root Filesystem | Temporary boot environment vs actual Linux installation |
| switch_root vs Reboot | Transition to actual root filesystem vs restart the system |
| systemd vs getty | System and service manager vs terminal login service |

---

