# SUBJECT 2 — LINUX AND NETWORKING
## Complete Interview Questions and Answers

---

# SECTION 1 — LINUX FUNDAMENTALS

## Q1. What is Linux? Explain Linux architecture.

**Answer:**

Linux is an open-source, Unix-like operating system based on the Linux kernel.

It acts as an interface between applications and computer hardware. It manages system resources such as CPU, memory, storage devices and connected hardware.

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

**Architecture representation:**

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

**What is the role of the Linux Kernel?**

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

### Single-User Operating System

A single-user operating system is designed primarily for one user to use the system at a time.

Example: Traditional single-user operating system environments.

### Multi-User Operating System

A multi-user operating system allows multiple users to access system resources, potentially simultaneously, with separate accounts and permissions.

Examples:
- Linux.
- Unix.
- Server operating systems.

**Difference:**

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

**Difference:**

| Desktop OS | Server OS |
|---|---|
| Focuses on personal computing | Focuses on providing network services |
| Used for browsing, office applications and multimedia | Used for web servers, databases and file sharing |
| Often includes desktop GUI | Often administered through CLI or remote management |
| Optimized for interactive user experience | Optimized for stability, availability and server workloads |

---

# SECTION 2 — LINUX OS INSTALLATION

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

**Steps:**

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

**Why is BMC Virtual Media useful?**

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

**SAN Boot path:**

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

## Q9. How do you install Linux inside a Virtual Machine?

**Answer:**

Linux can be installed inside a VM using platforms such as VMware Workstation or VirtualBox.

**Steps:**

1. Open VMware Workstation or VirtualBox.
2. Create a new Virtual Machine.
3. Provide a VM name.
4. Select the operating system type and version.
5. Allocate the required virtual CPU.
6. Allocate virtual memory.
7. Create or attach a virtual hard disk.
8. Configure the virtual network adapter.
9. Attach the Linux ISO image to the virtual CD/DVD drive.
10. Power on the VM.
11. The Linux installation screen appears.
12. Select installation language and other settings.
13. Configure the virtual disk partitions.
14. Configure user credentials and hostname.
15. Start installation.
16. After installation completes, reboot the VM.
17. Disconnect the ISO if necessary.
18. Verify that the Guest OS boots successfully.

---

# SECTION 3 — LINUX BOOTING PROCESS

## Q10. Explain the complete Linux Booting Process from Power ON to Login Prompt.

**Answer:**

The Linux booting process is the sequence of operations performed by the system from the moment the server is powered ON until the user receives a login prompt.

The major stages are:

### 1. BIOS/UEFI Initialization

When the server is powered ON, BIOS or UEFI firmware starts executing.

It initializes hardware and performs POST.

### 2. POST — Power-On Self-Test

POST checks whether important hardware components are functioning correctly.

Examples:

- CPU.
- RAM.
- Motherboard.
- Storage devices.
- Other connected hardware.

If a critical component fails, the system may report a POST error or fail to boot.

### 3. Boot Device Selection

BIOS or UEFI selects the configured boot device.

In legacy BIOS boot, the firmware loads the boot code from the MBR.

In UEFI boot, firmware loads a boot application from the EFI System Partition.

### 4. GRUB Bootloader

GRUB loads the available boot entries and displays the operating system selection menu when configured.

It selects the Linux kernel and associated boot files.

### 5. Kernel Initialization

The Linux kernel is loaded into memory.

It initializes CPU, memory, device drivers and other essential kernel components.

The kernel also uses an initial RAM filesystem/initramfs to access the real root filesystem.

### 6. Init/System Manager

After kernel initialization, the kernel starts the first userspace process, which has PID 1.

On modern RHEL and many Linux distributions, this process is systemd.

It starts the required system services and targets.

### 7. System Startup and Login

The system starts the services required for the configured operating mode.

Finally, the system displays a terminal or graphical login screen.

**Boot sequence:**

```text
Power ON
   |
BIOS / UEFI
   |
POST
   |
Boot Device Selection
   |
GRUB Bootloader
   |
Linux Kernel + initramfs
   |
Init / systemd (PID 1)
   |
Run Level / Systemd Target
   |
System Services
   |
Login Prompt
```

**Interview follow-up: What happens if the kernel fails to load?**

The system may fail during boot and display a kernel-related error, emergency shell or kernel panic.

We would investigate boot messages, kernel version, initramfs, bootloader configuration and relevant system logs.

---

## Q11. What is BIOS? What is UEFI? Explain their differences and POST.

