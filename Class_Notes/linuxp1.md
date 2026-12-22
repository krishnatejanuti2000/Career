# LINUX — INTERVIEW PREPARATION

---

# PRIORITY 1 — ESSENTIAL

## Q1. What is Linux? Explain Linux as an Operating System and its role in a Server Environment.

**Answer:**

Linux is an open-source, Unix-like operating system based on the Linux kernel. It acts as an interface between applications and computer hardware and manages resources such as CPU, memory, storage devices and network interfaces.

Linux is widely used in enterprise servers, storage systems, cloud infrastructure and networking devices.

### Linux Architecture

Linux can be understood through these layers:

1. **Hardware:** CPU, RAM, storage devices and network interfaces.
2. **Kernel:** The core of the operating system. It manages processes, memory, devices, filesystems and hardware communication.
3. **Shell:** Provides a command-line interface through which users execute commands.
4. **Utilities and Applications:** Programs used to perform system and user tasks.
5. **Users:** Interact with the system through applications or command-line interfaces.

```text
           Users
              |
      Applications / Utilities
              |
            Shell
              |
            Kernel
              |
           Hardware
      CPU | RAM | Storage | NIC
```

### Role of Linux in a Server Environment

- Manages server hardware resources such as CPU, RAM, storage and network interfaces.
- Supports multiple users with separate accounts and permissions.
- Runs services such as SSH, web servers, databases and storage services.
- Provides command-line tools for system administration and troubleshooting.
- Supports enterprise storage devices, filesystems, RAID and multipathing through suitable kernel components and tools.

**Example:** On a storage server, Linux can detect NVMe or SCSI devices, manage filesystems and mount points, run storage services, and provide commands such as `lsblk`, `lsscsi` and `multipath` for inspection.

**Important point:** Linux technically refers to the kernel; a Linux distribution combines the kernel with system utilities, libraries, package management and other components to provide a complete operating system.

---

## Q2. Explain common Linux File and Directory Operations.

**Answer:**

Linux provides commands to create, list, navigate, copy, move and delete files and directories.

### File Operations

| Operation | Command | Purpose |
|---|---|---|
| Create a file | `touch file.txt` | Creates an empty file or updates its timestamp |
| View file content | `cat file.txt` | Displays file content |
| Copy a file | `cp source.txt destination.txt` | Copies a file |
| Rename or move a file | `mv old.txt new.txt` | Renames or moves a file |
| Delete a file | `rm file.txt` | Removes a file |

### Directory Operations

| Operation | Command | Purpose |
|---|---|---|
| Create a directory | `mkdir test` | Creates a directory |
| Remove an empty directory | `rmdir test` | Removes an empty directory |
| Remove a directory and its contents | `rm -r test` | Removes a directory recursively |
| Copy a directory | `cp -r source_dir destination_dir` | Copies a directory and its contents |
| Change directory | `cd /home/user` | Moves to another directory |
| Show current directory | `pwd` | Displays the current working directory |

### Listing Files

```bash
ls       # List files and directories
ls -l    # Long listing with permissions and ownership
ls -a    # Include hidden files
ls -lh   # Human-readable file sizes
ls -lt   # Sort by modification time
```

**Important:** Commands such as `rm -r` and especially `rm -rf` can permanently remove data. Verify the path and target before executing them on a server.

---

## Q3. Explain the Linux Filesystem Hierarchy and important directories.

**Answer:**

Linux follows a hierarchical filesystem structure. All files and directories are organized under a common root directory, represented by `/`.

| Directory | Purpose |
|---|---|
| `/` | Root of the complete directory hierarchy |
| `/root` | Home directory of the root user |
| `/home` | Home directories of regular users |
| `/etc` | System configuration files |
| `/boot` | Kernel, initramfs and bootloader-related files |
| `/bin` | Essential user commands; commonly linked into `/usr/bin` on modern distributions |
| `/sbin` | System administration commands; commonly linked into `/usr/sbin` on modern distributions |
| `/usr` | User applications, libraries and utilities |
| `/var` | Variable data such as logs, caches and spool files |
| `/var/log` | System and application logs |
| `/dev` | Device files representing hardware and virtual devices |
| `/proc` | Virtual filesystem providing process and kernel information |
| `/sys` | Virtual filesystem exposing kernel and device information |
| `/run` | Runtime data for processes and services since boot |
| `/tmp` | Temporary files |
| `/mnt` | Common temporary mount point |
| `/media` | Common mount location for removable media |
| `/opt` | Optional application software |

### Important Configuration and Information Files

- `/etc/passwd` — user account information.
- `/etc/shadow` — password hashes and password-aging information; access is restricted.
- `/etc/group` — group information.
- `/etc/fstab` — filesystems configured for mounting, including persistent mounts.
- `/etc/hostname` — system hostname on systems using this file.
- `/proc/cpuinfo` — processor information exposed by the kernel.
- `/proc/meminfo` — memory information exposed by the kernel.

**Important:** `/proc` and `/sys` are virtual filesystems that expose runtime kernel and device information; they are not ordinary directories containing regular disk-backed files.

---

## Q4. What are Linux File Permissions? Explain Read, Write, Execute, chmod and chown.

**Answer:**

Linux file permissions control who can read, modify or execute a file and who can access a directory.

There are three basic permissions:

| Permission | Symbol | Numeric value | Meaning for a file |
|---|---|---:|---|
| Read | `r` | 4 | Read file contents |
| Write | `w` | 2 | Modify file contents |
| Execute | `x` | 1 | Execute the file |

Permissions are assigned to three categories:

1. **User/Owner** — the file's owner.
2. **Group** — members of the file's group.
3. **Others** — all other users.

For directories, read allows listing names, write allows creating or removing directory entries (subject to other controls), and execute allows traversing or accessing entries in the directory.

### Example: `ls -l`

```text
-rwxr-xr--
```

```text
Owner     Group     Others
rwx       r-x       r--
```

### Numeric Permissions

- `7 = 4 + 2 + 1 = rwx`
- `6 = 4 + 2 = rw-`
- `5 = 4 + 1 = r-x`
- `4 = r--`

### chmod — Change Permissions

`chmod` changes the permissions of a file or directory.

```bash
chmod 755 script.sh
chmod 644 file.txt
chmod u+x script.sh
```

`755` gives the owner read, write and execute permissions, and gives the group and others read and execute permissions.

### chown — Change Ownership

`chown` changes the owner of a file or directory.

```bash
chown user1 file.txt
chown user1:group1 file.txt
```

The second command changes both the owner and group.

---

## Q5. What is Process Management in Linux?

**Answer:**

A process is an instance of a running program. When an application or command is started, the operating system creates a process to execute it and allocates the required resources.

Each process has a Process ID (PID). A child process also has a Parent Process ID (PPID), which identifies the process that created it.

### Common Process Types

- **Foreground process:** Runs in the current terminal and normally occupies that terminal until it finishes.
- **Background process:** Runs without keeping the terminal occupied. It can be started by adding `&` to the command.

Example:

```bash
sleep 100 &
```

### Commands Used for Process Management

| Command | Purpose |
|---|---|
| `ps` | Displays processes associated with the current terminal |
| `ps -ef` | Displays processes across the system |
| `ps aux` | Displays detailed process information, including CPU and memory usage |
| `top` | Monitors processes and system resource usage in real time |
| `pgrep sshd` | Finds process IDs by process name |
| `ps -p <PID> -f` | Displays details for a specific process |
| `kill <PID>` | Sends SIGTERM by default, requesting graceful termination |
| `kill -9 <PID>` | Sends SIGKILL for forced termination |
| `pkill <name>` | Sends a signal to processes selected by name |

**Important:** Prefer normal termination using `kill <PID>` first, because SIGTERM allows the process to perform cleanup. Use `kill -9` only when necessary because SIGKILL cannot be handled by the process.

---

## Q6. Explain the Linux Booting Process.

**Answer:**

The Linux booting process is the sequence of hardware initialization and operating-system startup activities that takes an enterprise server from AC power and standby state to the Linux login prompt.

### 1. Standby Power and BMC Initialization

When AC power is connected, the PSU provides standby power to selected motherboard circuits, including the BMC and platform power-control circuitry.

The BMC starts its management firmware even when the main server is switched off. This allows administrators to monitor hardware health, view events and perform supported remote-management operations.

### 2. Server Power-On and Power Sequencing

When the physical power button is pressed or a remote power-on request is sent through the BMC, the platform power-control logic starts the main power-on sequence.

The PSU enables its main DC outputs. The motherboard's Voltage Regulator Modules (VRMs) convert the power into the voltage levels required by the CPU, memory and other components. When the PSU outputs become stable, it provides a Power Good (`PWR_OK`) signal.

On platforms that use a CPLD for power sequencing, the CPLD assists the platform control logic by coordinating power-enable signals, checking power-good conditions and helping control reset sequencing. Once the required power rails and clocks are stable, the platform releases the CPU and other components from reset.

### 3. PCIe Link Establishment

As PCIe devices such as NVMe SSDs, RAID controllers and network cards receive the required power, clocks and reset release, their PCIe links begin training between the Root Ports and connected Endpoints.

The PCIe Link Training and Status State Machine (LTSSM) moves through states such as Detect, Polling and Configuration, and reaches the active **L0** state when the link is established. The devices negotiate the supported link speed and lane width.

This is a hardware-level process. It does not require Linux or its drivers, and it can overlap with the CPU's early startup and firmware execution.

### 4. CPU Startup and BIOS/UEFI Execution

After the CPU is released from reset, it begins fetching instructions from a predefined location called the **Reset Vector**. This leads to execution of the motherboard firmware:

- **BIOS:** Basic Input/Output System.
- **UEFI:** Unified Extensible Firmware Interface.

### 5. Firmware Initialization, POST and PCIe Enumeration

BIOS/UEFI initializes essential platform hardware, including system memory, chipset and supported storage and I/O controllers. Memory training is performed where required, and the firmware performs **POST (Power-On Self-Test)** to check whether important hardware components are functioning well enough for booting to continue.

The firmware also performs **PCIe enumeration**. It scans the PCIe bus hierarchy, reads device Configuration Space information such as Vendor ID and Device ID, discovers the connected devices, assigns bus numbers and allocates resources such as memory space through Base Address Registers (BARs).

**Important distinction:** PCIe link training establishes the physical connection. PCIe enumeration discovers and configures the devices on those links.

### 6. Firmware Configuration and Boot-Device Selection

The firmware reads its saved configuration, including the boot order, and selects the boot device to try first.

In traditional Legacy BIOS systems, settings are commonly maintained in battery-backed CMOS memory. Modern UEFI systems store boot variables and configuration in non-volatile firmware storage (NVRAM), so they do not rely on the CMOS battery for those boot variables.

For example, the server may be configured to boot from an internal NVMe SSD, a SAN boot LUN or another supported device.

### 7. Bootloader Discovery — Legacy BIOS and UEFI

The firmware must now locate and load the bootloader. Legacy BIOS and UEFI do this differently.

**Legacy BIOS boot:**

- BIOS reads the first sector of the selected boot disk, traditionally the Master Boot Record (MBR), into memory.
- The initial GRUB component (`boot.img`) is stored in the boot-code area.
- Because this area is too small for the complete bootloader, GRUB loads its next component (`core.img`) from the appropriate reserved disk area, such as the post-MBR gap. On a GPT disk using Legacy BIOS, a BIOS Boot Partition is used.
- GRUB then continues its startup.

**UEFI boot:**

- UEFI reads a boot entry from firmware NVRAM. The entry identifies the EFI application to launch.
- The EFI application is normally stored in the EFI System Partition (ESP), which uses a FAT filesystem, commonly FAT32.
- UEFI uses its firmware-level drivers to access the ESP and load the EFI application.
- When Secure Boot is enabled, a trusted component such as `shim` may be loaded before GRUB to maintain the verified boot chain.

Both paths can then reach the GRUB bootloader.

### 8. GRUB Bootloader and Linux Kernel Loading

GRUB reads its configuration file, `grub.cfg`, which contains the available boot entries, default selection, timeout and kernel parameters.

After the Linux entry is selected, GRUB loads the Linux kernel image (`vmlinuz`) and the initial RAM filesystem (`initramfs`) into memory. It also passes the required kernel command-line parameters, including information about the root filesystem, and transfers control to the kernel.

### 9. Linux Kernel Initialization and initramfs

The kernel begins initializing memory management, CPU scheduling, interrupt handling and essential device support. It initializes its PCI subsystem, discovers and registers devices, and matches them with the appropriate Linux drivers.

The kernel then unpacks `initramfs`, a temporary filesystem containing early-boot drivers, utilities and scripts. It runs the `/init` program inside that environment. For example, the required NVMe or storage drivers may be loaded so the system can locate the device that contains the Linux root filesystem.