**Answer:**

### BIOS

BIOS stands for Basic Input/Output System.

It is firmware that initializes hardware during the boot process and helps the system locate and load the bootloader.

It is traditionally stored in firmware memory on the motherboard.

### UEFI

UEFI stands for Unified Extensible Firmware Interface.

It is a modern firmware interface designed to replace legacy BIOS.

It supports features such as GPT booting, larger boot disks, secure boot and EFI boot applications.

### POST

POST stands for Power-On Self-Test.

It is performed during the early startup process to check important hardware components.

If a component fails, the system may generate a POST error code or diagnostic message.

### BIOS vs UEFI

| BIOS | UEFI |
|---|---|
| Traditional firmware interface | Modern firmware interface |
| Commonly uses MBR booting | Commonly uses GPT booting |
| Limited legacy boot capabilities | Supports modern boot features |
| Uses legacy boot code | Loads EFI applications |
| Limited preboot interface capabilities | Supports more advanced preboot capabilities |
| Does not provide UEFI Secure Boot | Supports Secure Boot |

**Important:**

UEFI and GPT are commonly used together, but GPT does not itself mean that every system must boot through UEFI. Firmware configuration and boot mode matter.

---

## Q12. What is MBR and GPT? Explain their differences.

**Answer:**

MBR stands for Master Boot Record.

GPT stands for GUID Partition Table.

Both are partitioning schemes used to define partitions on a storage device.

### MBR

MBR stores boot code and partition information in the first sector of the disk.

Traditionally, it supports:

- Up to four primary partition entries.
- Or three primary partitions and one extended partition containing logical partitions.
- Disk sizes up to approximately 2 TB with standard 512-byte logical sectors.

### GPT

GPT stands for GUID Partition Table.

It is the modern partitioning scheme used for larger storage devices.

It provides:

- Support for large-capacity disks.
- A large number of partitions, depending on the operating system.
- Primary and backup partition metadata.
- Unique partition identifiers.

**Difference:**

| MBR | GPT |
|---|---|
| Master Boot Record | GUID Partition Table |
| Traditional partitioning scheme | Modern partitioning scheme |
| Supports four primary entries | Supports many partitions |
| Extended/logical partition structure is possible | Does not use extended/logical partitions |
| Approximately 2 TB disk-size limitation with standard sectors | Supports much larger disks |
| Commonly paired with BIOS boot | Commonly paired with UEFI boot |

---

## Q13. What is GRUB? What are Kernel and Init/systemd? Explain their roles.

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

# SECTION 4 — FILESYSTEM HIERARCHY

## Q14. Explain the Linux Filesystem Hierarchy.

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
| `/usr` | User applications, libraries and utilities |
| `/var` | Variable data such as logs and spool files |
| `/dev` | Device files representing hardware and virtual devices |
| `/proc` | Virtual filesystem exposing process and kernel information |
| `/sys` | Virtual filesystem exposing kernel and device information |
| `/tmp` | Temporary files |
| `/mnt` | Commonly used as a temporary mount point |
| `/media` | Common mount location for removable media |

### Important configuration files

**1. `/etc/passwd`**

Contains user account information.

**2. `/etc/shadow`**

Stores password hash information and related password-aging data, with restricted access.

**3. `/etc/hostname`**

Stores the system hostname on systems using this configuration.

**4. `/etc/fstab`**

Contains filesystem mount configuration, commonly used for persistent mounts.

**5. `/etc/crontab`**

Contains system-wide scheduled task configuration.

**6. `/var/log`**

Contains system and application logs.

**7. `/proc/cpuinfo`**

Provides processor information.

**8. `/proc/meminfo`**

Provides memory information.

**Example:**

To view CPU information:

```bash
cat /proc/cpuinfo
```

To view memory information:

```bash
cat /proc/meminfo
```

---

# SECTION 5 — FILE AND DIRECTORY MANAGEMENT

## Q15. Explain the commonly used Linux file and directory commands.

**Answer:**

Linux provides several commands to create, view, copy, move and delete files and directories.

### File Commands

**1. Create a file**

```bash
touch file.txt
```

**2. Display file content**

```bash
cat file.txt
```

**3. Copy a file**

```bash
cp source.txt destination.txt
```

**4. Rename a file**

```bash
mv old.txt new.txt
```

**5. Delete a file**

```bash
rm file.txt
```

**6. List files**

```bash
ls
```

**Useful ls options:**