### 10. Finding and Mounting the Actual Root Filesystem

The early userspace environment identifies the partition or storage device containing the installed Linux system. Depending on the configuration, it may first assemble software RAID, activate LVM, establish multipath devices or unlock encrypted storage.

It mounts the actual root filesystem at a temporary location. On RHEL-based systems, this location is commonly `/sysroot`. After the required preparation, the system performs `switch_root`, making the real root filesystem the active `/` filesystem. The data is not copied; the active root filesystem is changed.

### 11. systemd Initialization and Service Startup

After switching to the actual root filesystem, the system starts its main userspace initialization manager. On modern RHEL and many other Linux distributions, this is **systemd**, which runs as **PID 1**.

`systemd` mounts the required filesystems and starts services according to the configured target. For example:

- `multi-user.target` provides a multi-user command-line server environment.
- `graphical.target` provides a graphical environment.

### 12. Login Prompt and User Login

Once the required services are running, `getty` provides a text-console login prompt (or the corresponding console service provides one for a serial console).

The user enters a username and password. Linux checks the credentials using its configured authentication mechanism. After successful login, the user's configured shell, such as Bash, starts and the server is ready for normal use.

### Complete Boot Sequence

```text
AC Power Connected
        |
Standby Power Available
        |
BMC Initialization
        |
Power Button / Remote Power-On Request
        |
Main Power Sequencing (CPLD assists where used)
        |
PSU Power Good, Stable Rails and Reset Release
        |
PCIe Link Training (LTSSM reaches L0)
        |
CPU Starts at Reset Vector
        |
BIOS / UEFI Execution
        |
Hardware Initialization + Memory Training + POST
        |
PCIe Enumeration and Resource Allocation
        |
Firmware Configuration and Boot-Device Selection
        |
Legacy BIOS or UEFI Loads the Bootloader
        |
GRUB Loads Kernel (vmlinuz) + initramfs
        |
Kernel Initialization + Early Drivers
        |
Find and Mount Actual Root Filesystem
        |
switch_root
        |
systemd (PID 1) + Services / Target
        |
getty Login Prompt
        |
User Authentication and Shell
        |
Linux Ready for Use
```

**Important points to remember:**

- The BMC can be active on standby power before the main host is powered on.
- The CPLD assists with power sequencing on platforms designed to use it; the exact responsibility varies by server model.
- PCIe link training establishes the physical link; enumeration later discovers and configures the devices.
- Legacy BIOS and UEFI use different methods to load the bootloader, but both can proceed to GRUB.
- `initramfs` helps the kernel locate and prepare the actual root filesystem before `switch_root`.
- `systemd` manages normal userspace startup and services before the login prompt appears.

**Reference:** This sequence follows your separate *Linux Booting Process* seminar and keeps its 12 stages, while summarizing each stage for an interview explanation. The seminar remains a separate document.

## Q7. How do you identify disks and manage partitions in Linux?

**Answer:**

First, identify the storage devices and confirm the correct target disk. Then inspect or create the required partition layout.

### 1. Identify Disks

| Command | Purpose |
|---|---|
| `lsblk` | Lists block devices, partitions and their relationships |
| `lsblk -f` | Displays filesystem types, labels and UUIDs |
| `fdisk -l` | Lists disks and partition tables |
| `lsscsi` | Lists SCSI/SAS devices |
| `nvme list` | Lists NVMe devices and namespaces |
| `lspci` | Helps identify PCIe storage controllers and devices |