```bash
ls -l       # Long listing
ls -a       # Include hidden files
ls -lh      # Human-readable sizes
ls -R       # Recursive listing
ls -lt      # Sort by modification time
```

### Directory Commands

**1. Create a directory**

```bash
mkdir test
```

**2. Remove an empty directory**

```bash
rmdir test
```

**3. Remove a directory and its contents**

```bash
rm -r test
```

**4. Change directory**

```bash
cd /home/user
```

**5. Print current working directory**

```bash
pwd
```

**6. Copy a directory recursively**

```bash
cp -r source_dir destination_dir
```

**Important:**

Commands such as `rm -rf` are destructive. Always verify the path before executing them, especially when working on servers or storage systems.

---

## Q16. How do you view and edit files in Linux? Explain cat, head, tail and vi.

**Answer:**

### 1. cat

Used to display file content.

```bash
cat filename
```

To add content by replacing existing content:

```bash
cat > filename
```

To append content:

```bash
cat >> filename
```

Press `Ctrl + D` to finish the input.

### 2. head

Displays the first few lines of a file.

```bash
head filename
```

To display the first five lines:

```bash
head -n 5 filename
```

### 3. tail

Displays the last few lines of a file.

```bash
tail filename
```

To display the last 20 lines:

```bash
tail -n 20 filename
```

To continuously monitor a changing log file:

```bash
tail -f /var/log/messages
```

### 4. vi Editor

`vi` is a text editor used to create and modify files in Linux.

Open a file:

```bash
vi filename
```

Important commands:

| Operation | Command |
|---|---|
| Enter insert mode | `i` |
| Save changes | `:w` |
| Save and exit | `:wq` |
| Exit without saving | `:q!` |
| Delete current line | `dd` |
| Undo changes | `u` |
| Search for keyword | `/keyword` |
| Find next search match | `n` |
| Move to a line | `:number` |

**Example:**

```bash
vi /etc/hostname
```

This opens the hostname configuration file for editing, subject to the required permissions.

---

## Q17. What is Input/Output Redirection? Explain grep and find commands.

**Answer:**

### Input/Output Redirection

Redirection is used to direct command input or output to a file or another command.

**1. Output redirection `>`**

Writes command output to a file and overwrites existing content.

```bash
ls > files.txt
```

**2. Append redirection `>>`**

Appends output to an existing file.

```bash
date >> files.txt
```

**3. Pipe `|`**

Passes the output of one command as the input of another command.

Example:

```bash
ps -ef | grep ssh
```

This searches the process listing for SSH-related processes.

### grep

`grep` is used for pattern matching and searching text.

Examples:

```bash
grep "error" file.txt
```

Search for a word without considering case:

```bash
grep -i "error" file.txt
```

Display matching line numbers:

```bash
grep -n "error" file.txt
```

Search recursively:

```bash
grep -r "error" /var/log/
```

### find

`find` is used to locate files and directories based on name, type, size and other conditions.

Examples:

```bash
find /home -name "file.txt"
```

Find all `.log` files:

```bash
find /var/log -name "*.log"
```

Find directories:

```bash
find /home -type d
```

Find empty files:

```bash
find /tmp -type f -empty
```

**Difference between grep and find:**

- `grep` searches inside file content or command output.
- `find` searches for files and directories in the filesystem.

---

# SECTION 6 — FILE PERMISSIONS AND USER MANAGEMENT

## Q18. Explain Linux File Permissions. What are chmod, chown and chgrp?

**Answer:**

Linux provides file permissions to control who can read, modify or execute files and directories.

There are three main permissions:

| Permission | Symbol | Numeric Value |
|---|---|---:|
| Read | r | 4 |
| Write | w | 2 |
| Execute | x | 1 |

There are three categories of users:

1. Owner/User.
2. Group.
3. Others.

### Example: ls -l

```bash
-rwxr-xr--
```

The permission field can be understood as:

```text
Owner     Group     Others
rwx       r-x       r--
```

Meaning:

- Owner: Read, Write and Execute.
- Group: Read and Execute.
- Others: Read only.

### Numeric Permissions

Each permission is represented by a numeric value.

Examples:

- `7 = 4 + 2 + 1 = rwx`
- `6 = 4 + 2 = rw-`
- `5 = 4 + 1 = r-x`
- `4 = r--`

### chmod

`chmod` is used to change file permissions.

Examples:

```bash
chmod 755 file.sh
chmod 644 file.txt
chmod 777 file.sh
```

`755` means:

- Owner: rwx.
- Group: r-x.
- Others: r-x.

**Symbolic example:**

```bash
chmod u+x file.sh
```

Adds execute permission for the owner.

### chown

`chown` changes the owner of a file.

```bash
chown user1 file.txt
```

To change both owner and group:

```bash
chown user1:group1 file.txt
```

### chgrp

`chgrp` changes the group ownership of a file.

```bash
chgrp group1 file.txt
```

---

## Q19. Explain Linux User Management, Groups and Inodes.

**Answer:**

### User Management

Linux supports multiple user accounts.

Each user has an associated user ID (UID), username and permissions.

Important commands:

**1. Create a user**

```bash
useradd username
```

**2. Set or change a password**

```bash
passwd username
```

**3. Delete a user**

```bash
userdel username
```

To delete the user's home directory as well:

```bash
userdel -r username
```

**4. View current user**

```bash
whoami
```

**5. Switch user**

```bash
su - username
```

**6. Execute a command with elevated privileges**

```bash
sudo command
```

### Groups

Groups allow administrators to manage permissions for multiple users together.

Useful commands:

```bash
groupadd developers
groups username
id username
```

Add a user to an additional group:

```bash
usermod -aG developers username
```

### Root User vs Normal User

| Root User | Normal User |
|---|---|
| Has administrative privileges | Has limited privileges |
| Can manage system configuration | Access is controlled by permissions |
| Can create and delete users | Cannot normally manage other users |
| Can access protected resources | Access depends on assigned permissions |

### Inode

An inode is a filesystem data structure that stores metadata about a file.

It includes information such as:

- File type.
- Permissions.
- Owner UID.
- Group GID.
- File size.
- Timestamps.
- Data block references.

An inode does not normally store the filename. The directory entry maps a filename to its inode number.

To view inode information:

```bash
ls -i filename
```

To display inode information for files and directories:

```bash
ls -li
```

---

# SECTION 7 — SOFT LINK VS HARD LINK

## Q20. What is the difference between Soft Link and Hard Link?

**Answer:**

### Soft Link (Symbolic Link)

A soft link is a link that points to another file or directory through its pathname.

It is similar to a shortcut in Windows.

Command:

```bash
ln -s original.txt softlink.txt
```

Characteristics:

- Has a different inode from the original file.
- Points to the original file's path.
- Can link across filesystems.
- Can link to directories.
- If the original file is deleted or moved, the link may become broken.

### Hard Link

A hard link is another directory entry that points to the same inode as the original file.

Command:

```bash
ln original.txt hardlink.txt
```

Characteristics:

- Shares the same inode as the original file.
- Both names access the same underlying file data.
- Removing one filename does not remove the data while another hard link remains.
- Normally cannot cross filesystem boundaries.
- Creating hard links to directories is generally restricted.

**Difference:**

| Feature | Hard Link | Soft Link |
|---|---|---|
| Points to | Same inode/data | Pathname |
| Inode number | Same as original | Different |
| Cross-filesystem | No | Yes |
| Link to directory | Generally restricted | Supported |
| If original filename is removed | Other hard link still works | May become broken |
| Acts like | Another name for the same file | Shortcut/reference to a path |

---

# SECTION 8 — DISK AND PARTITION MANAGEMENT

## Q21. What is a Disk Partition? Explain Primary and Extended Partitions and the fdisk command.

**Answer:**

A partition is a logical division of a physical storage device.

We create partitions to divide a disk into separate storage areas.

Example:

A 500 GB disk may be divided into multiple partitions for operating system files, application data and other storage requirements.

### Primary Partition

A primary partition is a directly defined partition in an MBR partition table.

MBR traditionally supports a maximum of four primary partition entries.

### Extended Partition

An extended partition is a special MBR partition entry that can contain multiple logical partitions.

It is used when more than four partitions are required.

**Important:** GPT does not use the MBR primary/extended/logical partition structure.

### fdisk

`fdisk` is a command-line utility used to manage disk partitions.

List available disks and partition tables:

```bash
fdisk -l
```

Open a disk:

```bash
fdisk /dev/sdb
```

Important interactive commands:

| Command | Purpose |
|---|---|
| `m` | Display help |
| `p` | Display partition table |
| `n` | Create a partition |
| `d` | Delete a partition |
| `t` | Change partition type |
| `w` | Write changes and exit |
| `q` | Exit without saving |

**Example procedure:**