Example:

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS,MODEL
fdisk -l
lsscsi
nvme list
```

Common device names include `/dev/sda` for a SCSI/SATA-style disk and `/dev/nvme0n1` for an NVMe namespace. Partition names commonly look like `/dev/sda1` and `/dev/nvme0n1p1`.

### 2. Understand the Partition Table

A partition is a logical division of a physical disk. The common partition-table formats are:

- **MBR:** Traditionally supports up to four primary partition entries. One entry can be an extended partition containing logical partitions.
- **GPT:** Uses a different partition structure and does not use the MBR primary/extended/logical partition model. It supports much larger disks and more partitions.

### 3. Create or Manage Partitions Using fdisk

Open the target disk:

```bash
fdisk /dev/sdb
```

Common interactive options:

| Option | Purpose |
|---|---|
| `m` | Display help |
| `p` | Display the partition table |
| `n` | Create a new partition |
| `d` | Delete a partition |
| `t` | Change a partition type |
| `w` | Write changes and exit |
| `q` | Exit without saving changes |

After creating a partition, verify the layout:

```bash
lsblk
fdisk -l /dev/sdb
```

**Important:** Partition changes can destroy existing data. Identify the correct disk and check whether it contains mounted filesystems or important data before changing its partition table. Use a dedicated, approved test disk for partitioning practice; do not modify the operating-system disk.

## Q8. What is a Linux Filesystem? Explain Filesystem Creation, Mounting and `/etc/fstab`.

**Answer:**

A filesystem is the structure and set of rules an operating system uses to organize, store and retrieve data on a storage device or partition. It manages files, directories, metadata, permissions and free-space allocation.

Common Linux filesystems include **ext4** and **XFS**. XFS is commonly used on enterprise RHEL systems.

### 1. Create a Filesystem

After identifying and partitioning the correct disk, create a filesystem on the target partition.

```bash
mkfs.xfs /dev/sdb1       # Create an XFS filesystem
mkfs.ext4 /dev/sdb1      # Create an ext4 filesystem
```

**Important:** `mkfs` writes a new filesystem and can destroy existing data on the selected partition. Confirm the device identity before running it.

### 2. Mount the Filesystem

Mounting attaches a filesystem to a directory called a mount point so that its contents can be accessed.

```bash
mkdir -p /mnt/data
mount /dev/sdb1 /mnt/data
```

Verify the mount and filesystem usage:

```bash
lsblk -f
df -hT
```

To detach the filesystem:

```bash
umount /mnt/data
```

The filesystem must not be in active use when it is unmounted.

### 3. Configure Persistent Mounting with `/etc/fstab`

A manual mount normally does not persist after reboot. The `/etc/fstab` file defines filesystems that should be mounted automatically during system startup or when requested.

First, obtain the filesystem UUID:

```bash
blkid /dev/sdb1
```

Example entry for an XFS filesystem:

```text
UUID=<filesystem-uuid>  /mnt/data  xfs  defaults  0  0
```

The six fields are:

1. **Device:** Device path, UUID or other filesystem identifier.
2. **Mount point:** Directory where the filesystem is attached.
3. **Filesystem type:** For example, `xfs` or `ext4`.
4. **Mount options:** For example, `defaults`.
5. **Dump field:** Legacy backup utility setting, commonly `0`.
6. **Pass field:** Filesystem check order; `0` disables the boot-time check for that entry.

Validate the file before rebooting:

```bash
mount -a
```

If the command reports an error, correct `/etc/fstab` before rebooting. An incorrect entry can cause boot or mount problems.

**Important:** Prefer UUIDs over `/dev/sdX` names for persistent mounts because device names can change between boots.

## Q9. How do you verify Multipathing and perform basic Storage Troubleshooting in Linux?

**Answer:**

### 1. What is Multipathing?

Multipathing provides multiple physical paths between a Linux server and the same storage device, commonly a SAN LUN. The paths may pass through different HBAs, SAN switches and storage-array target ports.

It provides path redundancy and high availability. Depending on the configured policy and storage array, it may also distribute I/O across available paths.

Linux Device Mapper Multipath combines multiple paths to the same storage LUN and presents one logical multipath device to the operating system.

### 2. Verify Multipathing

| Command | Purpose |
|---|---|
| `multipath -ll` | Displays multipath maps, WWIDs and underlying paths |
| `systemctl status multipathd` | Checks the multipath daemon status |
| `multipathd show maps` | Displays multipath maps |
| `multipathd show paths` | Displays path information |
| `lsblk` | Shows block devices and the resulting device relationships |
| `lsscsi` | Lists SCSI devices |

Example:

```bash
systemctl status multipathd
multipath -ll
multipathd show maps
multipathd show paths
lsblk
lsscsi
```

Verify that the expected LUN is detected, that the expected number of paths is visible, and that the paths are in usable states. If one path fails, I/O should continue through another healthy path according to the multipath policy and supported storage configuration.

**Note:** Device Mapper Multipath is commonly used for SCSI/SAN LUNs. NVMe multipathing uses NVMe-specific support and should be checked with NVMe-aware tools such as `nvme list-subsys` where configured.

### 3. Basic Storage Troubleshooting

If Linux does not detect a drive or storage LUN, troubleshoot layer by layer:

1. **Physical connectivity:** Check drive seating, cabling, backplane, HBA and link indicators.
2. **BIOS/UEFI and controller:** Verify that the device or controller is detected and configured correctly.
3. **PCIe/controller detection:** Use `lspci` to check whether the PCIe storage controller or NVMe device is enumerated.
4. **Operating-system device detection:** Use `lsscsi`, `lsblk` and `fdisk -l` to check whether Linux sees the device or block device.
5. **Kernel and driver:** Check loaded modules with `lsmod` and inspect kernel messages for driver errors, link failures or timeouts.
6. **Multipath:** For SAN LUNs, check `multipath -ll`, the `multipathd` service and the individual path states.

Useful log commands:

```bash
dmesg -T
journalctl -k
```

If necessary, isolate the issue by comparing a known-good drive, slot or path in an approved test environment. Collect `lspci`, `lsscsi`, `lsblk`, kernel logs, multipath output and the relevant hardware/firmware configuration before reporting a defect.

**Storage QA focus:** Confirm whether the failure is at the drive, slot/backplane, controller/HBA, PCIe/SAN path, driver or operating-system layer. Do not assume every detection failure means the drive itself is defective.

---

# PRIORITY 2 — IMPORTANT

## Q1. How do you manage Users and Groups in Linux?

**Answer:**

Linux is a multi-user operating system. User accounts identify who can access the system, while groups allow permissions to be managed for multiple users together.

Each user has a User ID (UID), and each group has a Group ID (GID).

### Common User Management Commands

| Operation | Command | Purpose |
|---|---|---|
| Create a user with a home directory | `useradd -m username` | Creates a user account and home directory |
| Set or change a password | `passwd username` | Sets the user's password |
| Modify a user | `usermod ... username` | Changes account properties |
| Add a user to a supplementary group | `usermod -aG groupname username` | Adds group membership without replacing existing supplementary groups |
| Delete a user | `userdel username` | Removes the account |
| Delete a user and home directory | `userdel -r username` | Removes the account and its home directory |

### Common Group Management Commands

```bash
groupadd groupname
groupdel groupname
usermod -aG groupname username
```

### Verify Users and Groups

```bash
id username       # UID, primary GID and supplementary groups
groups username   # Group memberships
whoami            # Current username
who               # Currently logged-in users
```

### Important Account Files

| File | Purpose |
|---|---|
| `/etc/passwd` | User account information, including username and UID |
| `/etc/shadow` | Password hashes and password-aging information; restricted access |
| `/etc/group` | Group names, GIDs and group membership information |

**Example:** To create a user and add them to an existing testing group:

```bash
sudo useradd -m tester1
sudo passwd tester1
sudo usermod -aG testing tester1
id tester1
```

**Important:** Use `-aG` when adding supplementary group membership. Using `-G` without `-a` can replace the user's existing supplementary group list.

---

## Q2. Explain Linux Networking Fundamentals, including IP Address, MAC Address, Subnet Mask and Gateway.

**Answer:**

Linux networking allows a server to communicate with other devices on the same network and across different networks.

### 1. IP Address

An IP address is a logical address assigned to a network interface. It identifies the interface for communication over an IP network.

- **IPv4:** 32-bit address written in dotted-decimal format, for example `192.168.1.10`.
- **IPv6:** 128-bit address written in hexadecimal notation, for example `2001:db8::10`.

### 2. MAC Address

A MAC (Media Access Control) address is a link-layer address associated with a network interface. It is used for frame delivery on the local network.

Example: `00:1A:2B:3C:4D:5E`.

### 3. Subnet Mask

A subnet mask identifies the network portion and host portion of an IPv4 address.

Example:

```text
IP address:   192.168.1.10
Subnet mask:  255.255.255.0
Prefix:       /24
Network:      192.168.1.0/24
```

### 4. Default Gateway

The default gateway is the router or next-hop device that a server uses to reach destinations outside its local network.

Example: If the server is `192.168.1.10/24` and its gateway is `192.168.1.1`, traffic for another network is sent to `192.168.1.1`.

### Useful Linux Commands

```bash
ip addr show    # View IP addresses
ip link show    # View network interfaces and link state
ip route        # View the routing table and default gateway
```

**Key difference:** IP addresses support logical communication across networks; MAC addresses support local link-layer delivery. The subnet mask defines the local IP network, and the default gateway provides a route to other networks.

---

## Q3. What is the difference between Static and Dynamic IP Configuration? How do you configure a Static IP using `nmcli`?

**Answer:**

### Static IP Configuration

A static IP address is manually configured or reserved so that a device consistently uses the same address. It is commonly used for servers, storage systems and management interfaces.

### Dynamic IP Configuration

A dynamic IP address is automatically assigned, commonly through DHCP. The address and other network settings are provided through a lease and may change when the lease is renewed or the device reconnects.

| Static IP | Dynamic IP |
|---|---|
| Manually configured or reserved | Automatically assigned, commonly through DHCP |
| Intended to remain consistent | May change when the lease changes |
| Common for servers and infrastructure devices | Common for client systems and automatically managed networks |

### Configure a Persistent Static IP Using `nmcli`

`nmcli` is the command-line utility for managing NetworkManager connections.

**Step 1 — Identify the network device and connection profile.**

```bash
nmcli device status
nmcli connection show
```

**Step 2 — Modify the correct connection profile.**

Example values below must be replaced with the approved addresses and actual connection name for the environment:

```bash
sudo nmcli connection modify "Wired connection 1" \
ipv4.method manual \
ipv4.addresses 192.168.1.50/24 \
ipv4.gateway 192.168.1.1 \
ipv4.dns 192.168.1.2
```

**Step 3 — Activate the connection.**

```bash
sudo nmcli connection up "Wired connection 1"
```

**Step 4 — Verify the configuration.**

```bash
ip addr show
ip route
nmcli device show
```

### Configure DHCP

To use automatic IPv4 configuration:

```bash
sudo nmcli connection modify "Wired connection 1" ipv4.method auto
sudo nmcli connection up "Wired connection 1"
```

**Important:** The connection profile name and interface name may differ. When changing a remote server's IP address, an SSH session may disconnect; perform the change through an approved console or management path and confirm the new address before ending access.

---

## Q4. What is DNS? Explain its role in Linux Networking.

**Answer:**

DNS stands for **Domain Name System**. It translates human-readable domain names into IP addresses so systems can locate and communicate with network services.

**Example:** When a Linux server accesses `example.com`, it queries a DNS resolver to obtain the IP address associated with that name. The server can then use that address to establish the network connection.

### DNS in Linux

- DNS resolver settings tell Linux which DNS servers to query.
- `/etc/resolv.conf` commonly contains resolver configuration; on many modern systems it may be managed by NetworkManager or `systemd-resolved`.
- `/etc/hosts` provides local hostname-to-address mappings that can be used without querying DNS.

### Useful Commands

```bash
getent hosts example.com
nslookup example.com
dig example.com
```

These commands help verify whether a hostname resolves to an IP address. `getent` follows the system's configured name-service lookup path, while `nslookup` and `dig` query DNS.

**Why DNS is important:** Applications and administrators can use stable names instead of remembering IP addresses. Correct DNS configuration is important for server access, package repositories, storage management systems and other network services.

---

## Q5. How do you install and manage packages using RPM, DNF, APT and dpkg?

**Answer:**

Package managers are used to install, update, remove and query software packages in Linux. The tools differ between Red Hat-based and Debian-based distributions.

### 1. RPM

RPM (RPM Package Manager) manages individual `.rpm` package files and is used by RHEL-based distributions.

```bash
rpm -ivh package.rpm       # Install a package
rpm -Uvh package.rpm       # Upgrade or install a package
rpm -qa                    # List installed packages
rpm -qa | grep package     # Search installed package list
rpm -e package_name        # Remove a package
```

RPM is a lower-level package tool; installing a local RPM directly does not provide the same automatic repository-based dependency handling as DNF.

### 2. DNF

DNF (Dandified YUM) is the standard repository-based package manager in modern RHEL releases. It downloads packages from configured repositories and handles dependencies.

```bash
sudo dnf install package_name
sudo dnf update
sudo dnf remove package_name
dnf search package_name
dnf list installed
dnf repolist
```

### 3. APT

APT (Advanced Package Tool) is the high-level package manager used by Debian-based distributions such as Ubuntu. It works with configured repositories and resolves dependencies.

```bash
sudo apt update
sudo apt install package_name
sudo apt upgrade
sudo apt remove package_name
apt list --installed
```

### 4. dpkg

`dpkg` is a lower-level tool for installing and managing individual `.deb` packages on Debian-based systems.

```bash
sudo dpkg -i package.deb
dpkg -l                    # List package status
dpkg -l | grep package     # Search installed packages
sudo dpkg -r package_name  # Remove a package, keeping configuration files where applicable
```

### Comparison

| Tool | Package format / role | Common distributions |
|---|---|---|
| RPM | Low-level manager for `.rpm` packages | RHEL family |
| DNF | Repository-based manager; resolves dependencies | Modern RHEL family |
| APT | Repository-based high-level manager; resolves dependencies | Debian / Ubuntu |
| dpkg | Low-level manager for `.deb` packages | Debian / Ubuntu |

**Important:** Use DNF or APT for normal repository-based installation because they handle dependencies. RPM and dpkg are useful for querying and managing individual package files. On RHEL 9, DNF is the standard package-management command.

---

## Q6. What is Service Management in Linux? Explain `systemctl`.

**Answer:**

A Linux service is a background process or system component that provides functionality to the operating system or other applications. Examples include SSH, networking, firewall and storage-related services.

On modern Linux distributions such as RHEL, services are commonly managed by `systemd` using the `systemctl` command.

### Common `systemctl` Commands

| Operation | Command | Purpose |
|---|---|---|
| Check status | `systemctl status sshd` | Shows whether the service is running and recent status information |
| Start | `sudo systemctl start sshd` | Starts the service now |
| Stop | `sudo systemctl stop sshd` | Stops the service now |
| Restart | `sudo systemctl restart sshd` | Stops and starts the service again |
| Reload | `sudo systemctl reload service_name` | Asks a service to reload its configuration, if supported |
| Enable | `sudo systemctl enable sshd` | Configures the service to start automatically at boot |
| Disable | `sudo systemctl disable sshd` | Removes its automatic-start configuration |
| List running services | `systemctl list-units --type=service --state=running` | Lists active running service units |

### Important Difference

- `start` and `stop` affect the service's current state.
- `enable` and `disable` affect whether it is configured to start automatically during boot.
- `restart` restarts a service; `reload` asks it to reread its configuration without a full restart, when supported.

**Example:** If remote SSH access is unavailable, first inspect the service rather than immediately restarting it:

```bash
systemctl status sshd
journalctl -u sshd
```

---

## Q7. What are Linux Run Levels and Systemd Targets?

**Answer:**

Run levels are traditional SysV init operating modes that define which services and system functions are available. Modern Linux distributions such as RHEL use `systemd` targets to define the system's operating state.

### Traditional Run Levels

| Run Level | Traditional meaning |
|---|---|
| 0 | Halt / power off |
| 1 | Single-user / rescue mode |
| 2 | Multi-user mode; meaning varies by distribution |
| 3 | Multi-user command-line mode |
| 4 | Usually unused or custom-defined |
| 5 | Multi-user graphical mode |
| 6 | Reboot |

### Common systemd Targets

| Target | Purpose |
|---|---|
| `poweroff.target` | Shut down the system |
| `rescue.target` | Enter rescue mode |
| `multi-user.target` | Multi-user command-line operating mode |
| `graphical.target` | Multi-user mode with a graphical login environment |
| `reboot.target` | Reboot the system |

### Useful Commands

Check the default target:

```bash
systemctl get-default
```

Set command-line mode as the default:

```bash
sudo systemctl set-default multi-user.target
```

Set graphical mode as the default:

```bash
sudo systemctl set-default graphical.target
```

Check the current run level in compatible environments:

```bash
runlevel
```

**Important:** Traditional run-level meanings can vary between distributions. On modern RHEL systems, `systemd` targets are the relevant operating-mode mechanism. `set-default` changes the target used for future boots; it does not by itself switch the current session immediately.

---

## Q8. Which Linux Logs are important for Troubleshooting?

**Answer:**

Linux logs record operating-system activity, service events, hardware messages, warnings and errors. They help identify when a failure occurred and provide evidence for troubleshooting.

### Important Log Locations

| Log location | Purpose |
|---|---|
| `/var/log/messages` | General system messages on RHEL-family systems when rsyslog is configured |
| `/var/log/secure` | Authentication and security-related messages on RHEL-family systems |
| `/var/log/boot.log` | Boot-related messages, where configured |
| `/var/log/` | Directory containing system and application logs |
| systemd journal | Centralized logs for the system, kernel and services |

The exact log files available depend on the distribution and logging configuration. On modern systems, some information may be available primarily through the systemd journal.

### Useful Commands

```bash
dmesg -T                 # Kernel ring-buffer messages with readable timestamps
journalctl               # View system journal
journalctl -b             # Logs from the current boot
journalctl -b -1          # Logs from the previous boot, if retained
journalctl -k             # Kernel messages
journalctl -u sshd        # Logs for a particular service
tail -f /var/log/messages # Follow a log file, if present
```

### Logs to Collect During a Server or Storage Failure

- System and kernel messages.
- Boot logs, if the failure occurs during startup.
- Service-specific logs.
- Authentication logs, if access is involved.
- Crash dumps or core dumps, if generated.
- BMC System Event Log (SEL), when hardware or platform failure is suspected.

**Storage QA example:** If an NVMe drive disappears during a test, inspect:

```bash
dmesg -T
journalctl -k
lsblk
lspci
```

Correlate the timestamps with drive/controller firmware details and relevant BMC events. This helps distinguish a device, PCIe, driver, controller or operating-system issue.

---

## Q9. What is a Linux Kernel Module? Explain `insmod` and `modprobe`.

**Answer:**

A kernel module is a piece of code that can be loaded into or removed from the Linux kernel to provide additional functionality without rebuilding the entire kernel. Hardware device drivers are commonly provided as kernel modules.

Examples include modules for storage controllers, network adapters and USB devices.

### Common Commands

**1. `lsmod` — List loaded modules**

```bash
lsmod
```

Displays the kernel modules currently loaded in the system.

**2. `insmod` — Insert a module directly**

```bash
sudo insmod ./module_name.ko
```

Loads the specified module file. It does not automatically resolve and load its dependencies.

**3. `modprobe` — Load a module by name**

```bash
sudo modprobe module_name
```

Uses module dependency information to load the requested module and its required dependencies.

Remove a module using:

```bash
sudo modprobe -r module_name
```

### Difference between `insmod` and `modprobe`

| `insmod` | `modprobe` |
|---|---|
| Inserts a specified module file directly | Loads a module using its name and dependency information |
| Does not automatically resolve dependencies | Handles known module dependencies |
| Requires the module file path | Normally uses the module name |
| More manual | Preferred for normal module administration |

**Useful additional command:** `modinfo module_name` displays information about a module, such as its description, filename and supported aliases.

**Important:** A module must be compatible with the running kernel. Do not unload or replace a storage or network driver on a production system without understanding the impact and having an approved recovery path.

---

## Q10. Explain Advanced Linux File Permissions, including SUID, SGID, Sticky Bit, ACL and umask.

**Answer:**

Linux provides special permissions and Access Control Lists (ACLs) in addition to the basic read, write and execute permissions.

### 1. SUID — Set User ID

When SUID is set on an executable file, the program runs with the effective user ID of the file owner rather than simply the ID of the user who launched it.

Example: The `passwd` utility commonly uses SUID so a regular user can perform an authorized password change.

```bash
chmod u+s filename
chmod 4755 filename
```

### 2. SGID — Set Group ID

- On an executable file, SGID makes the program run with the effective group ID of the file's group.
- On a directory, newly created files and subdirectories normally inherit that directory's group ownership.

```bash
chmod g+s directory_name
chmod 2755 directory_name
```

### 3. Sticky Bit

The Sticky Bit is commonly applied to shared directories. It restricts users from deleting or renaming files they do not own; the file owner, directory owner or a privileged user can do so.

Example: `/tmp` commonly has the Sticky Bit enabled.

```bash
chmod +t directory_name
chmod 1777 directory_name
```

### 4. ACL — Access Control List

ACLs provide additional user- or group-specific permissions beyond the basic owner/group/others model.

View ACLs:

```bash
getfacl file.txt
```

Give `user1` read and write access:

```bash
setfacl -m u:user1:rw file.txt
```

### 5. umask

`umask` controls which permission bits are removed from the default permissions when new files and directories are created.

Check the current value:

```bash
umask
```

For example, with `umask 022`, the usual resulting permissions are:

- New files: `644` (`rw-r--r--`).
- New directories: `755` (`rwxr-xr-x`).

This is based on the common base modes of `666` for files and `777` for directories, with the umask removing selected permissions.

### Summary

| Feature | Purpose |
|---|---|
| SUID | Executable uses the file owner's effective user ID |
| SGID | Executable uses the file group's effective group ID; directories can pass on group ownership |
| Sticky Bit | Restricts deletion or renaming of other users' files in a shared directory |
| ACL | Adds specific permissions for individual users and groups |
| umask | Controls default permissions removed from new files and directories |

---

## Q11. What are the steps to install a Linux Operating System?

**Answer:**

Linux can be installed using a bootable USB, BMC Virtual Media, PXE/network boot, SAN boot or inside a virtual machine. The exact method depends on the server and environment.

### Standard Installation Using a Bootable USB

1. Download the required Linux ISO version supported by the server hardware.
2. Use a tool such as Rufus to create a bootable USB.
3. Connect the USB to the server and power it on.
4. Open the one-time Boot Menu (the key depends on the server model) and select the USB device.
5. Start the Linux installer and select the language, keyboard and installation preferences.
6. Configure network settings and the hostname if required.
7. Select the intended installation disk and configure the partitions or storage layout.
8. Select the required software and system options.
9. Create the user account and configure credentials.
10. Start the installation and wait for it to complete.
11. Reboot the server and remove or disconnect the installation media when appropriate.
12. Verify that Linux boots from the installed disk and that the expected devices and network interfaces are detected.

### Other Installation Methods

**1. BMC Virtual Media**

Mount the Linux ISO through the server's BMC remote console. The server detects it as virtual CD/DVD media, which can be selected as the boot device. This is useful when the server is remote or physical access is unavailable.

**2. PXE / Network Boot**

PXE stands for **Preboot Execution Environment**. It allows the server to start the Linux installer through its network interface instead of using a locally attached USB drive or optical disk. It is useful when multiple servers need to be installed through a centralized network deployment setup.

**PXE installation steps:**

1. Power on the server and open the Boot Menu.
2. Select **Network Boot / PXE Boot**.
3. The server sends a DHCP request to obtain network configuration and boot information.
4. The DHCP/PXE infrastructure provides the required network settings and boot-server details.
5. The server downloads the required boot files from the PXE server, commonly using TFTP.
6. The Linux installer starts.
7. Select the installation language and other required settings.
8. Select the intended installation disk and configure partitions.
9. Complete the remaining installation settings and start the installation.
10. After installation completes, reboot the server. If PXE is no longer required, remove it from the first boot position and verify that the server boots from the installed operating system.

**3. SAN Boot**

SAN Boot means booting the server's operating system from a **Boot LUN** provided by an external Storage Area Network, instead of from an internal server disk. The server accesses this LUN through its HBA and SAN connectivity.

**SAN boot installation steps:**

1. Create a dedicated Boot LUN on the storage array.
2. Create a host group for the server and add the server HBA WWPNs.
3. Map the Boot LUN to that host group.
4. Configure SAN zoning between the server HBA WWPN and the storage target-port WWPN.
5. Verify that the server can detect the mapped Boot LUN.
6. Open the HBA BIOS during server startup and configure the mapped Boot LUN as the primary boot device.
7. Mount the Linux installation ISO using a separate installation source, such as a bootable USB, BMC Virtual Media or PXE.
8. Start the Linux installer and select the **SAN Boot LUN** as the installation destination.
9. Complete the Linux installation and reboot the server.
10. Verify that the server boots successfully through the SAN path.

**SAN Boot path:**

```text
Server → HBA → SAN Switch → Storage Array → Boot LUN → Linux Operating System
```

**Important distinction:** PXE boot is used to obtain and start the network-based installer. SAN Boot identifies where the installed operating system resides and from where the server boots. In a SAN Boot installation, PXE may be used as the installation-media delivery method, while the SAN Boot LUN remains the installation destination and final boot device.

**4. Virtual Machine Installation**

Create a VM, allocate virtual CPU, memory, disk and network, attach the Linux ISO, then follow the installer.

**Important practical precaution:** Before selecting the installation target, confirm the disk identity and capacity. OS installation and partitioning can erase existing data. Perform installation only on a dedicated, approved test server or VM; do not select a protected system disk or the laptop's internal NVMe drive.

---

# PRIORITY 3 — SECONDARY

## Q1. What is the difference between a Soft Link and a Hard Link?

**Answer:**

A link in Linux provides another way to access a file.

### Soft Link (Symbolic Link)

A soft link is a separate file that points to the path of another file or directory.

Create a soft link:

```bash
ln -s original-file softlink-file
```

Important points:

- It has a different inode from the original file.
- It stores a reference to the original path.
- It can point to files or directories.
- It can cross filesystem boundaries.
- If the target is deleted or moved, the soft link may become broken.

### Hard Link

A hard link is another directory entry that refers to the same inode as the original file.

Create a hard link:

```bash
ln original-file hardlink-file
```

Important points:

- The original filename and hard link share the same inode.
- Both names refer to the same underlying file data.
- Deleting one filename does not remove the data while another hard link remains.
- It normally cannot be created across different filesystems.
- Creating hard links to directories is generally restricted.

### Difference

| Feature | Hard Link | Soft Link |
|---|---|---|
| Refers to | Same inode | Original file path |
| Inode number | Same as original | Different from target |
| Crosses filesystems | No | Yes |
| Links to directories | Generally restricted | Yes |
| If original filename is deleted | Other hard link still works | May become broken |

---

## Q2. What is Crontab? Explain its purpose.

**Answer:**

`cron` is a Linux service used to schedule commands or scripts to run automatically at specified times. A user's scheduled cron jobs are managed through `crontab`.

Important commands:

```bash
crontab -e    # Edit the current user's cron jobs
crontab -l    # List the current user's cron jobs
crontab -r    # Remove the current user's cron jobs
```

### Cron Syntax

A cron entry contains five time fields followed by the command:

```text
minute hour day-of-month month day-of-week command
```

Example:

```bash
0 2 * * * /home/user/backup.sh
```

This schedules `backup.sh` to run every day at 2:00 AM.

The `*` means every applicable value for that field. Crontab is useful for recurring tasks such as backups, cleanup scripts and scheduled checks.

---

## Q3. How do you transfer files between Linux and Windows?

**Answer:**

Files can be transferred between Linux and Windows using SCP, SFTP, WinSCP or SMB/CIFS.

### 1. SCP — Secure Copy

SCP securely copies files between systems over SSH.

Copy a local file from Linux to a remote system with SSH access:

```bash
scp file.txt username@192.168.1.100:/home/username/
```

Copy a file from the remote system to the local Linux system:

```bash
scp username@192.168.1.100:/home/username/file.txt .
```

Copy a directory recursively:

```bash
scp -r directory username@192.168.1.100:/home/username/
```

For transfers to or from Windows, the Windows system must have a compatible SSH/SCP service enabled, or another supported transfer method must be used.

### 2. SFTP — SSH File Transfer Protocol

SFTP transfers and manages files over an encrypted SSH connection.

Connect to a remote system:

```bash
sftp username@192.168.1.100
```

Common SFTP commands:

```text
put file.txt    # Upload a file
get file.txt    # Download a file
ls              # List remote files
pwd             # Show remote directory
exit            # Close the SFTP session
```

### 3. WinSCP

WinSCP is a Windows application that provides a graphical interface for transferring files between Windows and Linux. It supports protocols such as SFTP and SCP.

Basic procedure:

1. Open WinSCP on Windows.
2. Enter the Linux server IP address.
3. Select SFTP or SCP.
4. Enter the authorized username and authentication details.
5. Connect to the server.
6. Browse the local and remote folders and transfer files using drag and drop.

### 4. SMB/CIFS

SMB (Server Message Block) is a network file-sharing protocol. CIFS is an older dialect of SMB. It is commonly used to share files between Windows and Linux systems. Linux can access supported Windows shares using SMB/CIFS utilities and mounts.

**Important distinction:**

- SCP and SFTP use SSH for secure file transfer.
- WinSCP provides a Windows graphical interface for file transfer.
- SMB/CIFS provides network file sharing.
- PuTTY is mainly used for remote terminal access, not ordinary file transfer.

---

## Q4. Explain Linux Text Processing and Command Redirection using `grep`, `sed`, `awk`, pipes and redirection.

**Answer:**

Linux provides text-processing commands to search, filter, modify and extract information from files or command output. Redirection and pipes help control where command input and output are sent.

### 1. grep — Search Text

`grep` searches for a keyword or pattern in a file or command output.

```bash
grep "error" file.txt
grep -i "error" file.txt
grep -n "failed" file.txt
dmesg -T | grep -i "nvme"
```

- `-i` ignores case.
- `-n` displays matching line numbers.
- `-r` searches recursively.
- `-v` displays lines that do not match.

### 2. sed — Stream Editor

`sed` is used to search, replace, delete or modify text in a stream or file output.

Replace the first matching occurrence on each line in the output:

```bash
sed 's/old/new/' file.txt
```

Replace all matching occurrences on each line in the output:

```bash
sed 's/old/new/g' file.txt
```

To modify the original file, `-i` can be used:

```bash
sed -i 's/old/new/g' file.txt
```

When editing important configuration files or logs, keep a backup and verify the result. For evidence collection, preserve the original log and work on a copy.

### 3. awk — Extract and Process Fields

`awk` is a text-processing utility commonly used to process line-based data and extract selected fields. By default, it treats whitespace as the field separator.

Example — display the first field from each line:

```bash
awk '{print $1}' file.txt
```

Display the first and third fields:

```bash
awk '{print $1, $3}' file.txt
```

This is useful when extracting selected columns from command output or structured text.

### 4. Input and Output Redirection

Linux uses standard input (stdin), standard output (stdout) and standard error (stderr).

| Operator | Purpose | Example |
|---|---|---|
| `>` | Redirects output to a file; overwrites existing content | `ls > files.txt` |
| `>>` | Appends output to a file | `date >> files.txt` |
| `<` | Takes command input from a file | `command < input.txt` |
| `2>` | Redirects error output | `command 2> error.txt` |

### 5. Pipe (`|`)

A pipe sends the standard output of one command as the standard input of another command.

```bash
ps -ef | grep ssh
```

Here, the output of `ps -ef` is passed to `grep`, which searches for SSH-related processes.

### 6. tee Command

`tee` displays command output on the terminal and also writes it to a file.

```bash
ls -l | tee output.txt
```

These commands are useful when searching Linux logs and extracting information during server or storage troubleshooting.

---

## Q5. Explain the purpose of the `vi`/`vim` editor and other supplementary Linux commands.

**Answer:**

`vi` and `vim` are terminal-based text editors used to create and modify files in Linux. They are useful when editing configuration files or scripts directly from a terminal.

Open a file:

```bash
vi file.txt
```

### Important vi/vim Modes

1. **Command Mode:** The default mode, used for navigation and editor commands.
2. **Insert Mode:** Used to enter or modify text. Press `i` to enter this mode and `Esc` to return to Command Mode.
3. **Last-Line Mode:** Used to save, exit and execute editor commands. Enter it by typing `:` from Command Mode.

### Important vi/vim Commands

| Command | Purpose |
|---|---|
| `i` | Enter Insert Mode |
| `Esc` | Return to Command Mode |
| `:w` | Save the file |
| `:q` | Quit |
| `:wq` | Save and quit |
| `:q!` | Quit without saving |
| `dd` | Delete the current line |
| `u` | Undo the previous change |
| `/keyword` | Search for a keyword |
| `n` | Find the next search match |
| `:set nu` | Display line numbers |

### Other Supplementary Linux Commands

| Command | Purpose | Example |
|---|---|---|
| `tar` | Archive files and directories; can also create compressed archives | `tar -czvf backup.tar.gz directory/` |
| `tar` | Extract a gzip-compressed tar archive | `tar -xzvf backup.tar.gz` |
| `zip` | Compress files into a ZIP archive | `zip backup.zip file1 file2` |
| `unzip` | Extract a ZIP archive | `unzip backup.zip` |
| `wget` | Download a file from a URL | `wget https://example.com/file.iso` |
| `uptime` | Show how long the system has been running and the load averages | `uptime` |
| `date` | Display the system date and time | `date` |
| `uname -r` | Display the kernel release version | `uname -r` |
| `hostname` | Display the system hostname | `hostname` |
| `man` | Open the manual page for a command | `man ls` |
| `--help` | Display a command's help options | `ls --help` |
| `history` | Display previously executed shell commands | `history` |

For storage and server troubleshooting, `tail -f /var/log/messages` is also useful for continuously monitoring a log file as new messages are written.

---

# END OF LINUX PREPARATION DOCUMENT