1. Identify the correct disk.
2. Run `fdisk /dev/sdb`.
3. Enter `n` to create a partition.
4. Select the partition type if prompted.
5. Provide partition number.
6. Select first sector.
7. Enter the partition size or last sector.
8. Use `p` to review the partition table.
9. Use `w` to save changes.

Verify the partitions:

```bash
lsblk
```

**Important practical precaution:**

Partition creation and deletion can destroy data if performed on the wrong disk. Always identify the disk and verify whether it contains existing data before making changes.

---

# SECTION 9 — FILESYSTEM MANAGEMENT

## Q22. What is a Filesystem? Explain different filesystem types.

**Answer:**

A filesystem is a method used by an operating system to organize, store and retrieve data on a storage device or partition.

After creating a partition, we generally create a filesystem on it before mounting and using it.

### Common Filesystems

| Filesystem | Description |
|---|---|
| ext3 | Linux journaling filesystem |
| ext4 | Common Linux filesystem with journaling |
| XFS | High-performance journaling filesystem commonly used on Linux servers |
| NTFS | Common Windows filesystem |
| FAT32 | Filesystem commonly used on removable storage |
| VMFS | VMware filesystem designed for storing virtual machine files on datastores |

**Example:**

On RHEL systems, XFS and ext4 are commonly encountered.

VMware ESXi uses VMFS datastores to store virtual machine files.

---

## Q23. How do you create a filesystem, mount a disk and check disk usage? Explain df vs du.

**Answer:**

### 1. Create a Filesystem

The `mkfs` command is used to create a filesystem on a partition.

Example: Create an ext4 filesystem:

```bash
mkfs.ext4 /dev/sdb1
```

Create an XFS filesystem:

```bash
mkfs.xfs /dev/sdb1
```

**Important:** Creating a filesystem is destructive to existing filesystem data on that target. Verify the device before executing the command.

### 2. Mount a Filesystem

Mounting means attaching a filesystem to a directory so users can access it.

First create a mount point:

```bash
mkdir /mnt/data
```

Mount the partition:

```bash
mount /dev/sdb1 /mnt/data
```

Verify the mount:

```bash
df -h
```

### 3. Unmount a Filesystem

To detach a filesystem:

```bash
umount /mnt/data
```

We should ensure that the filesystem is not in active use before unmounting it.

### 4. Persistent Mounting

To mount a filesystem automatically after reboot, configure `/etc/fstab`.

It is preferable to identify the filesystem using its UUID.

Find the UUID:

```bash
blkid
```

Example `/etc/fstab` entry:

```text
UUID=<filesystem-uuid> /mnt/data xfs defaults 0 0
```

Validate the configuration:

```bash
mount -a
```

Incorrect `/etc/fstab` configuration can cause boot problems, so validate it before rebooting.

### 5. Local and Remote Mounting

**Local Mounting:**

Mounting a filesystem from a locally attached disk.

Example:

```bash
mount /dev/sdb1 /mnt/data
```

**Remote Mounting:**

Mounting storage shared over a network.

Example using NFS:

```bash
mount -t nfs 192.168.1.100:/export/data /mnt/data
```

### 6. df vs du

**df — Disk Free**

Displays filesystem-level disk usage.

```bash
df -h
```

**du — Disk Usage**

Displays space used by files and directories.

```bash
du -sh /var/log
```

**Difference:**

| df | du |
|---|---|
| Reports filesystem usage | Reports file/directory usage |
| Displays total, used and available filesystem space | Displays space consumed by selected files/directories |
| Useful to check filesystem capacity | Useful to identify large directories |

---

# SECTION 10 — PROCESS AND MEMORY MANAGEMENT

## Q24. What is a Process? How do you list and monitor running processes in Linux?

**Answer:**

A process is an instance of a running program.

Whenever we start an application or execute a command, the operating system creates a process to execute it.

Each process has identifiers and resource usage information.

### Important Process Terms

**PID:** Process ID, a unique identifier assigned to a process.

**PPID:** Parent Process ID, which identifies the process that created another process.

### Foreground Process

A process that runs in the foreground occupies the current terminal session.

Example:

```bash
ping google.com
```

### Background Process

A process can be started in the background using `&`.

Example:

```bash
sleep 100 &
```

### Commands to List Processes

**1. ps**

Displays process information.

```bash
ps
```

**2. ps -ef**

Displays processes running across the system.

```bash
ps -ef
```

**3. ps aux**

Displays detailed process information, including CPU and memory usage.

```bash
ps aux
```

**4. top**

Displays live process information and resource utilization.

```bash
top
```

It helps monitor:

- CPU utilization.
- Memory utilization.
- Running processes.
- Process IDs.
- System load.

**5. Search for a particular process**

```bash
ps -ef | grep ssh
```

---

## Q25. What is the difference between kill, kill -9 and pkill?

**Answer:**

These commands are used to terminate running processes.

### 1. kill

The `kill` command sends a signal to a process identified by its PID.

```bash
kill 1234
```

By default, it sends SIGTERM (signal 15), which requests the process to terminate gracefully.

### 2. kill -9

```bash
kill -9 1234
```

It sends SIGKILL (signal 9).

The process is forcibly terminated by the kernel and cannot handle or ignore this signal.

It should generally be used only when normal termination does not work.

### 3. pkill

`pkill` terminates processes based on their names or other selection criteria.

Example:

```bash
pkill process_name
```

**Difference:**

| Command | Purpose |
|---|---|
| `kill PID` | Sends a signal to a process using its PID |
| `kill -9 PID` | Forcefully terminates a process |
| `pkill name` | Finds processes based on name and sends a signal |

**Interview follow-up: Why should we try normal kill before kill -9?**

Because SIGTERM allows the process to clean up, close files and release resources before terminating.

SIGKILL does not allow that cleanup.

---

## Q26. What is RAM and Swap Memory? Explain free and nice commands.

**Answer:**

### RAM

RAM stands for Random Access Memory.

It is the primary volatile memory used by the operating system and applications while they are running.

It provides faster access compared with disk-based storage.

### Swap Memory

Swap is disk-based space used by Linux as an extension of virtual memory.

When memory pressure increases, the kernel can move selected memory pages from RAM to swap.

Swap is much slower than physical RAM.

Linux can use either a swap partition or a swap file.

### Check Memory Usage

```bash
free -h
```

It displays:

- Total memory.
- Used memory.
- Available memory.
- Swap usage.

To inspect swap devices:

```bash
swapon --show
```

### Difference between RAM and Swap

| RAM | Swap |
|---|---|
| Physical memory | Disk-based virtual memory area |
| Faster | Much slower |
| Volatile | Stored on disk |
| Used for active processes | Used to manage memory pressure |

### nice

The `nice` command is used to start a process with a selected scheduling priority value.

Nice values normally range from:

- `-20`: Higher scheduling priority.
- `0`: Default value.
- `19`: Lower scheduling priority.

Example:

```bash
nice -n 10 command
```

A higher nice value generally means lower scheduling priority.

To change the priority of an existing process, use `renice`, subject to permissions.

---

# SECTION 11 — SERVICE AND RUN-LEVEL MANAGEMENT

## Q27. What is a Linux Service? Explain service management using systemctl.

**Answer:**

A Linux service is a background process or system component that provides functionality to the operating system or other applications.

Examples:

- SSH service.
- Network service.
- Web server service.
- Database service.

On modern Linux systems using systemd, we manage services using `systemctl`.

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

**6. Disable a service at boot**

```bash
systemctl disable sshd
```

**7. Check running services**

```bash
systemctl list-units --type=service --state=running
```

### Difference between start and enable

- `start` starts the service immediately.
- `enable` configures the service to start automatically during boot.

Similarly:

- `stop` stops the currently running service.
- `disable` prevents automatic startup during boot.

---

## Q28. What are Linux Run Levels? Explain the different run levels and systemd targets.

**Answer:**

Run levels traditionally represent different operating modes of a Linux system.

In SysV init-based systems, the common run levels are:

| Run Level | Meaning |
|---|---|
| 0 | Halt / Shutdown |
| 1 | Single-user / Rescue mode |
| 2 | Multi-user mode; exact meaning varies by distribution |
| 3 | Multi-user command-line mode |
| 4 | Usually unused or custom-defined |
| 5 | Multi-user graphical mode |
| 6 | Reboot |

### Systemd Targets

Modern Linux distributions such as RHEL use systemd targets instead of relying primarily on traditional run levels.

Common targets:

| Systemd Target | Purpose |
|---|---|
| `poweroff.target` | Shut down the system |
| `rescue.target` | Rescue mode |
| `multi-user.target` | Multi-user command-line mode |
| `graphical.target` | Multi-user graphical mode |
| `reboot.target` | Reboot the system |

### Useful Commands

Check the current default target:

```bash
systemctl get-default
```

Change the default to command-line mode:

```bash
systemctl set-default multi-user.target
```

Change the default to graphical mode:

```bash
systemctl set-default graphical.target
```

**Important:**

Traditional run-level meanings can vary between distributions. On modern RHEL systems, understand the corresponding systemd targets as well.

---

# SECTION 12 — PACKAGE MANAGEMENT

## Q29. What are RPM, YUM/DNF and APT? Explain package installation and management.

**Answer:**

Package managers are tools used to install, update, remove and manage software packages in Linux.

### 1. RPM

RPM stands for Red Hat Package Manager.

It is used to manage RPM-format packages, commonly in RHEL-based Linux distributions.

Examples:

Install a local RPM package:

```bash
rpm -ivh package.rpm
```

Upgrade a package:

```bash
rpm -Uvh package.rpm
```

Remove a package:

```bash
rpm -e package_name
```

List installed RPM packages:

```bash
rpm -qa
```

Check package information:

```bash
rpm -qi package_name
```

### 2. YUM and DNF

YUM stands for Yellowdog Updater, Modified.

It is used to manage packages from configured repositories and resolve dependencies.

DNF is the modern package manager used by current RHEL-family releases. YUM commands may remain available as a compatibility interface.

Examples:

Install:

```bash
dnf install package_name
```

Update:

```bash
dnf update package_name
```

Remove:

```bash
dnf remove package_name
```

List installed packages:

```bash
dnf list installed
```

YUM examples:

```bash
yum install package_name
yum update package_name
yum remove package_name
```

### 3. APT

APT stands for Advanced Package Tool.

It is commonly used in Debian-based distributions such as Ubuntu.

Install:

```bash
apt install package_name
```

Update package lists:

```bash
apt update
```

Upgrade installed packages:

```bash
apt upgrade
```

Remove:

```bash
apt remove package_name
```

### Difference

| RPM | YUM/DNF | APT |
|---|---|---|
| Low-level RPM package management | Repository-based package management | Repository-based package management |
| Common in RHEL family | Common in RHEL family | Common in Debian/Ubuntu |
| Can install a local package | Resolves dependencies through repositories | Resolves dependencies through repositories |

**Important interview point:**

RPM can install a local package, but dependency resolution is generally easier through DNF/YUM.

---

# SECTION 13 — LOGS AND TROUBLESHOOTING

## Q30. What are Linux Logs? Which logs do you collect during system crashes or hardware failures?

**Answer:**

Linux logs contain information about system activities, services, hardware events, errors and other operating system operations.

They are useful for troubleshooting system failures.

### Important Log Files

| Log File | Purpose |
|---|---|
| `/var/log/messages` | General system messages on systems configured with rsyslog |
| `/var/log/secure` | Authentication and security-related messages on RHEL-family systems |
| `/var/log/boot.log` | Boot-related messages, where configured |
| `/var/log/dmesg` | Kernel ring-buffer messages, if saved as a file |
| `/var/log/` | Directory containing multiple system and application logs |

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

# SECTION 14 — HARDWARE AND KERNEL MANAGEMENT

## Q31. Which Linux commands do you use to identify hardware information?

**Answer:**

Linux provides several commands to inspect hardware components.

### 1. lscpu

Displays CPU architecture and processor information.

```bash
lscpu
```

### 2. free

Displays memory utilization.

```bash
free -h
```

### 3. lsblk

Lists block devices and partitions.

```bash
lsblk
```

### 4. lsscsi

Displays SCSI devices and related information.

```bash
lsscsi
```

### 5. lspci

Lists PCI devices connected to the system.

```bash
lspci
```

For detailed PCI information:

```bash
lspci -vv
```

### 6. lsusb

Lists USB devices.

```bash
lsusb
```

### 7. dmidecode

Displays hardware information obtained from SMBIOS/DMI tables.

Examples:

```bash
dmidecode -t system
dmidecode -t bios
dmidecode -t processor
dmidecode -t memory
```

These commands may require elevated privileges.

**Practical example:**

If an NVMe drive is not detected by the operating system, I would first check:

```bash
lspci
lsblk
lsscsi
dmesg
```

These commands help identify whether the hardware is enumerated and whether the OS recognizes the storage device.

---

## Q32. What is a Kernel Module? Explain lsmod, insmod and modprobe.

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

To remove a module:

```bash
modprobe -r module_name
```

### Difference between insmod and modprobe

| insmod | modprobe |
|---|---|
| Directly inserts a module | Loads a module using module dependency information |
| Does not automatically resolve dependencies | Handles dependencies |
| Requires module file path | Usually uses module name |
| More manual | More convenient for normal administration |

**Example:**

If a required hardware driver is not loaded, we can inspect the loaded modules using `lsmod` and investigate whether the appropriate driver needs to be loaded.

---

# SECTION 15 — NETWORKING FUNDAMENTALS

## Q33. What is an IP Address and MAC Address? Explain IPv4, IPv6, Static IP, Dynamic IP and IP Classes.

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

It is a hardware-level address associated with a network interface.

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

## Q34. What is a Subnet Mask, Default Gateway, DNS and Port Number?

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

**Example:**

When we connect to a Linux server using SSH, we commonly connect to TCP port 22.

---

## Q35. What is DHCP? Explain how DHCP assigns an IP address.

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

**DORA flow:**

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

# SECTION 16 — NETWORK CONFIGURATION AND TROUBLESHOOTING

## Q36. How do you configure or change an IP address in Linux?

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

**Important:**

The actual connection name and interface name may differ. We must identify them before executing commands.

---

## Q37. How do you troubleshoot network connectivity using ping, traceroute and nslookup?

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

## Q38. What is SSH and Telnet? Explain remote access using PuTTY.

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

# SECTION 17 — ADDITIONAL LINUX COMMANDS

## Q39. Explain tar, zip, wget, uptime, date, uname, hostname and crontab.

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

**Cron syntax:**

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

These commands are useful when we need to understand command syntax and available options.

---

# PRACTICAL LINUX TROUBLESHOOTING SCENARIOS

## Q40. A Linux server is unable to detect a newly connected storage drive. How would you troubleshoot the issue?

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

# FINAL LINUX AND NETWORKING REVISION

## Important Command Reference

| Task | Linux Command |
|---|---|
| List files | `ls` |
| Create file | `touch` |
| Display file | `cat` |
| Copy file | `cp` |
| Move/rename file | `mv` |
| Delete file | `rm` |
| Create directory | `mkdir` |
| Change directory | `cd` |
| Current directory | `pwd` |
| File permissions | `chmod` |
| Change ownership | `chown` |
| User information | `id` |
| Current user | `whoami` |
| Disk devices | `lsblk` |
| Partition information | `fdisk -l` |
| Filesystem usage | `df -h` |
| Directory usage | `du -sh` |
| Mount filesystems | `mount` |
| Running processes | `ps -ef` |
| Live process monitoring | `top` |
| Terminate process | `kill` |
| Process by name | `pkill` |
| Memory information | `free -h` |
| Service status | `systemctl status` |
| Kernel messages | `dmesg` |
| System logs | `journalctl` |
| PCI devices | `lspci` |
| SCSI devices | `lsscsi` |
| Hardware information | `dmidecode` |
| Loaded modules | `lsmod` |
| Load module | `modprobe` |
| Network interface details | `ip addr` |
| Routing table | `ip route` |
| Connectivity | `ping` |
| Network path | `traceroute` |
| DNS lookup | `nslookup` |
| SSH connection | `ssh user@IP` |
| Download a file | `wget URL` |
| Kernel version | `uname -r` |
| Hostname | `hostname` |

## Important Differences for Interviews

| Topic | Key Difference |
|---|---|
| Linux vs Windows | Open-source Linux ecosystem vs proprietary Windows ecosystem |
| Desktop OS vs Server OS | Personal interactive computing vs network service delivery |
| BIOS vs UEFI | Legacy firmware interface vs modern firmware interface |
| MBR vs GPT | Traditional partition table vs modern GUID partition table |
| Hard Link vs Soft Link | Same inode vs pathname reference |
| chmod vs chown | Change permissions vs change ownership |
| kill vs kill -9 | Graceful termination request vs forced termination |
| RAM vs Swap | Physical memory vs disk-based virtual memory |
| df vs du | Filesystem usage vs directory/file usage |
| RPM vs YUM/DNF | Package-level tool vs repository/dependency manager |
| Service start vs enable | Start now vs start automatically during boot |
| insmod vs modprobe | Direct module insertion vs dependency-aware module loading |
| IP vs MAC | Logical network address vs link-layer hardware address |
| IPv4 vs IPv6 | 32-bit vs 128-bit address |
| Static vs Dynamic IP | Manually/reserved configuration vs DHCP assignment |
| SSH vs Telnet | Encrypted remote access vs unencrypted remote access |

---

# END OF LINUX AND NETWORKING PREPARATION DOCUMENT
