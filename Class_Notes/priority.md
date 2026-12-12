# INTERVIEW PRIORITY-GRADED CONCEPTS

## PRIORITY 1 — A+ (MUST PREPARE FIRST)

### 1. Storage
- RAID fundamentals
- RAID 0, RAID 1, RAID 5, RAID 6
- RAID 10 vs RAID 01
- RAID capacity calculation
- Striping, Mirroring and Parity
- RAID creation and management
- Hot Spare
- RAID degraded state and rebuild
- HDD vs SSD
- SSD architecture and SSD Controller
- NVMe architecture and working
- NVMe Admin Commands
- NVMe CLI Commands
- NVMe Firmware Version and Firmware Update
- DAS vs SAN vs NAS
- Block-Level vs File-Level Storage
- SATA vs SAS
- FC vs iSCSI
- LUN fundamentals and mapping
- Multipathing fundamentals

### 2. Servers
- Server Architecture
- Physical Server Components
- BIOS
- BIOS vs UEFI
- POST
- BMC
- Backplane and Connectivity
- Firmware Fundamentals
- Firmware Update Procedures
- CPLD

### 3. Python
- Python Data Types
- Lists, Tuples and Dictionaries
- List vs Tuple
- Dictionary Operations
- Functions
- Function Arguments
- *args
- Classes and Objects
- Inheritance
- Types of Inheritance
- Multiple Inheritance
- self, __init__ and super()
- Python Coding Problems
- Pytest Fundamentals
- Pytest Fixtures

### 4. Testing
- Regression Testing
- Retesting
- Sanity Testing
- Smoke Testing
- Regression vs Retesting
- Practical Release Testing Scenarios

### 5. Virtualization
- Virtualization Fundamentals
- Hypervisor
- Type 1 vs Type 2 Hypervisor
- Virtual Machine
- VM Creation
- Snapshot
- Template
- Template Deployment
- Virtual Switch (vSwitch)

### 6. Linux
- Linux Commands
- Linux OS Installation
- Linux Booting Process
- Process Management
- Disk and Partition Management
- Package Management
- Multipath Verification

---

## PRIORITY 2 — A (IMPORTANT)

### 1. Storage
- RAID 3 and RAID 4
- RAID 50 and RAID 60
- RAID 5 vs RAID 6
- RAID 10 vs RAID 01 Diagrams
- XOR Parity Calculation
- RAID Controller vs HBA
- Hardware RAID vs Software RAID
- mdadm Commands
- StorCLI Commands
- RAID Initialization
- RAID Copyback
- Local vs Global Hot Spare
- ORCE and ORLM
- RAID Consistency Check
- Patrol Read
- SAS Expanders
- SAS PHYs and Ports
- SAS WWN
- SCSI Architecture
- SCSI CDB and Commands
- NVMe Submission Queue and Completion Queue
- NVMe Admin vs I/O Queues
- NVMe Namespace Management
- NAND Cells, Pages, Blocks and Dies
- FTL
- Wear Leveling
- Garbage Collection
- Write Amplification
- Over-Provisioning
- TRIM and UNMAP
- ECC
- SMART
- SSD Endurance
- TBW and DWPD
- PLP and SPOR
- iSCSI Discovery and Session Establishment
- FC Architecture and Port Types
- WWN and WWPN
- SAN Zoning
- Soft vs Hard Zoning
- LUN Masking
- Host Groups
- Path Failover and Failback
- Snapshots
- Synchronous vs Asynchronous Replication
- Thin vs Thick Provisioning

### 2. Servers
- CPLD Architecture and Firmware
- IPMI and ipmitool Commands
- Redfish
- Dediprog
- Firmware Programming Procedures
- DIMM Types
- DDR Generations
- CPU Architecture
- Memory Architecture
- PSU Fundamentals
- PCIe Generations and Lanes
- Driver vs Firmware

### 3. Python
- Lambda Functions
- filter() and reduce()
- Generators
- Regular Expressions
- IP Address Validation
- Pytest Execution
- Pytest Test Selection
- Pytest Test Ordering
- MRO
- Class, Instance and Static Variables
- Python Memory Management
- Reference Counting
- Python Coding Exercises

### 4. Testing
- Bug Life Cycle
- Bug Reporting
- Bug Configuration
- Test Case Design
- Test Execution and Reporting
- Agile Methodology
- Scrum Planning

### 5. Virtualization
- Standard vs Distributed vSwitch
- Datastore
- VMFS
- vCenter
- ESXi Architecture
- ESXi Installation
- vMotion
- Storage vMotion
- HA
- FT
- DRS
- VM Clone
- Snapshot vs Backup
- Snapshot vs Clone
- Clone vs Template

### 6. Linux
- Filesystem Management
- File Permissions
- User Management
- Networking Fundamentals
- IP Address and Subnet Mask
- DNS
- Linux-to-Windows File Transfer
- Linux Storage Commands
- Package Managers

---

## PRIORITY 3 — B (SECONDARY)

### 1. Storage
- Detailed SATA Architecture and FIS
- SATA Protocol Layers
- SAS Architecture Layers and Primitives
- Detailed FC Layers
- FCoE
- NVMe over Fabrics
- RDMA
- Storage Array Architecture
- Active-Active vs Active-Passive
- Storage Pool Management
- Deduplication
- Compression
- Remote Copy
- Storage Scalability
- Detailed Iometer and FIO Configuration
- Advanced Storage Performance Analysis

### 2. Servers
- Vendor-Specific BMC Names
- Detailed BIOS Configuration
- CMOS and CMOS Battery
- Microprocessor vs Microcontroller
- PCI vs PCI-X
- Detailed CPU ALU and Control Unit
- Detailed Memory Hierarchy
- Rack, Tower and Blade Server Comparisons

### 3. Python
- Advanced Python Memory Management
- Additional Advanced Language Concepts
- Less Common Built-in Functions

### 4. Testing
- SDLC and STLC
- White Box, Black Box and Grey Box Testing
- Equivalence Partitioning
- Boundary Value Analysis
- Error Guessing
- RTM
- Entry and Exit Criteria
- Waterfall and V-Model
- Detailed Scrum Terminology
- Performance and Security Testing

### 5. Virtualization
- Virtual Machine File Extensions
- Detailed ESXi Architecture
- ESXi 7 vs ESXi 8
- Detailed Cluster Configuration
- Advanced HA Configuration
- Advanced FT Requirements
- Detailed VM Resource Management

### 6. Linux
- Detailed Filesystem Hierarchy
- Soft Link vs Hard Link
- Advanced File Permissions
- Service and Run-Level Management
- Logs and Troubleshooting
- Kernel Modules
- Additional Linux Commands

### 7. Git
- Git Repository
- Git Commands
- Git Push vs Pull
- Git Merge
- Basic Branching Workflow

### 8. Version Awareness
- Current Ubuntu Version
- Current RHEL Version
- ESXi Version Differences
- Platform-Specific Firmware Versions


==========================================================================================

# **PRIORITY 1 — A+ (MUST PREPARE FIRST)**

## **Complete Interview Questions and Answers**


# **1. STORAGE**

### **Q1. What is RAID? Why do we use RAID?**

RAID stands for **Redundant Array of Independent Disks**.

It combines multiple physical drives into a logical storage arrangement.

We use RAID to:

- Improve storage performance.
- Provide redundancy against supported drive failures.
- Combine storage capacity.
- Improve storage availability.

Different RAID levels provide different combinations of capacity, performance and fault tolerance.

### **Q2. Explain RAID 0, RAID 1, RAID 5 and RAID 6.**

**RAID 0 — Striping**

- Minimum 2 drives.
- Distributes data across multiple drives.
- Improves performance through parallel operations.
- Does not provide redundancy.
- Failure of any member drive causes loss of the RAID 0 data set.

**RAID 1 — Mirroring**

- Minimum 2 drives.
- Stores identical data on mirror drives.
- Provides redundancy.
- A two-drive mirror can tolerate one drive failure.

**RAID 5 — Striping with distributed parity**

- Minimum 3 drives.
- Distributes data and parity across drives.
- Can tolerate one drive failure.

**RAID 6 — Striping with dual distributed parity**

- Minimum 4 drives.
- Maintains two parity values per stripe.
- Can tolerate two drive failures.

### **Q3. What is the difference between RAID 0 and RAID 1?**

| RAID 0                                 | RAID 1                                                         |
| -------------------------------------- | -------------------------------------------------------------- |
| Uses striping                          | Uses mirroring                                                 |
| Minimum 2 drives                       | Minimum 2 drives                                               |
| No redundancy                          | Provides redundancy                                            |
| Uses combined drive capacity           | Uses approximately half the raw capacity with two equal drives |
| Higher performance through parallelism | Read/write performance depends on implementation               |

Example using two 1 TB drives:

- RAID 0: 2 TB usable capacity.
- RAID 1: 1 TB usable capacity.

### **Q4. How do you calculate RAID usable capacity?**

For equal-sized drives:

| RAID                      | Usable capacity                   |
| ------------------------- | --------------------------------- |
| RAID 0                    | N × drive capacity                |
| RAID 1 (two-drive mirror) | Capacity of one drive             |
| RAID 5                    | (N − 1) × smallest drive capacity |
| RAID 6                    | (N − 2) × smallest drive capacity |
| RAID 10                   | (N / 2) × smallest drive capacity |

Example: Four 1 TB drives in RAID 5:

\\[ (4-1)\times 1\text{ TB}=3\text{ TB} \\]

Four 1 TB drives in RAID 6:

\\[ (4-2)\times 1\text{ TB}=2\text{ TB} \\]

For RAID 10, four 1 TB drives provide approximately 2 TB usable capacity.

Actual host-visible capacity can be lower because of metadata, formatting and controller reservations.

### **Q5. Explain striping, mirroring and parity.**

**Striping:** Divides data into blocks and distributes them across multiple drives.

**Mirroring:** Writes identical data to two or more drives.

**Parity:** Stores calculated information that can be used to reconstruct missing data after a supported drive failure.

Examples:

- RAID 0 uses striping.
- RAID 1 uses mirroring.
- RAID 5 and RAID 6 use distributed parity.

### **Q6. What is XOR parity calculation?**

XOR is a logical operation commonly used to calculate RAID 5 parity.

| A | B | A XOR B |
| - | - | ------- |
| 0 | 0 | 0       |
| 0 | 1 | 1       |
| 1 | 0 | 1       |
| 1 | 1 | 0       |

Example:

```
Disk 1: 1010
Disk 2: 0110
--------------
Parity: 1100
```

If Disk 1 fails, its data can be reconstructed:

```
Parity: 1100
Disk 2: 0110
--------------
Disk 1: 1010
```

The controller uses the surviving data and parity to reconstruct the missing information.

### **Q7. How do you create and manage RAID?**

For hardware RAID, I would generally use the RAID controller's management utility, such as StorCLI for supported Broadcom/MegaRAID controllers.

First, identify the controller:

```
storcli /c0 show
```

Check physical drives:

```
storcli /c0/eall/sall show
```

Example: Create a RAID 5 virtual drive using three physical drives:

```
storcli /c0 add vd type=raid5 drives=252:0,252:1,252:2
```

Check virtual drives:

```
storcli /c0/vall show
```

Check physical drive status:

```
storcli /c0/eall/sall show
```

Before creating RAID, I verify the controller, enclosure IDs, slot IDs, drive compatibility and whether the drives contain required data.

The example IDs are illustrative. Actual values must come from the controller output. StorCLI syntax and supported operations depend on the controller and utility version.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.broadcom.com\&sz=32)

docs.broadcom.com+1



### **Q8. What is a Hot Spare?**

A Hot Spare is an unused compatible drive reserved to replace a failed RAID member automatically.

Working:

1. A RAID member drive fails.
2. The RAID controller detects the failure.
3. It selects an eligible hot spare.
4. Rebuild begins.
5. Missing data is reconstructed onto the spare.
6. After successful rebuild, RAID redundancy is restored.

**Local/Dedicated Hot Spare:** Reserved for a particular RAID group.

**Global Hot Spare:** Available to eligible RAID groups managed by the controller.

### **Q9. How do you configure a Hot Spare using StorCLI?**

First, identify the available drives:

```
storcli /c0/eall/sall show
```

Example: Add a global hot spare:

```
storcli /c0/e252/s4 add hotsparedrive
```

Example: Add a dedicated hot spare to drive group 0:

```
storcli /c0/e252/s4 add hotsparedrive dgs=0
```

Verify:

```
storcli /c0/eall/sall show
storcli /c0 show
```

Here:

- `c0` = controller 0.
- `e252` = example enclosure ID.
- `s4` = example slot 4.
- `dgs=0` = dedicate the spare to drive group 0.

The actual enclosure, slot and drive-group IDs must be obtained from the controller.

### **Q10. How do you identify whether a physical drive belongs to a RAID group?**

Using StorCLI:

```
storcli /c0/eall/sall show
```

Check the output fields:

- EID:Slt — Enclosure ID and slot.
- DID — Device ID.
- DG — Drive Group number.
- State — Physical drive state.
- Size — Drive capacity.

For example, a drive showing `DG=0` and `Onln` is an online member of drive group 0.

A drive marked `GHS` or `DHS` is a global or dedicated hot spare, not an ordinary active member drive.

For Linux software RAID:

```
cat /proc/mdstat
mdadm --detail /dev/md0
mdadm --examine /dev/sdX
```

`mdadm --detail` shows array membership, while `mdadm --examine` checks RAID metadata on an individual member device.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.broadcom.com\&sz=32)

docs.broadcom.com+1



### **Q11. What is the difference between RAID 10 and RAID 01?**

**RAID 10:**

- Creates mirrored pairs first.
- Stripes data across mirror pairs.
- Can tolerate multiple drive failures if at least one drive remains operational in each affected mirror pair.

**RAID 01:**

- Creates striped sets first.
- Mirrors one stripe set to another.
- A failure in one stripe set can cause the entire set to be treated as failed.

RAID 10 generally provides better multiple-drive failure tolerance than RAID 01.

### **Q12. What is the difference between RAID 5 and RAID 6?**

| RAID 5                      | RAID 6                                              |
| --------------------------- | --------------------------------------------------- |
| One parity block per stripe | Two parity blocks per stripe                        |
| Minimum 3 drives            | Minimum 4 drives                                    |
| Tolerates 1 drive failure   | Tolerates 2 drive failures                          |
| Higher usable capacity      | Lower usable capacity for the same number of drives |
| Lower parity overhead       | Higher parity overhead                              |

### **Q13. What is the difference between HDD and SSD?**

| HDD                            | SSD                                 |
| ------------------------------ | ----------------------------------- |
| Uses magnetic platters         | Uses NAND flash                     |
| Contains mechanical components | Has no moving mechanical components |
| Uses read/write heads          | Uses an SSD controller              |
| Higher random-access latency   | Lower random-access latency         |
| Generally lower cost per GB    | Generally higher cost per GB        |
| Mechanical wear can occur      | NAND has limited write endurance    |

### **Q14. Explain SSD architecture and the role of the SSD controller.**

An SSD mainly consists of:

**1. SSD Controller**

- Receives commands from the host.
- Manages NAND operations.
- Translates logical addresses into physical addresses.
- Performs wear leveling and garbage collection.
- Implements error correction and other device-management functions.

**2. NAND Flash**

- Provides persistent data storage.
- Organized into cells, pages, blocks and dies.

**3. DRAM Cache**

- Present in some SSD designs.
- Can store mapping information and assist internal operations.

Simplified architecture:

```
Host
  |
SATA / SAS / PCIe
  |
SSD Controller
  |
  +------ DRAM (if present)
  |
  +------ NAND Flash
```

Not every SSD has DRAM; DRAM-less SSDs also exist.

### **Q15. What is NVMe? Why was it introduced?**

NVMe stands for **Non-Volatile Memory Express**.

It is a storage protocol designed primarily for non-volatile memory devices connected through PCIe.

It was introduced to take advantage of flash-storage performance and parallelism more efficiently than older storage interfaces and command protocols.

Important features:

- PCIe connectivity.
- Multiple submission and completion queues.
- High queue depth.
- Parallel command processing.
- Efficient command processing.

### **Q16. Explain NVMe architecture and working.**

Simplified architecture:

```
Application
    |
Operating System
    |
NVMe Driver
    |
Host Memory
    |
Submission Queue
    |
NVMe Controller
    |
NAND Flash
    |
Completion Queue
    |
NVMe Driver
    |
Operating System
```

Working:

1. An application requests a read or write operation.
2. The operating system and NVMe driver prepare the command.
3. The driver places the command in a Submission Queue.
4. The host updates the queue's doorbell register.
5. The NVMe controller fetches and processes the command.
6. The controller performs the requested operation.
7. It places completion information in a Completion Queue.
8. The host driver processes the completion.

### **Q17. What is the difference between an NVMe controller and a namespace?**

**NVMe Controller:**

The controller manages communication between the host and the SSD's internal storage.

Example device node:

```
/dev/nvme0
```

**NVMe Namespace:**

A logical storage space made available by an NVMe controller.

Example device node:

```
/dev/nvme0n1
```

The namespace contains logical blocks that the host can access.

An NVMe controller may expose one or more namespaces, depending on its capabilities and configuration.

### **Q18. What are NVMe Admin Commands? Explain their uses.**

Admin commands manage and configure an NVMe controller.

| Admin Command           | Purpose                                                     |
| ----------------------- | ----------------------------------------------------------- |
| Identify                | Retrieves controller or namespace information               |
| Get Log Page            | Retrieves health, error and other supported log information |
| Get Features            | Reads supported feature settings                            |
| Set Features            | Changes supported feature settings                          |
| Abort                   | Requests cancellation of a command                          |
| Create I/O Queue        | Creates an I/O submission or completion queue               |
| Delete I/O Queue        | Deletes an I/O queue                                        |
| Firmware Image Download | Downloads a firmware image                                  |
| Firmware Commit         | Commits a downloaded firmware image                         |
| Namespace Management    | Creates or deletes supported namespaces                     |

These commands are used for controller identification, monitoring, configuration and management. Actual command availability depends on controller capabilities and the NVMe specification revision.

### **Q19. What are NVMe I/O Commands?**

I/O commands perform normal storage operations.

Examples:

- **Read:** Reads data from a namespace.
- **Write:** Writes data to a namespace.
- **Flush:** Requests that volatile write data be committed to non-volatile storage.
- **Write Zeroes:** Writes zeroes to logical blocks.
- **Compare:** Compares supplied data with stored data.
- **Dataset Management:** Handles logical block management, including deallocation operations where supported.

### **Q20. Which NVMe CLI commands are used to identify drives and check firmware?**

First check the installed utility version:

```
nvme version
```

List NVMe devices:

```
nvme list
```

Identify controller:

```
nvme id ctrl /dev/nvme0
```

Older `nvme-cli` 2.x syntax:

```
nvme id-ctrl /dev/nvme0
```

Identify namespace:

```
nvme id ns /dev/nvme0n1
```

Older syntax:

```
nvme id-ns /dev/nvme0n1
```

Check firmware revision using the Identify Controller output:

```
nvme id ctrl /dev/nvme0
```

The firmware revision is shown in the `fr` field.

Check health information:

```
nvme log smart /dev/nvme0
```

Older syntax:

```
nvme smart-log /dev/nvme0
```

**Important:** Current `nvme-cli` 3.x groups commands, while older 2.x commands commonly use hyphenated names. Both forms may be available depending on the installed version.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://nvme-cli.readthedocs.io\&sz=32)

nvme-cli 3.3+1



### **Q21. How do you update NVMe firmware?**

A typical `nvme-cli` 3.x workflow:

**Step 1 — Record the current firmware version**

```
nvme id ctrl /dev/nvme0
```

**Step 2 — Download the approved firmware image**

```
nvme fw download /dev/nvme0 --fw=/path/to/firmware.bin
```

**Step 3 — Commit the firmware**

```
nvme fw commit /dev/nvme0 --slot=1 --action=1
```

Here:

- `--slot=1` is an illustrative firmware slot. Check the supported slots first.
- `--action=1` means replace and activate the selected image at the next reset.

**Step 4 — Perform the required reset**

The Firmware Commit command does not automatically reset the device. The required activation/reset procedure depends on controller and platform support.

**Step 5 — Verify**

```
nvme id ctrl /dev/nvme0
nvme log smart /dev/nvme0
```

Verify the new firmware revision and device health.

Before an update, check the vendor firmware release notes, compatibility and recovery procedure. Never interrupt the update unless the vendor's procedure permits it.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://nvme-cli.readthedocs.io\&sz=32)

nvme-cli.readthedocs.io+1



### **Q22. What is the difference between DAS, SAN and NAS?**

**DAS — Direct Attached Storage**

- Directly connected to a server.
- Examples: internal SATA, SAS or NVMe drives and directly attached JBOD.

**SAN — Storage Area Network**

- Provides remote block-level storage.
- Connects servers to shared storage systems.
- Common technologies: Fibre Channel and iSCSI.

**NAS — Network Attached Storage**

- Provides file-level storage.
- Shares files and directories over an IP network.
- Common protocols: NFS and SMB/CIFS.

| DAS                   | SAN                    | NAS                 |
| --------------------- | ---------------------- | ------------------- |
| Direct attachment     | Storage network/fabric | IP network          |
| Usually host-specific | Shared block storage   | Shared file storage |
| SATA, SAS, NVMe       | FC, iSCSI, NVMe-oF     | NFS, SMB            |

### **Q23. What is the difference between block-level and file-level storage?**

**Block-Level Storage**

- Presents storage as addressable logical blocks.
- The host manages partitions and filesystems.
- Examples: internal SSDs and SAN LUNs.

**File-Level Storage**

- Presents files and directories through a filesystem-sharing protocol.
- The storage system manages the filesystem.
- Examples: NAS using NFS or SMB.

### **Q24. What is the difference between SATA and SAS?**

| SATA                                        | SAS                               |
| ------------------------------------------- | --------------------------------- |
| Serial Advanced Technology Attachment       | Serial Attached SCSI              |
| Uses ATA commands                           | Uses SCSI commands                |
| Common in client and cost-sensitive storage | Common in enterprise storage      |
| Generally single-port drive connectivity    | Supports dual-port devices        |
| Uses SATA host controllers                  | Uses SAS HBAs or RAID controllers |
| Simpler expansion architecture              | Supports SAS expanders            |

### **Q25. What is the difference between Fibre Channel and iSCSI?**

**Fibre Channel:**

- Dedicated storage-network technology.
- Uses FC HBAs and FC switches.
- Commonly carries SCSI through FCP.
- Uses WWNs and WWPNs for identification.

**iSCSI:**

- Transports SCSI commands over TCP/IP.
- Uses Ethernet networks.
- Uses initiator and target IQNs.
- Commonly uses TCP port 3260.

### **Q26. What is a LUN? How is it mapped to a host?**

LUN stands for **Logical Unit Number**.

It identifies a logical unit presented by a storage target. In everyday enterprise-storage terminology, the term LUN is also commonly used for the presented logical block-storage volume.

Typical mapping process:

1. Create or select a storage pool.
2. Create a volume.
3. Assign a LUN identifier.
4. Register the host.
5. Configure the host identity, such as WWPN or IQN.
6. Map the LUN to the host or host group.
7. Apply access controls.
8. Discover the LUN from the host.
9. Verify capacity and accessibility.

### **Q27. What is Multipathing?**

Multipathing provides multiple paths between a server and a storage device.

Benefits:

- Path redundancy.
- Failover.
- Failback.
- Load balancing, depending on the configured policy.

Example:

```
           Server
          /      \
      Path 1    Path 2
        |         |
     Switch 1  Switch 2
        |         |
       Storage Array
```

If Path 1 fails, I/O can continue through Path 2, provided the alternate path and multipath configuration are healthy.

Check Linux multipath devices:

```
multipath -ll
```

Check the multipath service:

```
systemctl status multipathd
```

# **2. SERVERS**

### **Q28. Explain the architecture and major components of a physical server.**

A physical server contains the following major components:

- Motherboard.
- CPU.
- RAM.
- Storage drives.
- PSU.
- Drive bays.
- Backplane.
- PCIe slots.
- Network adapters.
- BIOS/UEFI.
- BMC.
- CPLD, depending on platform design.

The motherboard provides electrical and communication connectivity.

The CPU executes instructions, RAM stores working data, storage retains persistent data, the PSU supplies power and the BMC provides independent hardware management.

### **Q29. What are the important physical server components and their functions?**

| Component   | Function                                                |
| ----------- | ------------------------------------------------------- |
| Motherboard | Connects and coordinates hardware                       |
| CPU         | Executes instructions                                   |
| RAM         | Stores currently used data and instructions             |
| Storage     | Stores persistent data                                  |
| PSU         | Converts AC input into regulated DC output              |
| Backplane   | Provides drive connectivity                             |
| Drive Bays  | Hold HDDs and SSDs                                      |
| PCIe Slots  | Accept expansion cards                                  |
| BMC         | Provides remote hardware management                     |
| BIOS/UEFI   | Initializes hardware and starts booting                 |
| CPLD        | Performs platform-specific programmable logic functions |

### **Q30. What is BIOS?**

BIOS stands for **Basic Input/Output System**.

It is motherboard firmware responsible for initializing system hardware and starting the boot process.

Its responsibilities include:

- Hardware initialization.
- POST execution.
- Detecting supported hardware.
- Applying hardware configuration.
- Selecting a boot device.
- Starting the bootloader.

### **Q31. What is the difference between BIOS and UEFI?**

| BIOS                                        | UEFI                                                |
| ------------------------------------------- | --------------------------------------------------- |
| Older firmware interface                    | Modern firmware interface                           |
| Commonly associated with legacy MBR booting | Commonly used with GPT and the EFI System Partition |
| More limited boot environment               | Supports richer boot applications                   |
| Legacy firmware interface                   | Extensible firmware interface                       |

UEFI loads boot applications, commonly from the EFI System Partition.

BIOS/UEFI are firmware interfaces. MBR/GPT are partitioning schemes; they are related to boot configuration but are not the same thing.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://uefi.org\&sz=32)

Unified Extensible Firmware Interface Forum+1



### **Q32. What is POST?**

POST stands for **Power-On Self-Test**.

It is the hardware initialization and checking process performed during system startup.

A simplified sequence:

1. Server receives power.
2. Platform power-on sequence begins.
3. CPU starts executing firmware instructions.
4. BIOS/UEFI initializes supported hardware.
5. POST checks are performed.
6. Firmware identifies boot devices.
7. The bootloader is started.
8. The operating system begins loading.

If critical hardware initialization fails, the server may stop during POST and display an error code or diagnostic message.

### **Q33. What is a BMC? Explain its responsibilities.**

BMC stands for **Baseboard Management Controller**.

It is a dedicated management controller embedded in the server motherboard.

It provides out-of-band management independently of the host OS.

Responsibilities include:

- Hardware health monitoring.
- Temperature monitoring.
- Fan speed monitoring.
- Voltage and PSU monitoring.
- System Event Log collection.
- Remote power operations.
- Remote console support, where available.
- Firmware management.

Examples of vendor management interfaces:

- Dell iDRAC.
- HPE iLO.
- Cisco CIMC.
- Lenovo XClarity Controller.

### **Q34. What is the difference between BIOS/UEFI and BMC?**

| BIOS/UEFI                                  | BMC                                    |
| ------------------------------------------ | -------------------------------------- |
| Initializes host hardware during startup   | Monitors and manages server hardware   |
| Participates in POST and booting           | Provides independent remote management |
| Runs as platform firmware on the host side | Uses a separate management processor   |
| Starts the OS boot process                 | Can operate when the OS is not running |

### **Q35. What is a backplane? Explain its connectivity.**

A backplane is a circuit board located behind the server drive bays.

It provides electrical and data connectivity to installed drives.

Simplified path:

```
Drive
  |
Drive Bay
  |
Backplane
  |
Storage Controller / SAS Expander
  |
Host Interface
  |
Server
```

The exact design depends on the server.

A backplane may support SATA, SAS or NVMe drives. For NVMe, the connection commonly uses PCIe lanes routed through a compatible backplane.

A backplane provides connectivity; it is not automatically a RAID controller.

### **Q36. What is firmware? How is it different from software and a device driver?**

**Firmware:**

Low-level code stored in non-volatile memory associated with a hardware component. It implements or controls device behavior.

**Software:**

Programs and applications used to perform computing tasks.

**Device Driver:**

Software that allows an operating system to communicate with and control hardware.

Example:

- SSD firmware manages internal SSD operations.
- The Linux NVMe driver communicates with the NVMe controller.
- An application requests storage access through the operating system.

### **Q37. What are the common methods for updating server firmware?**

Common methods include:

1. BMC web interface or vendor lifecycle controller.
2. Vendor firmware utility running inside the operating system.
3. Bootable firmware-update ISO or USB.
4. UEFI shell or supported firmware-update utility.
5. Redfish UpdateService API, where supported.
6. Hardware flash programmer for supported flash devices.

The method depends on the component, server model and manufacturer's procedure.

### **Q38. How do you perform a server firmware update?**

A controlled workflow:

1. Identify the server model and component.
2. Record the current firmware revision.
3. Obtain the correct vendor firmware image.
4. Verify platform and component compatibility.
5. Review release notes.
6. Check dependencies and required update order.
7. Record the initial hardware health.
8. Perform the update using the supported method.
9. Perform the required reboot or component reset.
10. Verify the new firmware revision.
11. Check health and event logs.
12. Perform functional testing.

Different components such as BIOS, BMC, CPLD, RAID controller and storage drives can require different update procedures and reset behavior.

### **Q39. What is CPLD?**

CPLD stands for **Complex Programmable Logic Device**.

It is a programmable logic device used for board-level control functions.

Depending on server design, it may participate in:

- Power sequencing.
- Reset control.
- Platform-level logic.
- Sensor-related control.
- Hardware signal management.

CPLD is not the same as BMC.

- BMC provides management and monitoring.
- CPLD performs platform-specific programmable logic functions.

The exact responsibilities and update/reset requirements depend on the motherboard design.

# **3. PYTHON**

### **Q40. What are the main Python data types?**

Common built-in Python data types include:

| Category | Data types                         |
| -------- | ---------------------------------- |
| Numeric  | `int`, `float`, `complex`          |
| Boolean  | `bool`                             |
| Sequence | `str`, `list`, `tuple`, `range`    |
| Mapping  | `dict`                             |
| Set      | `set`, `frozenset`                 |
| Binary   | `bytes`, `bytearray`, `memoryview` |
| None     | `NoneType`                         |

Example:

```
number = 10temperature = 45.5device = "nvme0"devices = ["nvme0", "nvme1"]versions = ("1.0", "2.0")drive = {"name": "nvme0", "status": "Healthy"}unique_ids = {1, 2, 3}
```

### **Q41. What is the difference between a List and a Tuple?**

| List                                   | Tuple                          |
| -------------------------------------- | ------------------------------ |
| Mutable                                | Immutable                      |
| Uses `[]`                              | Uses `()`                      |
| Items can be added, removed or changed | Items cannot be reassigned     |
| Suitable for changing collections      | Suitable for fixed collections |

Example:

```
devices = ["nvme0", "nvme1"]devices.append("nvme2")versions = ("1.0", "2.0")
```

Trying to modify an existing tuple item directly raises a `TypeError`.

### **Q42. What is a Dictionary in Python?**

A dictionary stores data as key-value pairs.

Example:

```
drive = {    "name": "nvme0",    "status": "Healthy",    "capacity": 1024}
```

Keys must be hashable, and dictionary keys are unique.

Dictionaries are useful for storing structured information such as drive details, firmware revisions and health status.

### **Q43. How do you perform Dictionary operations?**

**Access a value:**

```
print(drive["name"])
```

**Update an existing value:**

```
drive["status"] = "Critical"
```

**Add a new key-value pair:**

```
drive["firmware"] = "ABC12345"
```

**Update multiple values:**

```
drive.update({    "status": "Healthy",    "capacity": 2048})
```

**Remove a key:**

```
drive.pop("firmware")
```

**Check whether a key exists:**

```
if "status" in drive:    print(drive["status"])
```

**Iterate through dictionary items:**

```
for key, value in drive.items():    print(key, value)
```

### **Q44. What is a Python function?**

A function is a reusable block of code designed to perform a specific task.

Example:

```
def add(a, b):    return a + bresult = add(10, 20)print(result)
```

Functions help:

- Avoid code duplication.
- Organize code.
- Improve reusability.
- Make programs easier to maintain.

### **Q45. What are the different types of function arguments?**

Common argument types:

1. Positional arguments.
2. Keyword arguments.
3. Default arguments.
4. Variable-length positional arguments (`*args`).
5. Variable-length keyword arguments (`**kwargs`).

Example:

```
def device(name, status="Healthy"):    print(name, status)device("nvme0")device("nvme1", "Critical")device(name="nvme2", status="Healthy")
```

### **Q46. What is&#x20;**`*args`**? How do you pass multiple elements to a function?**

`*args` allows a function to accept a variable number of positional arguments.

Inside the function, the collected arguments are available as a tuple.

Example:

```
def show_devices(*args):    for device in args:        print(device)show_devices("nvme0", "nvme1", "nvme2")
```

Output:

```
nvme0
nvme1
nvme2
```

`**kwargs` is used to accept a variable number of keyword arguments, which are collected into a dictionary.

### **Q47. What is a Class and what is an Object?**

**Class:** A blueprint that defines attributes and methods.

**Object:** An instance created from a class.

Example:

```
class StorageDevice:    def __init__(self, name, capacity):        self.name = name        self.capacity = capacitydrive = StorageDevice("nvme0", 1024)print(drive.name)print(drive.capacity)
```

Here:

- `StorageDevice` is the class.
- `drive` is the object.
- `name` and `capacity` are instance attributes.

### **Q48. What is Inheritance? What are its types?**

Inheritance allows a child class to reuse attributes and methods from a parent class.

Common types:

1. Single inheritance.
2. Multiple inheritance.
3. Multilevel inheritance.
4. Hierarchical inheritance.
5. Hybrid inheritance.

**Single inheritance:**

One child class inherits from one parent class.

```
class Device:    def identify(self):        print("Storage device")class NVMe(Device):    def detect(self):        print("NVMe detected")drive = NVMe()drive.identify()drive.detect()
```

### **Q49. Explain Multiple Inheritance with an example.**

Multiple inheritance occurs when one child class inherits from more than one parent class.

Example:

```
class Firmware:    def update(self):        print("Firmware updated")class Health:    def check_health(self):        print("Drive health checked")class NVMe(Firmware, Health):    passdrive = NVMe()drive.update()drive.check_health()
```

The `NVMe` class inherits methods from both `Firmware` and `Health`.

Python uses Method Resolution Order (MRO) to determine which method is selected when multiple classes provide the same method name.

### **Q50. What are&#x20;**`self`**,&#x20;**`__init__`**&#x20;and&#x20;**`super()`**?**

**self**

- Refers to the current object instance.
- Used to access instance attributes and methods.

`__init__`

- An initializer method automatically called after an object is created.
- Commonly used to initialize object attributes.
- Strictly, `__new__` creates the object, while `__init__` initializes it.

`super()`

- Provides access to the next implementation in the Method Resolution Order.
- Commonly used to call a parent-class initializer or method.

Example:

```
class Device:    def __init__(self, name):        self.name = nameclass NVMe(Device):    def __init__(self, name, capacity):        super().__init__(name)        self.capacity = capacitydrive = NVMe("nvme0", 1024)print(drive.name)print(drive.capacity)
```

### **Q51. Write a Python program to find the largest and second-largest distinct numbers in a list.**

```
numbers = [10, 45, 20, 80, 60, 80]unique_numbers = list(set(numbers))unique_numbers.sort(reverse=True)if len(unique_numbers) >= 2:    print("Largest:", unique_numbers[0])    print("Second largest:", unique_numbers[1])else:    print("Second largest distinct number does not exist")
```

Output:

```
Largest: 80
Second largest: 60
```

### **Q52. Write a Python program to add two numbers using a function.**

```
def add_numbers(a, b):    return a + bresult = add_numbers(10, 20)print(result)
```

Output:

```
30
```

### **Q53. Write a Python program to reverse a string using a function.**

```
def reverse_string(value):    return value[::-1]text = "abc123"print(reverse_string(text))
```

Output:

```
321cba
```

### **Q54. What is Pytest? Explain its important features.**

Pytest is a Python testing framework used to create and execute automated tests.

Features:

- Simple test-writing syntax.
- Automatic test discovery.
- Assertion support.
- Fixtures.
- Parameterization.
- Markers.
- Test selection.
- Plugins and reporting support.

Example:

```
def test_addition():    assert 10 + 20 == 30
```

Execute:

```
pytest
```

By default, Pytest discovers files matching `test_*.py` or `*_test.py` and collects eligible test functions/classes according to its discovery rules.

### **Q55. What is a Pytest Fixture?**

A fixture provides reusable setup and cleanup functionality for tests.

It can prepare test resources before execution and clean them up afterward.

Example:

```
import pytest@pytest.fixturedef storage_device():    device = "nvme0"    print("Device setup")    yield device    print("Device cleanup")def test_device_detection(storage_device):    assert storage_device == "nvme0"
```

Here:

- The fixture prepares the device name.
- The test receives the fixture value.
- Code after `yield` performs cleanup.

Common fixture scopes:

| Scope      | Lifetime                    |
| ---------- | --------------------------- |
| `function` | Each test function; default |
| `class`    | Test class                  |
| `module`   | Test module                 |
| `package`  | Package                     |
| `session`  | Entire test session         |

The fixture scope determines how frequently the fixture is created and destroyed.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.python.org\&sz=32)

Python 3.15.3 documentation+3



# **4. TESTING**

### **Q56. What is Regression Testing?**

Regression Testing verifies that previously working functionality has not been broken by a new code change, defect fix or feature addition.

Example:

A developer modifies RAID configuration functionality.

I test the new RAID functionality and execute relevant existing RAID test cases to ensure that the change has not affected previously working operations.

Regression testing is performed after changes to software or its environment.

### **Q57. What is Retesting?**

Retesting verifies whether a specific previously reported defect has been fixed.

The tester executes the failed test case again after receiving the corrected build.

Example:

An NVMe firmware detection test failed.

The developer fixes the issue. I execute the same failed test case again to verify that firmware detection now works correctly.

### **Q58. What is the difference between Regression Testing and Retesting?**

| Regression Testing                      | Retesting                                     |
| --------------------------------------- | --------------------------------------------- |
| Checks for side effects of changes      | Verifies a particular defect fix              |
| Covers previously tested functionality  | Re-executes previously failed test cases      |
| Usually based on impact and risk        | Focuses on the corrected defect               |
| Helps identify newly introduced defects | Confirms whether the original defect is fixed |

### **Q59. What is Sanity Testing?**

Sanity Testing is a focused test performed after a limited change or defect fix to check whether the affected functionality behaves correctly.

Example:

A developer fixes an NVMe detection issue.

I perform focused tests around:

- NVMe controller detection.
- Namespace discovery.
- Firmware identification.
- Relevant storage operations.

The exact distinction between sanity and smoke testing can vary between organizations. I would explain the testing purpose and scope rather than rely only on the terminology.

### **Q60. What is Smoke Testing?**

Smoke Testing is a broad but shallow test performed on a new build to verify that the critical functionalities are working and the build is stable enough for further testing.

Example:

- Server boots successfully.
- Storage controller initializes.
- Drives are detected.
- Basic read/write operation works.

If smoke testing fails, detailed testing may be blocked until the build is stable.

### **Q61. What is the difference between Smoke Testing and Sanity Testing?**

| Smoke Testing                                  | Sanity Testing                                       |
| ---------------------------------------------- | ---------------------------------------------------- |
| Broad and shallow                              | Narrow and focused                                   |
| Checks critical build functionality            | Checks affected functionality after a limited change |
| Usually performed on a new build               | Usually performed after a focused change or fix      |
| Determines whether further testing can proceed | Checks whether the changed area behaves correctly    |

### **Q62. Explain this release-testing scenario.**

**Given:**

Release 1:

- Total test cases: 1,000.
- Passed: 800.
- Failed: 200.

Release 2:

- Developer adds four new functionalities.
- 100 new test cases are prepared.

**How would you plan testing?**

I would follow this process:

**1. Requirement and impact analysis**

- Understand the four new functionalities.
- Identify the components affected by the changes.
- Identify related existing test cases.

**2. Smoke Testing**

- Install the new build.
- Verify basic functionality.
- Confirm that critical services and storage functions work.

**3. New Functionality Testing**

- Execute the 100 new test cases.
- Verify positive and negative scenarios.

**4. Retesting**

- Check the defect status of the previous 200 failures.
- Re-execute the failed test cases for defects that have been fixed.
- Confirm that the fixes work.

**5. Regression Testing**

- Select previously passing test cases based on impact and risk.
- Include critical functionality and related existing test cases.
- Execute the complete regression suite if the release criteria require it.

**6. Reporting**

- Record passed, failed, blocked and not-executed cases.
- Investigate new failures.
- Attach logs and evidence.
- Evaluate release exit criteria.

The 200 earlier failures should not automatically be assumed fixed. Each defect must be checked individually.

The 800 earlier passing cases should not automatically be skipped. The regression scope depends on the changes and risk.

Smoke testing, retesting and regression testing have different purposes. Confirmation testing verifies a defect fix; regression testing checks for adverse effects of changes.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.istqb.org\&sz=32)

istqb.org



# **5. VIRTUALIZATION**

### **Q63. What is Virtualization?**

Virtualization is a technology that allows multiple Virtual Machines to run on a single physical server using a hypervisor.

Each VM gets virtualized resources such as:

- vCPU.
- Virtual memory.
- Virtual disk.
- Virtual NIC.
- Guest OS.

It improves hardware utilization and allows workloads to run in isolated virtual environments.

### **Q64. What is a Hypervisor? Explain Type 1 and Type 2.**

A hypervisor is the virtualization layer that creates and manages virtual machines.

**Type 1 Hypervisor**

- Runs directly on physical hardware.
- Commonly used in enterprise server environments.
- Example: VMware ESXi.

**Type 2 Hypervisor**

- Runs as an application on a host operating system.
- Commonly used for desktop virtualization and development.
- Examples: VMware Workstation and Oracle VirtualBox.

### **Q65. What is the difference between Type 1 and Type 2 Hypervisors?**

| Type 1                                    | Type 2                                 |
| ----------------------------------------- | -------------------------------------- |
| Runs directly on physical hardware        | Runs on top of a host OS               |
| Bare-metal hypervisor                     | Hosted hypervisor                      |
| Common in enterprise data centers         | Common in desktop environments         |
| Directly manages virtualization resources | Depends on host OS for hardware access |
| Example: ESXi                             | Example: Workstation                   |

### **Q66. What is a Virtual Machine? Explain its components.**

A Virtual Machine is a software-based computer running on a hypervisor.

Components:

- **Guest OS:** Operating system installed inside the VM.
- **vCPU:** Virtual processor resource allocated to the VM.
- **Virtual Memory:** RAM allocated to the VM.
- **Virtual Storage:** Virtual disks presented to the VM.
- **Virtual NIC:** Network adapter used by the VM.
- **Virtual Switch:** Software switch providing network connectivity.

Multiple VMs share the physical server resources through the hypervisor.

### **Q67. What are the steps to create a VM and install a Guest OS in VMware ESXi?**

1. Log in to the ESXi Host Client or vCenter.
2. Select Create/Register VM.
3. Enter the VM name.
4. Select the compatible guest OS type and version.
5. Select a datastore.
6. Configure vCPU.
7. Configure memory.
8. Create a virtual disk.
9. Configure the virtual NIC and port group.
10. Attach the guest OS ISO.
11. Power on the VM.
12. Open the VM console.
13. Install the operating system.
14. Verify that the guest OS boots successfully.

### **Q68. What is a VM Snapshot?**

A VM Snapshot captures the state of a virtual machine at a particular point in time.

Depending on the settings, it can capture:

- Virtual disk state.
- VM state information.
- Memory state, when selected.

Example:

Before installing a software update on a VM, I take a snapshot.

If the update causes a problem, I can revert to the earlier snapshot state.

A snapshot uses snapshot-related virtual disk files to track subsequent changes.

**Important:** A snapshot is not a backup. If the underlying datastore or base virtual disk is lost, the snapshot alone is not sufficient for recovery. Long-lived snapshots can also impact performance and storage management.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://knowledge.broadcom.com\&sz=32)

knowledge.broadcom.com+1



### **Q69. What is a VM Template?**

A VM Template is a prepared base image used to deploy multiple similar virtual machines.

It can contain:

- Guest OS.
- Standard configuration.
- Common software.
- Required settings.

Templates help maintain consistency and reduce repetitive VM installation work.

### **Q70. How do you deploy a VM from a Template?**

1. Log in to vCenter.
2. Locate the required VM template.
3. Select Deploy VM from Template.
4. Enter the new VM name.
5. Select the destination host or cluster.
6. Select a datastore.
7. Configure network and deployment settings.
8. Complete deployment.
9. Power on the new VM.
10. Verify the guest OS and networking.

### **Q71. What is a Virtual Switch?**

A Virtual Switch (vSwitch) is a software-based network switch provided by the hypervisor.

It connects:

- VMs to each other.
- VMs to the external physical network.
- Host networking interfaces to their configured networks.

A VM connects through its virtual NIC to a port group on the virtual switch.

A physical NIC uplink connects the virtual switch to the external network when required.

Simplified network path:

```
Guest OS
   |
Virtual NIC
   |
Port Group
   |
Virtual Switch
   |
Physical NIC Uplink
   |
Physical Network
```

# **6. LINUX**

### **Q72. What are the important Linux commands you know?**

| Command     | Purpose                                  |
| ----------- | ---------------------------------------- |
| `pwd`       | Display current directory                |
| `ls`        | List files and directories               |
| `cd`        | Change directory                         |
| `mkdir`     | Create directory                         |
| `touch`     | Create an empty file                     |
| `cat`       | Display file contents                    |
| `less`      | View file contents page by page          |
| `cp`        | Copy files                               |
| `mv`        | Move or rename files                     |
| `rm`        | Remove files                             |
| `grep`      | Search text                              |
| `find`      | Search files and directories             |
| `chmod`     | Change permissions                       |
| `chown`     | Change ownership                         |
| `ps -ef`    | Display processes                        |
| `top`       | Monitor processes                        |
| `kill`      | Send a signal to a process               |
| `lsblk`     | List block devices                       |
| `fdisk -l`  | Display partition information            |
| `blkid`     | Display block-device identifiers         |
| `df -h`     | Show filesystem space                    |
| `du -sh`    | Show directory space                     |
| `lspci`     | List PCI devices                         |
| `dmesg`     | Display kernel messages                  |
| `systemctl` | Manage system services                   |
| `ip addr`   | Display network interfaces and addresses |
| `ping`      | Test IP connectivity                     |

### **Q73. What are the steps to install a Linux operating system?**

1. Download the required Linux ISO.
2. Create bootable USB installation media or prepare BMC virtual media.
3. Connect the installation media to the server.
4. Power on the server.
5. Enter BIOS/UEFI boot selection.
6. Select the installation media.
7. Start the Linux installer.
8. Select language and keyboard.
9. Configure disk and partitions.
10. Configure network settings.
11. Set hostname and time zone.
12. Create the required user credentials.
13. Select required software packages.
14. Start installation.
15. Reboot after installation.
16. Verify successful OS boot.

The exact procedure depends on the distribution and installation method.

### **Q74. Explain the Linux booting process.**

A simplified Linux boot sequence:

**1. Power On**

The server receives power and begins platform startup.

**2. BIOS/UEFI and POST**

Firmware initializes and checks the hardware.

**3. Boot Device Selection**

BIOS or UEFI selects the configured boot device.

With UEFI, the firmware normally loads an EFI boot application from the EFI System Partition.

**4. GRUB2 Bootloader**

GRUB2 presents boot entries and loads the selected Linux kernel and initial RAM filesystem (initramfs).

**5. Kernel Initialization**

The Linux kernel initializes hardware, memory and kernel subsystems. It uses initramfs to access required early boot resources.

**6. Init Process**

The kernel starts the initial userspace process, normally `systemd` on modern RHEL and many other Linux distributions. It runs as PID 1.

**7. Systemd Targets and Services**

Systemd starts the services and units required for the selected target.

Examples:

- `multi-user.target`
- `graphical.target`

**8. Login**

The system reaches the configured login environment.

Simplified sequence:

```
Power On
   |
BIOS / UEFI
   |
POST
   |
Boot Device Selection
   |
GRUB2
   |
Kernel + initramfs
   |
systemd (PID 1)
   |
Systemd Targets
   |
Services
   |
Login
```

On modern RHEL systems, systemd targets replace the traditional runlevel model.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.redhat.com\&sz=32)

Red Hat Documentation+1



### **Q75. What is Process Management in Linux?**

A process is an instance of a running program.

Each process normally has:

- PID — Process ID.
- PPID — Parent Process ID.
- Execution state.
- Resource usage.

Important commands:

**List processes:**

```
ps -ef
```

**Monitor processes:**

```
top
```

**Find a process:**

```
pgrep -a process_name
```

**Stop a process gracefully:**

```
kill -TERM PID
```

**Force termination:**

```
kill -9 PID
```

`kill` sends SIGTERM by default. `kill -9` sends SIGKILL, which does not allow the process to perform its normal cleanup. I use SIGKILL only when graceful termination is unsuccessful.

### **Q76. How do you identify disks and manage partitions in Linux?**

**List block devices:**

```
lsblk
```

**List partition information:**

```
fdisk -l
```

**Check filesystem identifiers:**

```
blkid
```

**Show mounted filesystem space:**

```
df -h
```

**Check directory space:**

```
du -sh /path
```

These commands help identify drives, partitions, filesystems and storage capacity.

Before modifying partitions, I verify the correct disk and ensure that it does not contain required data.

### **Q77. How do you install packages in Linux? Which package manager do you prefer?**

The package manager depends on the Linux distribution.

**RHEL-family distributions use DNF:**

```
sudo dnf install package_name
sudo dnf remove package_name
sudo dnf update
sudo dnf list installed
```

**Ubuntu/Debian distributions use APT:**

```
sudo apt update
sudo apt install package_name
sudo apt remove package_name
sudo apt upgrade
```

I prefer using the package manager supported by the distribution.

For RHEL, I use DNF. For Ubuntu, I use APT.

### **Q78. How do you verify Multipathing in Linux?**

First check whether multipath devices are detected:

```
multipath -ll
```

Check the service:

```
systemctl status multipathd
```

Check block devices:

```
lsblk
```

The `multipath -ll` output shows:

- Multipath device.
- WWID.
- Path groups.
- Individual paths.
- Path states.
- Active or available paths.

If one path fails, I verify whether I/O continues through another healthy path. I also inspect relevant logs and check path recovery.


**End of Priority 1 — A+.**

========================================================================================
# **PRIORITY 2 — A (IMPORTANT)**

## **Complete Interview Questions and Answers**

# **1. STORAGE**

### **Q1. Explain RAID 3 and RAID 4.**

**RAID 3**

- Uses byte-level striping.
- Stores parity on a dedicated parity drive.
- Requires at least 3 drives.
- Can tolerate one drive failure.
- Suitable for certain large sequential workloads.
- The dedicated parity drive can become a bottleneck.

**RAID 4**

- Uses block-level striping.
- Stores parity on a dedicated parity drive.
- Requires at least 3 drives.
- Can tolerate one drive failure.
- Supports independent block reads, but dedicated parity can become a write bottleneck.

**Main difference:** RAID 3 distributes data at byte level, while RAID 4 distributes data at block level. Both use dedicated parity.

### **Q2. Explain RAID 50 and RAID 60.**

**RAID 50 = RAID 5 + RAID 0**

- Combines multiple RAID 5 groups using striping.
- Minimum 6 drives for two three-drive RAID 5 groups.
- Each RAID 5 group can tolerate one drive failure.
- Can tolerate multiple failures if they occur in different RAID 5 groups, provided no group loses more than one drive.

Example:

```
              RAID 50
             /       \
       RAID 5         RAID 5
      /  |  \       /  |  \
     D1  D2  D3    D4  D5  D6
```

For six 1 TB drives arranged into two three-drive RAID 5 groups:

\\[ 2 \times (3-1) \times 1 = 4\text{ TB} \\]

**RAID 60 = RAID 6 + RAID 0**

- Combines multiple RAID 6 groups using striping.
- Minimum 8 drives for two four-drive RAID 6 groups.
- Each RAID 6 group can tolerate two drive failures.
- Can tolerate up to two failures in each group, provided no group exceeds its tolerance.

Example:

```
              RAID 60
             /       \
       RAID 6         RAID 6
      / | | \       / | | \
     D1 D2 D3 D4   D5 D6 D7 D8
```

For eight 1 TB drives:

\\[ 2 \times (4-2) \times 1 = 4\text{ TB} \\]

### **Q3. Explain RAID 5 vs RAID 6 in more detail.**

Both use block-level striping and distributed parity.

**RAID 5:**

- Stores one parity value per stripe.
- Minimum three drives.
- One-drive fault tolerance.
- Usable capacity is approximately `(N - 1) × smallest drive capacity`.

**RAID 6:**

- Stores two independent parity values per stripe.
- Minimum four drives.
- Two-drive fault tolerance.
- Usable capacity is approximately `(N - 2) × smallest drive capacity`.

RAID 6 needs more parity calculations and has greater parity overhead. RAID 5 provides more usable capacity for the same drive count, but less protection.

### **Q4. Draw and explain RAID 10 and RAID 01.**

**RAID 10 — Mirror first, then Stripe**

```
                 RAID 10
                    |
              RAID 0 Stripe
                /       \
          RAID 1         RAID 1
          Mirror         Mirror
          /   \          /   \
         D1   D2        D3   D4
```

- D1 and D2 contain mirrored data.
- D3 and D4 contain another mirrored data set.
- RAID 0 stripes across the mirror pairs.

**RAID 01 — Stripe first, then Mirror**

```
                 RAID 01
                    |
              RAID 1 Mirror
                /       \
           RAID 0       RAID 0
           Stripe       Stripe
           /   \        /   \
          D1   D2      D3   D4
```

- D1 and D2 form one stripe set.
- D3 and D4 form another stripe set.
- The two stripe sets are mirrored.

RAID 10 generally has better multiple-drive failure tolerance. For example, RAID 10 can tolerate two drive failures if they are in different mirror pairs.

### **Q5. What is the difference between a RAID Controller and an HBA?**

**RAID Controller:**

- Connects the server to storage drives.
- Creates RAID groups.
- Presents logical or virtual drives to the operating system.
- Manages parity, mirroring and rebuild operations.
- May provide cache and protected write-cache functionality.

**HBA — Host Bus Adapter:**

- Provides connectivity between the host and storage.
- Commonly exposes individual drives to the operating system.
- Usually does not create hardware RAID groups in its ordinary HBA mode.

| RAID Controller                 | HBA                                         |
| ------------------------------- | ------------------------------------------- |
| Manages RAID                    | Primarily provides connectivity             |
| Creates logical/virtual drives  | Commonly exposes individual drives          |
| Handles RAID rebuild and parity | RAID may be handled by software if required |

Some controllers support both RAID and HBA/JBOD modes. The actual behavior depends on the controller.

### **Q6. What is the difference between Hardware RAID and Software RAID?**

**Hardware RAID:**

- Managed by a dedicated RAID controller.
- The controller performs RAID operations.
- May use protected cache.
- The OS generally sees logical drives presented by the controller.

**Software RAID:**

- Managed by the operating system.
- Uses system resources.
- Linux commonly uses `mdadm` to manage MD RAID arrays.
- Does not require a dedicated RAID controller for the RAID implementation.

| Hardware RAID                      | Software RAID              |
| ---------------------------------- | -------------------------- |
| Dedicated RAID controller          | OS-based RAID              |
| Controller manages RAID operations | OS manages RAID operations |
| Controller-specific tools          | Tools such as `mdadm`      |
| May provide protected cache        | Uses host resources        |

### **Q7. What is mdadm? Which commands do you use?**

`mdadm` is a Linux utility used to create, manage and monitor software RAID arrays.

**Check RAID status:**

```
cat /proc/mdstat
```

**Get detailed array information:**

```
mdadm --detail /dev/md0
```

**Examine RAID metadata on a device:**

```
mdadm --examine /dev/sdb1
```

**Create an example RAID 5 array:**

```
mdadm --create /dev/md0 \
--level=5 \
--raid-devices=3 \
/dev/sdb1 /dev/sdc1 /dev/sdd1
```

**Mark a failed member:**

```
mdadm --manage /dev/md0 --fail /dev/sdb1
```

**Remove a failed member:**

```
mdadm --manage /dev/md0 --remove /dev/sdb1
```

**Add a replacement member:**

```
mdadm --manage /dev/md0 --add /dev/sde1
```

**Monitor rebuild:**

```
watch cat /proc/mdstat
```

The replacement drive should have suitable capacity and compatibility. Creating an array and changing member states can destroy data; execute these commands only on dedicated test devices after verifying their identities. Red Hat documents these software RAID management operations and the rebuild workflow. [Red Hat: Managing RAID](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/managing_storage_devices/managing-raid_managing-storage-devices?utm_source=chatgpt.com).

### **Q8. What is StorCLI? Which commands are useful?**

StorCLI is a command-line utility used to manage supported Broadcom/MegaRAID storage controllers.

**Check controller information:**

```
storcli /c0 show
```

**Check all physical drives:**

```
storcli /c0/eall/sall show
```

**Check virtual drives:**

```
storcli /c0/vall show
```

**Check drive-group information:**

```
storcli /c0/dall show
```

**Check rebuild status:**

```
storcli /c0 show
```

**Check patrol-read status:**

```
storcli /c0 show patrolread
```

**Check consistency-check status:**

```
storcli /c0 show cc/ConsistencyCheck
```

**Check copyback status for a selected drive:**

```
storcli /c0/e25/s4 show copyback
```

The controller number, enclosure ID and slot number must be obtained from the actual system. Commands and supported properties vary by controller and StorCLI version. [Broadcom StorCLI reference](https://docs.broadcom.com/doc/pub-005681?utm_source=chatgpt.com#page=186).

### **Q9. What is RAID initialization?**

RAID initialization prepares a newly configured logical drive or RAID group for use.

Depending on the controller, it may establish RAID metadata, initialize parity and prepare the logical drive.

Common initialization types include:

**Fast Initialization:**

- A relatively quick operation.
- Initializes the necessary RAID metadata or selected areas.
- Does not necessarily perform a complete background parity initialization.

**Full Initialization:**

- Performs a more extensive initialization across the logical drive.
- Can take considerably longer.
- May overwrite existing data.

**Background Initialization:**

\- Runs in the background while the logical drive may be available, depending on the controller.

The exact terminology and behavior are controller-specific.

### **Q10. What is Copyback in RAID?**

Copyback is the process of copying data from a hot spare to a newly installed replacement drive after the spare has been used for rebuild.

Example:

1. A RAID member fails.
2. The controller selects a hot spare.
3. The controller rebuilds data onto the spare.
4. The failed physical drive is replaced.
5. Copyback transfers data from the spare to the replacement drive.
6. The hot spare becomes available again, subject to controller policy.

StorCLI provides commands such as:

```
storcli /c0/e25/s4 show copyback
```

```
storcli /c0 set copyback=on type=all
```

The exact source and target drive must be checked before starting a manual copyback. [Broadcom: Copyback commands](https://docs.broadcom.com/doc/12352476?utm_source=chatgpt.com#page=28).

### **Q11. What is the difference between Local and Global Hot Spare?**

**Local/Dedicated Hot Spare:**

- Assigned to a particular RAID group or selected drive groups.
- Used only by the eligible groups.

**Global Hot Spare:**

- Can be used by multiple eligible drive groups managed by the controller.
- Selection depends on controller policies and drive compatibility.

Local spares provide reserved capacity for specific groups, while global spares provide broader availability.

### **Q12. What are ORCE and ORLM?**

**ORCE — Online RAID Capacity Expansion**

ORCE allows a supported RAID group or logical drive to increase its usable capacity while remaining online.

Example:

- Add compatible drives to a supported RAID configuration.
- The controller expands the RAID capacity.
- The logical drive may then be expanded to use the additional capacity.

**ORLM — Online RAID Level Migration**

ORLM allows a supported RAID group to change from one RAID level to another while remaining online.

Example:

- Migrating a supported RAID 1 configuration to RAID 5.
- Adding drives may be necessary for the destination RAID level.

Both operations are controller-dependent. The source and destination RAID levels, drive count and migration rules must be supported by the specific RAID controller. Do not assume a universal StorCLI command for ORCE or ORLM.

### **Q13. What is a RAID Consistency Check?**

A consistency check verifies that the data and parity information in a redundant RAID group are consistent.

Typical process:

1. The controller reads data and parity from the RAID group.
2. It calculates expected parity.
3. It compares calculated and stored parity.
4. It identifies inconsistencies.
5. Depending on the operation and controller policy, it can correct eligible parity inconsistencies.

Example StorCLI status command:

```
storcli /c0 show cc/ConsistencyCheck
```

A consistency check can increase background I/O and affect performance. It is not a substitute for a backup or a complete data-integrity test. [Broadcom: Consistency Check commands](https://docs.broadcom.com/doc/12352476?utm_source=chatgpt.com#page=67).

### **Q14. What is Patrol Read?**

Patrol Read is a background RAID-controller operation that scans physical drives to detect potential media errors.

It helps identify:

- Unreadable sectors.
- Potential media problems.
- Drive errors that may affect future data access.

Example commands:

```
storcli /c0 show patrolread
```

```
storcli /c0 start patrolread
```

Patrol Read can help identify problems early, but it does not replace drive backups or application-level data validation. [Broadcom: Patrol Read commands](https://docs.broadcom.com/doc/pub-005681?utm_source=chatgpt.com#page=195).

### **Q15. What are SAS Expanders? Explain Edge and Fan-out Expanders.**

A SAS Expander is a component that allows multiple SAS devices and initiators to connect within a SAS domain.

It provides additional connectivity beyond the number of direct SAS PHY connections available from an HBA.

**Edge Expander:**

- Provides connectivity to end devices such as SAS drives.
- Connects drive slots through the SAS topology.

**Fan-out Expander:**

- Connects to other expanders, commonly edge expanders.
- Extends the SAS topology.
- Allows more devices to be connected through a supported multi-expander arrangement.

Simplified example:

```
Server HBA
    |
Fan-out Expander
    |
    +-------- Edge Expander 1
    |              |
    |          SAS Drives
    |
    +-------- Edge Expander 2
                   |
               SAS Drives
```

The number of expanders, PHYs and devices supported depends on the SAS generation and expander implementation.

### **Q16. What are SAS PHYs and Ports? Explain Narrow and Wide Ports.**

**PHY:**

A SAS PHY is a physical communication interface that provides transmit and receive signaling.

**SAS Port:**

A SAS port is formed using one or more PHYs.

**Narrow Port:**

\- Contains one PHY.

**Wide Port:**

- Combines multiple PHYs into one logical port.
- Provides higher aggregate bandwidth.

Example:

A four-PHY wide port can provide more aggregate bandwidth than a single-PHY port, assuming the same negotiated link speed.

### **Q17. What is SAS WWN?**

WWN stands for **World Wide Name**.

In SAS, the device or port is identified using a unique SAS address, commonly represented as a 64-bit identifier.

It helps identify:

- SAS devices.
- SAS ports.
- Initiators.
- Targets.

The SAS address helps the host and storage system distinguish devices in a storage topology.

### **Q18. Explain SCSI Architecture.**

SCSI stands for Small Computer System Interface.

It defines storage command architecture and the way an initiator communicates with storage targets.

Important components:

**Initiator:**

- Sends commands.
- Commonly a host HBA or software initiator.

**Target:**

- Receives and processes commands.
- Commonly a storage device or storage target.

**Logical Unit:**

\- Represents an addressable logical storage unit within the target.

**CDB:**

\- Contains the command and its parameters.

Simplified architecture:

```
Host Application
       |
Operating System
       |
SCSI Layer
       |
HBA / Initiator
       |
Storage Transport
       |
Target
       |
Logical Unit
       |
Storage Media
```

SCSI commands can be transported using technologies such as SAS and iSCSI.

### **Q19. What is a SCSI Command Descriptor Block (CDB)?**

A CDB is the command structure sent by an initiator to a SCSI target.

It contains:

- Operation code.
- Logical block address, where applicable.
- Transfer length, where applicable.
- Command-specific parameters.
- Control information.

Example:

A SCSI READ command CDB specifies which logical blocks must be read.

The target processes the command and returns the requested data or a command status.

### **Q20. Explain important SCSI commands.**

| Command           | Purpose                                                       |
| ----------------- | ------------------------------------------------------------- |
| INQUIRY           | Retrieves device information                                  |
| TEST UNIT READY   | Checks device readiness                                       |
| READ              | Reads data                                                    |
| WRITE             | Writes data                                                   |
| READ CAPACITY     | Retrieves storage capacity                                    |
| REQUEST SENSE     | Retrieves sense information after an error or check condition |
| SYNCHRONIZE CACHE | Requests cached data be synchronized to non-volatile media    |
| UNMAP             | Informs the device that logical blocks are no longer needed   |
| FORMAT UNIT       | Performs a supported format operation                         |
| START STOP UNIT   | Controls supported device start/stop operations               |

These commands are useful in device discovery, storage validation and troubleshooting.

### **Q21. What are NVMe Submission Queues and Completion Queues?**

**Submission Queue (SQ):**

- Located in host memory.
- The host places NVMe commands into it.
- The controller fetches and processes those commands.

**Completion Queue (CQ):**

- Located in host memory.
- The controller writes command-completion entries into it.
- The host driver reads these entries to determine the result.

The host updates queue doorbell registers to notify the controller about new commands and consumed completion entries.

### **Q22. What is the difference between NVMe Admin Queues and I/O Queues?**

**Admin Submission Queue and Admin Completion Queue:**

- Used for controller management.
- Used for identification, configuration and log-page operations.
- Used for creating and deleting I/O queues.

**I/O Submission Queue and I/O Completion Queue:**

- Used for normal data operations.
- Used for read, write and flush commands.

Admin commands manage the controller; I/O commands access data.

### **Q23. What is NVMe Namespace Management?**

Namespace management allows supported NVMe controllers to create and delete logical storage spaces.

A namespace has an identifier called NSID.

Important operations:

**Create Namespace:** Creates a logical storage space.

**Attach Namespace:** Makes an existing namespace accessible through a selected controller.

**Detach Namespace:** Removes its attachment from the selected controller.

Important distinction: creating a namespace does not automatically attach it to a controller.

Example Linux commands using `nvme-cli` syntax:

List namespaces:

```
nvme list-ns /dev/nvme0
```

Create a namespace:

```
nvme create-ns /dev/nvme0 \
--nsze=1000000 \
--ncap=1000000 \
--flbas=0
```

Attach it to a controller:

```
nvme attach-ns /dev/nvme0 \
--namespace-id=1 \
--controllers=0
```

Detach it:

```
nvme detach-ns /dev/nvme0 \
--namespace-id=1 \
--controllers=0
```

Delete a namespace:

```
nvme delete-ns /dev/nvme0 --namespace-id=1
```

These are illustrative command examples. The namespace ID, controller ID, capacity, LBA format and controller support must be checked before execution. Namespace creation/deletion can alter the device's storage layout. The NVMe specification defines Namespace Management and Namespace Attachment as separate commands. [NVMe Base Specification 2.3](https://nvmexpress.org/wp-content/uploads/NVM-Express-Base-Specification-Revision-2.3-2025.08.01-Ratified.pdf?utm_source=chatgpt.com#page=413).

### **Q24. Explain NAND Cells, Pages, Blocks and Dies.**

NAND flash has a hierarchical structure:

```
NAND Package
     |
    Die
     |
    Plane
     |
    Block
     |
    Page
     |
    Cells
```

**Cell:** Stores one or more bits.

**Page:** Contains multiple cells. It is the normal unit for NAND read and program operations.

**Block:** Contains multiple pages. It is the minimum erase unit.

**Plane:** A subdivision of a NAND die containing blocks.

**Die:** A memory unit containing multiple planes.

Important operational rule:

- Reads generally occur at page granularity.
- Programs/writes generally occur at page granularity.
- Erases occur at block granularity.

### **Q25. What is FTL?**

FTL stands for **Flash Translation Layer**.

It is part of the SSD controller firmware.

It maps host logical block addresses to physical NAND locations.

Responsibilities include:

- Logical-to-physical mapping.
- Wear leveling.
- Garbage collection.
- Bad block management.
- Metadata management.

The host uses LBA addresses and does not need to know the physical NAND location.

### **Q26. What is Wear Leveling?**

Wear leveling is an SSD technique that distributes program/erase operations across NAND blocks.

NAND cells have limited endurance.

If the same blocks are repeatedly written and erased, they may wear out earlier than other blocks.

The SSD controller distributes writes across available blocks to balance wear and improve endurance.

### **Q27. What is Garbage Collection?**

Garbage Collection reclaims NAND blocks containing invalid pages.

Working:

1. A block contains both valid and invalid pages.
2. The SSD controller identifies a block for reclamation.
3. Valid pages are copied to another available block.
4. The original block is erased.
5. The erased block becomes available for new writes.

Garbage collection is necessary because NAND erase operations happen at block level.

### **Q28. What is Write Amplification?**

Write Amplification occurs when the SSD writes more data internally to NAND than the host requested.

Formula:

\\[ WAF=\frac{\text{NAND bytes written}}{\text{Host bytes written}} \\]

Example:

- Host writes 100 GB.
- SSD writes 150 GB internally to NAND.

\\[ WAF=150/100=1.5 \\]

A higher WAF generally means more NAND wear and can affect endurance and sustained performance.

### **Q29. What is Over-Provisioning?**

Over-Provisioning is NAND capacity reserved internally by the SSD controller and not exposed as normal user-addressable capacity.

Example:

An SSD has 500 GB of physical NAND but exposes 450 GB to the host.

The remaining capacity can help with:

- Garbage collection.
- Wear leveling.
- Spare block management.
- Internal data movement.

It can improve sustained performance and endurance.

### **Q30. What are TRIM and UNMAP?**

TRIM and UNMAP inform the storage device that specified logical blocks are no longer required by the host.

They help the SSD identify invalid data.

Example:

When a file is deleted, the operating system may notify the SSD that the associated logical blocks are no longer in use.

The SSD can use this information during garbage collection.

The blocks are not necessarily erased immediately; the controller determines when to reclaim them.

### **Q31. What is ECC? Explain Correctable and Uncorrectable Errors.**

ECC stands for **Error Correction Code**.

It detects and corrects supported data errors.

NAND errors can occur because of:

- Cell wear.
- Data retention.
- Electrical interference.
- Other physical characteristics of flash memory.

**Correctable Error:**

\- ECC successfully corrects the corrupted data.

**Uncorrectable Error:**

- The error exceeds the correction capability.
- The SSD cannot recover the original data using the available ECC mechanisms.
- The host may receive an I/O error.

### **Q32. What is SMART? How do you check SSD health?**

SMART stands for **Self-Monitoring, Analysis and Reporting Technology**.

It provides device health and operational information.

Common information includes:

- Temperature.
- Power-on hours.
- Power cycles.
- Media errors.
- Total bytes written.
- Wear information.
- Critical warnings.

For NVMe:

```
nvme smart-log /dev/nvme0
```

For supported SATA/SAS drives:

```
smartctl -a /dev/sdX
```

For SATA/SAS behind a hardware RAID controller, access may require controller-specific options or management utilities.

### **Q33. What is SSD Endurance? What are P/E Cycles?**

SSD endurance is the amount of data that can be written over the SSD's specified lifetime under defined conditions.

P/E stands for **Program/Erase**.

A P/E cycle represents a NAND block being programmed and erased.

NAND cells have limited P/E endurance. Repeated program/erase operations gradually wear the cells.

Endurance depends on:

- NAND type and generation.
- Workload.
- Write amplification.
- Over-provisioning.
- Controller and firmware design.

### **Q34. What are TBW and DWPD?**

**TBW — Terabytes Written**

The total rated data-write amount for the SSD over its specified endurance period.

**DWPD — Drive Writes Per Day**

The number of times the full user capacity can be written per day during the specified rating period.

Formula:

\\[ TBW=Capacity\times DWPD\times Warranty\ Days \\]

Example: 1 TB SSD rated for 1 DWPD for five years:

\\[ 1\times1\times(5\times365)=1825\ TBW \\]

The actual manufacturer's rating and warranty conditions must be checked.

### **Q35. What are PLP and SPOR?**

**PLP — Power Loss Protection**

PLP protects against unexpected power loss.

Enterprise SSDs may use capacitors to provide enough stored energy for the controller to commit protected in-flight data and metadata to NAND after power input is lost.

**SPOR — Sudden Power-Off Recovery**

SPOR refers to the SSD firmware's recovery process after an unexpected power interruption.

After power is restored, the drive performs recovery operations to return to a consistent internal state.

**Difference:**

- PLP helps protect data during power loss.
- SPOR describes recovery behavior after sudden power-off.

### **Q36. Explain iSCSI Discovery.**

iSCSI discovery identifies storage targets available to an initiator.

A typical process:

1. Configure the host's iSCSI initiator.
2. Provide the target portal IP address.
3. Perform discovery.
4. Obtain the target IQN.
5. Select the required target.
6. Log in to the target.
7. Establish the iSCSI session.
8. Discover the mapped LUNs.

Linux command:

```
iscsiadm -m discovery -t sendtargets -p <TARGET_IP>
```

### **Q37. What is iSCSI Session Establishment?**

After discovery:

1. Initiator identifies the target IQN.
2. Initiator establishes a TCP connection.
3. Initiator sends an iSCSI login request.
4. Target validates the login and authentication configuration.
5. Login completes.
6. An iSCSI session is established.
7. The initiator can send SCSI commands.

Commonly, iSCSI uses TCP port 3260.

Check sessions:

```
iscsiadm -m session
```

Log in:

```
iscsiadm -m node -T <TARGET_IQN> -p <TARGET_IP> --login
```

Rescan:

```
iscsiadm -m session --rescan
```

Log out:

```
iscsiadm -m node -T <TARGET_IQN> -p <TARGET_IP> --logout
```

### **Q38. Explain Fibre Channel architecture and its important port types.**

Fibre Channel is a storage networking technology commonly used in enterprise SANs.

Typical architecture:

```
Server
  |
FC HBA
  |
FC Switch
  |
Fabric
  |
Storage Array
```

Common port types:

**N-Port — Node Port**

- End-device port, such as an HBA port or storage port.
- Connects to a fabric.

**F-Port — Fabric Port**

\- Switch port connecting an N-Port device to the fabric.

**E-Port — Expansion Port**

- Connects one FC switch to another switch.
- Used for Inter-Switch Links.

**G-Port — Generic Port**

\- A switch port that can become an F-Port or E-Port depending on the connection.

**NL-Port — Node Loop Port**

\- Used by an end device in a Fibre Channel Arbitrated Loop.

**FL-Port — Fabric Loop Port**

\- Connects a loop to a fabric.

**L-Port — Loop Port**

\- A port operating in a loop topology.

### **Q39. What is the difference between WWN and WWPN?**

**WWN — World Wide Name:**\
A unique identifier used in Fibre Channel networking.

**WWPN — World Wide Port Name:**\
Identifies a particular Fibre Channel port.

**WWNN — World Wide Node Name:**\
Identifies the node or device.

A server with a dual-port FC HBA can have two WWPNs, one for each physical FC port.

WWPNs are commonly used for SAN zoning and host registration.

### **Q40. What is SAN Zoning?**

Zoning controls which Fibre Channel devices can communicate through an FC fabric.

It logically divides the fabric into zones.

Example:

- Server HBA port 1 can communicate with Storage Array port 1.
- Server HBA port 2 can communicate with Storage Array port 2.

Zoning controls fabric-level visibility and communication.

### **Q41. What is the difference between Soft and Hard Zoning?**

**Soft Zoning:**

- Uses fabric name-service information to control device visibility.
- Typically uses WWPN-based zone membership.
- Controls which devices are presented through the fabric name service.
- By itself, it is not necessarily equivalent to hardware traffic enforcement.

**Hard Zoning:**

- Enforced by switch hardware.
- Restricts traffic based on zone membership.
- Can use switch-port or WWPN-based membership, depending on implementation.

The exact enforcement model depends on the FC switch vendor.

### **Q42. What is LUN Masking?**

LUN masking is a storage-array access-control mechanism.

It controls which hosts are allowed to discover and access particular LUNs.

Example:

If a storage LUN is mapped and masked to Server A, Server B should not be able to access it unless Server B is also authorized.

**Difference from zoning:**

- Zoning controls communication in the FC fabric.
- LUN masking controls the host's access to storage volumes at the storage-array level.

### **Q43. What is a Host Group?**

A Host Group is a logical collection of host identities configured on a storage array.

It can contain:

- FC WWPNs.
- iSCSI IQNs.
- Other supported host identifiers.

A LUN can be mapped to a host group instead of individually mapping it to every host.

The exact grouping behavior depends on the storage array.

### **Q44. What are Path Failover and Failback?**

**Path Failover:**

When an active storage path fails, the host redirects I/O through another healthy path.

**Path Failback:**

When the failed path becomes healthy again, the host can return to the preferred path according to the configured multipath policy.

Example:

```
Path 1 — Failed
Path 2 — Active
       |
I/O continues through Path 2
       |
Path 1 restored
       |
Path policy determines failback
```

Failover and failback should be validated by checking both path states and actual I/O continuity.

### **Q45. What is a Storage Snapshot?**

A storage snapshot captures a point-in-time representation of a volume or dataset.

It can be used for:

- Recovery from logical changes.
- Creating test copies.
- Short-term rollback.
- Data-protection workflows.

Arrays may implement snapshots using copy-on-write, redirect-on-write or other vendor-specific mechanisms.

A snapshot is not automatically an independent backup.

### **Q46. What is the difference between Synchronous and Asynchronous Replication?**

**Synchronous Replication:**

- Coordinates writes between primary and secondary systems before acknowledging them, according to the implementation.
- Provides very low or zero data loss for acknowledged writes under the supported failure model.
- Requires suitable network latency and bandwidth.
- Can increase write latency.

**Asynchronous Replication:**

- Acknowledges writes at the primary before the remote copy is fully updated.
- Replication occurs with a delay.
- Supports longer distances and higher network latency.
- Can lose writes that have not yet reached the secondary system if the primary fails.

| Synchronous                                  | Asynchronous                            |
| -------------------------------------------- | --------------------------------------- |
| Coordinated updates                          | Delayed remote updates                  |
| Very low/zero RPO under supported conditions | Non-zero RPO may occur                  |
| More sensitive to latency                    | More tolerant of distance               |
| Can increase write latency                   | May provide lower primary-write latency |

### **Q47. What is the difference between Thin and Thick Provisioning?**

**Thin Provisioning:**

- Presents a configured logical capacity.
- Physical capacity is consumed as data is written.
- Improves capacity utilization.
- Requires careful monitoring to prevent physical pool exhaustion.

**Thick Provisioning:**

- Reserves the physical capacity upfront.
- Provides more predictable allocation.
- Uses reserved capacity even before the volume is fully written.

| Thin                        | Thick                         |
| --------------------------- | ----------------------------- |
| Allocates as needed         | Reserves capacity upfront     |
| Better capacity utilization | Predictable reserved capacity |
| Must monitor overcommitment | Consumes capacity earlier     |

# **2. SERVERS**

### **Q48. What is CPLD? Explain its architecture and role.**

CPLD stands for **Complex Programmable Logic Device**.

It is a programmable logic device used for low-level hardware control on a server motherboard.

Depending on the platform design, it can manage:

- Power sequencing signals.
- Reset signals.
- Board-level control logic.
- Sensor-related control.
- Hardware interface signals.

It is different from a BMC:

- BMC is a dedicated management controller.
- CPLD implements programmable hardware logic functions.

A simplified logical relationship:

```
Motherboard
    |
    +---- CPU / Chipset
    |
    +---- BMC
    |
    +---- CPLD
             |
       Board-level control
       Reset / Power signals
       Other logic functions
```

The exact CPLD responsibilities depend on the motherboard design.

### **Q49. What is CPLD firmware?**

CPLD firmware is the programmable logic image that defines the CPLD's behavior.

It may be updated to:

- Fix platform-control defects.
- Correct reset behavior.
- Improve hardware compatibility.
- Address power-sequencing issues.
- Correct board-level logic behavior.

CPLD updates can affect platform startup and reset behavior, so the correct firmware and update process must be followed.

### **Q50. What is IPMI?**

IPMI stands for **Intelligent Platform Management Interface**.

It is a standardized interface for monitoring and managing server hardware through a BMC.

It supports operations such as:

- Chassis status.
- Power control.
- Sensor monitoring.
- System Event Log retrieval.
- BMC management.
- LAN configuration.

### **Q51. What is ipmitool? Explain commonly used commands.**

`ipmitool` is a command-line utility for interacting with IPMI-compatible management controllers.

**Check chassis status:**

```
ipmitool chassis status
```

**Check power status:**

```
ipmitool chassis power status
```

**Power on:**

```
ipmitool chassis power on
```

**Power off:**

```
ipmitool chassis power off
```

**Power cycle:**

```
ipmitool chassis power cycle
```

**Check sensors:**

```
ipmitool sensor list
```

**Check System Event Log:**

```
ipmitool sel list
```

**Check BMC information:**

```
ipmitool mc info
```

**Reset BMC:**

```
ipmitool mc reset cold
```

**Check BMC LAN configuration:**

```
ipmitool lan print 1
```

For remote out-of-band management:

```
ipmitool -I lanplus \
-H <BMC_IP> \
-U <USERNAME> \
-a chassis status
```

The `-a` option prompts for the password.

The LAN channel number is platform-dependent. Confirm it before changing BMC network settings. Commands such as power-off and power-cycle disrupt the host; use them only with authorization and a suitable maintenance plan. [Broadcom: IPMItool usage](https://knowledge.broadcom.com/external/article/295328/how-to-work-on-ipmi-and-ipmitool.html?utm_source=chatgpt.com).

### **Q52. What is Redfish?**

Redfish is a RESTful API standard for managing and monitoring servers and data-center hardware.

It uses HTTP-based communication and JSON-formatted data.

It can provide information and operations for:

- System information.
- Processor and memory inventory.
- Storage information.
- Hardware health.
- Power operations.
- BIOS settings.
- Firmware updates, where supported.

Redfish resources are commonly accessed through endpoints such as:

```
https://<BMC_IP>/redfish/v1/
```

### **Q53. What are the main HTTP methods used in Redfish?**

| Method | Purpose                                |
| ------ | -------------------------------------- |
| GET    | Retrieve resource information          |
| POST   | Create a resource or perform an action |
| PUT    | Replace a resource                     |
| PATCH  | Update selected resource properties    |
| DELETE | Delete a resource                      |

Example: Retrieve system information:

```
curl -k -u '<USERNAME>' \
https://<BMC_IP>/redfish/v1/Systems
```

Example: Update a supported property:

```
curl -k -u '<USERNAME>' \
-H 'Content-Type: application/json' \
-X PATCH \
-d '{"Property":"Value"}' \
https://<BMC_IP>/redfish/v1/Systems/<SYSTEM_ID>
```

Example: Perform a supported system reset action:

```
curl -k -u '<USERNAME>' \
-H 'Content-Type: application/json' \
-X POST \
-d '{"ResetType":"GracefulRestart"}' \
https://<BMC_IP>/redfish/v1/Systems/<SYSTEM_ID>/Actions/ComputerSystem.Reset
```

The actual resource path, property and supported action values must be obtained from the BMC's Redfish service.

`-k` bypasses TLS certificate verification; use trusted certificate verification in production. DMTF defines the HTTP behavior and Redfish data model. [DMTF Redfish specification](https://redfish.dmtf.org/schemas/DSP0266_1.1.html?utm_source=chatgpt.com).

### **Q54. What is DediProg?**

DediProg is a manufacturer of integrated-circuit programming tools, including SPI NOR flash programmers.

These tools can program supported SPI flash chips:

- In-circuit, when the board and connections support it.
- Offline, using a compatible chip socket or adapter.

A common use in server hardware is programming an accessible SPI flash device that stores BIOS/UEFI firmware or another platform firmware image.

**Important:** DediProg does not universally update every server component. Whether a BIOS, BMC or other firmware chip can be programmed depends on:

- Where the firmware is stored.
- Flash-chip type.
- Voltage.
- Programmer compatibility.
- Access to the chip and circuit.
- Board design and isolation requirements.

CPLDs often use a different programming interface, such as JTAG, and should not be assumed to be programmable through SPI. [DediProg SF100 SPI NOR programmer](https://dediprog.com/product/SF100?utm_source=chatgpt.com).

### **Q55. How do you perform firmware programming using a hardware SPI programmer?**

A typical SPI NOR programming workflow:

1. Identify the exact motherboard and flash chip.
2. Confirm the chip part number and voltage.
3. Obtain the correct firmware image.
4. Verify the image matches the target chip and platform.
5. Connect the supported programmer, clip or adapter.
6. Ensure the target board is in the required powered-off and isolated state.
7. Read and back up the original flash contents.
8. Verify the backup can be read.
9. Erase the target flash, if required.
10. Program the approved image.
11. Verify the programmed contents.
12. Disconnect the programmer safely.
13. Restore normal connections.
14. Power on the server.
15. Verify the firmware version and hardware operation.

An in-circuit SPI programmer can cause electrical contention or damage if the board is not isolated correctly. The chip-specific voltage, pinout and vendor procedure must be followed.

### **Q56. What are different DIMM types used in servers?**

DIMM stands for **Dual Inline Memory Module**.

Common server memory types include:

**UDIMM — Unbuffered DIMM**

- Does not include a register between memory controller and DRAM signals.
- Used in supported systems with simpler memory configurations.

**RDIMM — Registered DIMM**

- Uses a register to buffer command/address signals.
- Common in enterprise servers.
- Supports larger memory configurations depending on the platform.

**LRDIMM — Load-Reduced DIMM**

- Uses memory buffers to reduce the electrical load on the memory controller.
- Allows higher memory capacity configurations on supported platforms.

**ECC UDIMM/RDIMM/LRDIMM:**

- ECC provides error detection and correction capabilities.
- The supported ECC behavior depends on the memory architecture.

**NVDIMM:**

- Non-volatile DIMM.
- Combines memory-like access with non-volatile data retention capabilities in supported designs.

DIMM types cannot be mixed arbitrarily. The CPU and motherboard must support the chosen memory type.

### **Q57. What is ECC Memory?**

ECC stands for **Error-Correcting Code**.

ECC memory adds additional information that helps detect and correct memory errors.

It is used to improve data integrity and system reliability.

Depending on the ECC implementation:

- Some errors can be corrected automatically.
- Other errors can be detected and reported.
- Uncorrectable errors may cause system events or failures.

ECC memory is commonly used in enterprise servers.

### **Q58. Explain DDR3, DDR4 and DDR5.**

DDR stands for **Double Data Rate** memory.

Each generation improves memory bandwidth, capacity support and power efficiency.

| Feature                          | DDR3                   | DDR4                        | DDR5                                       |
| -------------------------------- | ---------------------- | --------------------------- | ------------------------------------------ |
| Representative initial data rate | 800 MT/s               | 1600 MT/s                   | 4800 MT/s                                  |
| Standard operating voltage       | 1.5 V                  | 1.2 V                       | 1.1 V                                      |
| Major improvement                | Earlier DDR generation | Higher speed and efficiency | Higher bandwidth and improved architecture |

These are representative generation-level values, not the complete supported speed ranges.

Important points:

- DDR3, DDR4 and DDR5 are physically and electrically different.
- They are not interchangeable.
- The CPU and motherboard must support the installed generation.
- Actual operating speed depends on CPU, DIMM and population configuration.

### **Q59. Explain CPU Architecture.**

The CPU is the main processing component of a server.

Important elements:

**Core:**\
A physical processing unit inside the CPU.

**Thread:**\
A hardware execution context supported by a core.

**ALU:**\
Performs arithmetic and logical operations.

**Control Unit:**\
Controls instruction execution and internal operations.

**Registers:**\
Small, fast storage locations used during instruction processing.

**Cache:**\
Stores frequently accessed data and instructions close to the CPU.

**Socket:**\
The physical and electrical processor interface on the motherboard.

**Memory Controller:**\
Manages communication between the CPU and system memory.

### **Q60. What is NUMA?**

NUMA stands for **Non-Uniform Memory Access**.

In a multi-socket server, memory is generally organized into NUMA nodes associated with processor sockets.

A CPU can generally access its local NUMA memory with lower latency than memory attached to another socket.

NUMA awareness is important because poor memory placement can increase memory-access latency and reduce workload performance.

### **Q61. Explain Server Memory Architecture.**

Server memory is connected to the CPU through memory channels and DIMM slots.

A simplified architecture:

```
CPU Socket 1
    |
Memory Controller
    |
    +---- Channel A ---- DIMM slots
    |
    +---- Channel B ---- DIMM slots
    |
    +---- Channel C ---- DIMM slots

CPU Socket 2
    |
Memory Controller
    |
    +---- Channel A ---- DIMM slots
    |
    +---- Channel B ---- DIMM slots
```

Important concepts:

- Memory channels provide parallel memory connectivity.
- DIMMs are installed in motherboard slots.
- Memory population affects bandwidth and supported capacity.
- In multi-socket systems, memory is associated with the corresponding CPU's memory controller.
- Correct slot population should follow the server manufacturer's guide.

### **Q62. What is a PSU? Explain AC and DC.**

PSU stands for **Power Supply Unit**.

It converts incoming AC power into regulated DC power required by server components.

**AC — Alternating Current:**

- The direction of current changes periodically.
- Supplied by the electrical power source.

**DC — Direct Current:**

- Flows in one direction.
- Used by server electronic components.

Power path:

```
AC Power Source
      |
      v
      PSU
      |
Regulated DC Power
      |
      v
Motherboard / CPU / Drives / Fans
```

Enterprise servers may use redundant PSUs. If one PSU fails, the other can continue supplying the required power if the redundancy configuration and load permit it.

### **Q63. What are PCIe generations and lanes?**

PCIe stands for **Peripheral Component Interconnect Express**.

It is a high-speed serial interface used to connect devices such as:

- NVMe SSDs.
- GPUs.
- Network cards.
- HBAs.
- RAID controllers.

Common generations:

| Generation | Transfer rate |
| ---------- | ------------- |
| Gen1       | 2.5 GT/s      |
| Gen2       | 5 GT/s        |
| Gen3       | 8 GT/s        |
| Gen4       | 16 GT/s       |
| Gen5       | 32 GT/s       |
| Gen6       | 64 GT/s       |

Approximate theoretical bandwidth per lane, per direction:

| Generation | Approximate bandwidth   |
| ---------- | ----------------------- |
| Gen1       | 250 MB/s                |
| Gen2       | 500 MB/s                |
| Gen3       | 985 MB/s                |
| Gen4       | 1.97 GB/s               |
| Gen5       | 3.94 GB/s               |
| Gen6       | Approximately 7.88 GB/s |

Actual usable application bandwidth is lower due to protocol overhead.

**PCIe lanes:**

- x1 = one lane.
- x4 = four lanes.
- x8 = eight lanes.
- x16 = sixteen lanes.

Example:

A PCIe Gen4 x4 SSD has approximately:

\\[ 1.97 \times 4 = 7.88\text{ GB/s per direction} \\]

The link operates at the maximum generation and lane width supported by all participating components, subject to platform configuration.

### **Q64. What is the difference between Firmware and a Device Driver?**

**Firmware:**

- Low-level code stored in a hardware component.
- Controls or implements device behavior.
- Example: SSD firmware.

**Device Driver:**

- Software used by the operating system to communicate with the hardware.
- Example: Linux NVMe driver.

Example:

The SSD firmware manages internal NAND operations. The Linux NVMe driver sends NVMe commands to the controller.

A firmware defect and a driver defect can produce similar symptoms, so troubleshooting should determine which layer is responsible.

# **3. PYTHON**

### **Q65. What is a Lambda Function?**

A lambda is a small anonymous function created using the `lambda` keyword.

It can contain a single expression.

Example:

```
square = lambda x: x * xprint(square(5))
```

Output:

```
25
```

Real-time example: Sort storage devices by capacity.

```
drives = [    ("nvme0", 1024),    ("nvme1", 512),    ("nvme2", 2048)]drives.sort(key=lambda x: x[1])print(drives)
```

Lambda is useful when a small function is needed temporarily. For more complex logic, a normal `def` function is preferable. [Python documentation: Lambda expressions](https://docs.python.org/3/tutorial/controlflow.html?utm_source=chatgpt.com).

### **Q66. What is&#x20;**`filter()`**?**

`filter()` selects elements from an iterable based on a condition.

Syntax:

```
filter(function, iterable)
```

Example:

```
devices = ["nvme0", "sata0", "nvme1", "sas0"]nvme_devices = list(    filter(lambda x: x.startswith("nvme"), devices))print(nvme_devices)
```

Output:

```
['nvme0', 'nvme1']
```

It returns a filter iterator, so `list()` is used to display the results.

### **Q67. What is&#x20;**`reduce()`**?**

`reduce()` repeatedly applies a function to elements of an iterable and combines them into a single result.

It is available through the `functools` module.

Example:

```
from functools import reducecapacities = [100, 200, 300]total = reduce(lambda x, y: x + y, capacities)print(total)
```

Output:

```
600
```

It is useful for cumulative operations such as calculating totals.

### **Q68. What is a Generator in Python?**

A generator produces values one at a time instead of building the entire result in memory.

Generators commonly use the `yield` keyword.

Example:

```
def device_ids():    yield "nvme0"    yield "nvme1"    yield "nvme2"for device in device_ids():    print(device)
```

Output:

```
nvme0
nvme1
nvme2
```

Advantages:

- Memory-efficient for large datasets.
- Supports lazy evaluation.
- Produces values as required.

### **Q69. What is the difference between a normal function and a generator?**

| Normal Function                   | Generator                        |
| --------------------------------- | -------------------------------- |
| Commonly uses `return`            | Uses `yield`                     |
| Returns a result                  | Produces values one at a time    |
| Function execution ends at return | Execution can resume after yield |
| May build a complete collection   | Can process values lazily        |

### **Q70. What is the&#x20;**`re`**&#x20;module in Python?**

The `re` module provides regular-expression operations.

It is used to search, match, extract and validate text patterns.

Common functions:

| Function         | Purpose                                     |
| ---------------- | ------------------------------------------- |
| `re.match()`     | Checks a match at the beginning of a string |
| `re.search()`    | Searches anywhere in a string               |
| `re.fullmatch()` | Checks whether the entire string matches    |
| `re.findall()`   | Returns all matches                         |
| `re.finditer()`  | Returns match objects iteratively           |
| `re.sub()`       | Replaces matching text                      |
| `re.split()`     | Splits text using a pattern                 |

Example:

```
import retext = "Drive nvme0 firmware ABC12345"match = re.search(r"[A-Z0-9]{8}", text)if match:    print(match.group())
```

Output:

```
ABC12345
```

### **Q71. What are common regular-expression symbols?**

\| Symbol | Meaning |\
\|---|---|\
\| `\d` | Digit |\
\| `\D` | Non-digit |\
\| `\w` | Word character |\
\| `\W` | Non-word character |\
\| `\s` | Whitespace |\
\| `\S` | Non-whitespace |\
\| `.` | Any character except newline by default |\
\| `^` | Beginning of string |\
\| `$` | End of string |\
\| `*` | Zero or more repetitions |\
\| `+` | One or more repetitions |\
\| `?` | Zero or one repetition |\
\| `{n}` | Exactly n repetitions |\
\| `{m,n}` | Between m and n repetitions |\
\| `[]` | Character class |\
\| `()` | Capturing group |\
\| `|` | Alternative |

For example, `\d{4}` matches four consecutive digits.

### **Q72. How do you validate an IPv4 address using Regex?**

A valid IPv4 address contains four decimal octets separated by dots.

Each octet must be between 0 and 255.

Python code:

```
import reip = "192.168.1.100"pattern = (    r"^(?:(?:25[0-5]|2[0-4]\d|1\d\d|"    r"[1-9]?\d)\.){3}"    r"(?:25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)$")if re.fullmatch(pattern, ip):    print("Valid IPv4 address")else:    print("Invalid IPv4 address")
```

The pattern checks all four octets and rejects values above 255.

For application-level IP validation, Python's `ipaddress` module is generally preferable because it also supports IPv6 and avoids maintaining a complex regular expression.

```
import ipaddressip = "192.168.1.100"try:    ipaddress.IPv4Address(ip)    print("Valid IPv4 address")except ipaddress.AddressValueError:    print("Invalid IPv4 address")
```

### **Q73. What is MRO in Python?**

MRO stands for **Method Resolution Order**.

It defines the order in which Python searches classes for an attribute or method, especially in multiple inheritance.

Python uses the C3 linearization algorithm to determine the MRO.

Example:

```
class A:    def show(self):        print("A")class B(A):    def show(self):        print("B")class C(A):    def show(self):        print("C")class D(B, C):    passobj = D()obj.show()print(D.mro())
```

The output of `obj.show()` is:

```
B
```

Python searches `D`, then `B`, then `C`, then `A`, then `object`.

### **Q74. What is the difference between Class Variables, Instance Variables and Static Methods?**

**Class Variable:**

- Defined inside the class but outside instance methods.
- Shared by instances unless shadowed by an instance attribute.

**Instance Variable:**

- Usually created using `self`.
- Belongs to an individual object.

**Static Method:**

- A method declared using `@staticmethod`.
- Does not receive `self` or `cls` automatically.

Example:

```
class StorageDevice:    device_type = "NVMe"    def __init__(self, name):        self.name = name    @staticmethod    def supported_interface():        return "PCIe"d1 = StorageDevice("nvme0")d2 = StorageDevice("nvme1")print(StorageDevice.device_type)print(d1.name)print(d2.name)print(StorageDevice.supported_interface())
```

Python does not have a separate Java-style static variable declaration. Class attributes serve the common shared-variable role.

### **Q75. How does Python manage memory?**

Python manages memory automatically.

In CPython, important mechanisms include:

**1. Reference Counting**

- Tracks references to an object.
- When its reference count reaches zero, the object can generally be deallocated.

**2. Garbage Collection**

\- Detects and collects reference cycles that reference counting alone cannot reclaim.

**3. Private Heap**

\- Python objects and data structures are allocated in memory managed by the Python runtime.

Example:

```
a = [1, 2, 3]b = a
```

Both `a` and `b` refer to the same list object.

Deleting `a` does not immediately remove the object because `b` still references it.

```
del aprint(b)
```

Output:

```
[1, 2, 3]
```

Reference-counting details are specific to CPython; they should not be assumed to apply identically to every Python implementation. [Python documentation: Memory management](https://docs.python.org/3/faq/design.html?utm_source=chatgpt.com).

### **Q76. What is Reference Counting?**

Reference counting is a memory-management technique used by CPython.

Each object maintains a count of references to it.

When an object has no remaining references, it can be released.

Example:

```
import sysa = []print(sys.getrefcount(a))b = aprint(sys.getrefcount(a))
```

The reference count increases when another variable references the same object.

`sys.getrefcount()` itself temporarily creates an additional reference, so its displayed count includes that temporary reference.

### **Q77. How do you execute all Pytest test cases?**

Run:

```
pytest
```

Verbose execution:

```
pytest -v
```

Show print output:

```
pytest -s
```

Stop after the first failure:

```
pytest -x
```

Show test collection without execution:

```
pytest --collect-only
```

### **Q78. How do you execute only specific Pytest test cases?**

**Execute a specific file:**

```
pytest tests/test_storage.py
```

**Execute a specific test function:**

```
pytest tests/test_storage.py::test_nvme_detection
```

**Execute a test class:**

```
pytest tests/test_storage.py::TestStorage
```

**Execute tests matching a name expression:**

```
pytest -k "nvme"
```

**Execute tests with a marker:**

```
pytest -m smoke
```

**Execute the last failed tests:**

```
pytest --lf
```

**Execute failed tests first:**

```
pytest --ff
```

Pytest supports test selection through file paths, node IDs, keyword expressions and markers. [Pytest: How to invoke tests](https://pytest.org/en/stable/how-to/usage.html?utm_source=chatgpt.com).

### **Q79. How do you control test execution order in Pytest?**

Pytest does not guarantee test execution order based on the order in which test functions appear in a file.

The recommended approach is to make tests independent and use fixtures or explicit dependencies for setup.

If an interview or project specifically requires ordering, a third-party plugin such as `pytest-order` can be used.

Example using that plugin:

```
import pytest@pytest.mark.order(1)def test_device_detection():    assert True@pytest.mark.order(2)def test_firmware_check():    assert True@pytest.mark.order(3)def test_read_write():    assert True
```

Install the plugin:

```
pip install pytest-order
```

Execution order should not be assumed unless it is explicitly configured and verified. Pytest's own documentation states that test and fixture definition order is not a guaranteed execution-order mechanism. [Pytest: Fixture execution order](https://docs.pytest.org/en/stable/reference/fixtures.html?utm_source=chatgpt.com) [Pytest: Plugin list](https://docs.pytest.org/en/latest/reference/plugin_list.html?utm_source=chatgpt.com).

### **Q80. Write a Python program to update dictionary keys and values.**

```
drive = {    "name": "nvme0",    "status": "Healthy"}drive["status"] = "Critical"drive["firmware"] = "ABC12345"drive.update({    "capacity": 1024,    "status": "Healthy"})print(drive)
```

Output:

```
{
    'name': 'nvme0',
    'status': 'Healthy',
    'firmware': 'ABC12345',
    'capacity': 1024
}
```

### **Q81. Write a Python program to count the frequency of characters in a string.**

```
text = "nvme"frequency = {}for char in text:    frequency[char] = frequency.get(char, 0) + 1print(frequency)
```

Output:

```
{'n': 1, 'v': 1, 'm': 1, 'e': 1}
```

# **4. TESTING**

### **Q82. What is the Bug Life Cycle?**

The Bug Life Cycle describes the stages a defect passes through from reporting to closure.

A typical flow:

```
New
 |
 v
Open / Assigned
 |
 v
In Progress
 |
 v
Fixed
 |
 v
Retest
 |
 +---- Failed ----> Reopened
 |
 v
Passed
 |
 v
Closed
```

Other possible resolutions include:

- Duplicate.
- Invalid.
- Cannot Reproduce.
- Won't Fix.
- Deferred.

The exact workflow and states depend on the organization's defect-tracking tool and process.

### **Q83. What is a Bug Report? What fields should it contain?**

A bug report is a documented description of an observed defect.

Important fields:

1. Bug ID.
2. Summary/title.
3. Description.
4. Environment.
5. Build or firmware version.
6. Preconditions.
7. Steps to reproduce.
8. Expected result.
9. Actual result.
10. Severity.
11. Priority.
12. Reproducibility.
13. Logs and screenshots.
14. Assigned person.
15. Defect status.

**Example:**

Summary: NVMe drive is not detected after server reboot.

Environment:

- Server model.
- BIOS version.
- SSD firmware version.
- OS and kernel version.
- NVMe driver version.

Steps:

1. Power on the server.
2. Boot RHEL.
3. Run `nvme list`.
4. Observe the output.

Expected: NVMe SSD should be detected.

Actual: NVMe SSD is missing from the device list.

### **Q84. What is Bug Configuration?**

In defect investigation, bug configuration refers to recording the exact environment and configuration in which the defect occurred.

For storage/server testing, this may include:

- Server model.
- CPU and DIMM configuration.
- BIOS version.
- BMC version.
- CPLD version.
- SSD/HDD model.
- Drive firmware.
- RAID controller model and firmware.
- OS version.
- Kernel version.
- Driver version.
- Storage topology.
- RAID configuration.
- Network or FC/iSCSI configuration.
- Test tool and parameters.

This information helps another engineer reproduce the issue and identify the cause.

### **Q85. What is the difference between Severity and Priority?**

**Severity:** Indicates the technical impact of the defect.

**Priority:** Indicates how urgently the defect should be fixed.

Example:

A data-corruption issue may have critical severity and high priority.

A minor UI alignment issue may have low severity and low priority.

Severity is mainly based on impact; priority is based on business urgency and release needs.

### **Q86. What is Test Case Design?**

Test Case Design is the process of preparing test cases to verify whether a feature behaves as expected.

A test case typically contains:

- Test Case ID.
- Summary.
- Preconditions.
- Test steps.
- Test data.
- Expected result.
- Actual result.
- Status.

Example:

Requirement: SSD should be detected after server boot.

Test case:

1. Install a supported SSD.
2. Power on the server.
3. Boot the operating system.
4. Run the device-discovery command.

Expected result: The SSD should be detected with the correct model and capacity.

Test cases should cover positive, negative and boundary conditions relevant to the requirement.

### **Q87. What is the difference between a Test Scenario and a Test Case?**

**Test Scenario:**

A high-level description of what needs to be tested.

Example: Verify NVMe drive detection.

**Test Case:**

A detailed set of preconditions, steps, test data and expected results.

Example:

1. Install a compatible NVMe SSD.
2. Boot the server.
3. Run `nvme list`.
4. Verify model, namespace and capacity.

A scenario can have multiple test cases.

### **Q88. What is Test Case Execution?**

Test Case Execution is the process of running prepared test cases and comparing actual behavior with expected behavior.

Common execution statuses:

- **Pass:** Actual result matches expected result.
- **Fail:** Actual result differs from expected result.
- **Blocked:** Execution cannot proceed because of an issue or dependency.
- **Not Executed:** Test has not yet been run.
- **Not Applicable:** Test does not apply to the current configuration, where the process supports this status.

The tester records the actual result and attaches evidence.

### **Q89. What is Test Execution Reporting?**

Test Execution Reporting summarizes the testing performed for a build or release.

It commonly includes:

- Total test cases.
- Passed cases.
- Failed cases.
- Blocked cases.
- Not-executed cases.
- Defects reported.
- Defects fixed and retested.
- Open critical defects.
- Test environment.
- Build version.
- Logs and evidence.
- Overall testing status.

It helps stakeholders evaluate release readiness.

### **Q90. What is Agile Methodology?**

Agile is an iterative and incremental software-development approach.

Instead of developing the entire product in one long sequence, work is divided into smaller iterations.

Important characteristics:

- Frequent delivery.
- Continuous feedback.
- Collaboration.
- Adaptability.
- Continuous testing.
- Incremental improvement.

Testing takes place throughout development rather than being postponed until the end.

### **Q91. What is Scrum?**

Scrum is a framework used to manage work in iterative cycles called Sprints.

Important Scrum elements:

**Product Backlog:** Ordered list of product work.

**Sprint:** A fixed-length period in which a selected amount of work is completed.

**Sprint Planning:** Meeting to decide the Sprint Goal and selected work.

**Daily Scrum:** Short daily meeting to inspect progress and adapt the plan.

**Sprint Review:** Meeting to inspect the increment and collect feedback.

**Sprint Retrospective:** Meeting to identify improvements for the next Sprint.

### **Q92. What is Sprint Planning?**

Sprint Planning is the meeting at the beginning of a Sprint where the team decides what work to complete and how to approach it.

Main steps:

1. Review the Product Backlog.
2. Discuss the highest-priority items.
3. Clarify requirements and acceptance criteria.
4. Estimate the work.
5. Check team capacity.
6. Select items for the Sprint.
7. Define the Sprint Goal.
8. Create the Sprint Backlog.

For a tester, Sprint Planning helps identify test scope, required environments, test dependencies and acceptance criteria.

# **5. VIRTUALIZATION**

### **Q93. What is the difference between Standard and Distributed vSwitch?**

**Standard vSwitch (vSS):**

- Configured independently on each ESXi host.
- Each host maintains its own virtual-switch configuration.
- Suitable for simpler environments.

**Distributed vSwitch (vDS):**

- Managed centrally through vCenter.
- Provides consistent networking across participating ESXi hosts.
- Helps maintain consistent configuration during VM migration.

| Standard vSwitch      | Distributed vSwitch                             |
| --------------------- | ----------------------------------------------- |
| Configured per host   | Centrally managed                               |
| Host-specific         | Shared configuration across participating hosts |
| Managed at ESXi level | Managed through vCenter                         |

### **Q94. What is a Datastore?**

A datastore is a logical storage location used by ESXi to store VM-related files.

It can contain:

- VM configuration files.
- Virtual disks.
- Snapshot files.
- VM logs.
- ISO images.

Datastores can be backed by different storage technologies, such as:

- Local disks.
- SAN block storage.
- NFS storage.
- Other supported storage formats.

### **Q95. What is VMFS?**

VMFS stands for **Virtual Machine File System**.

It is VMware's clustered filesystem used for storing virtual machine files on supported block storage.

VMFS allows multiple compatible ESXi hosts to access a shared datastore in a coordinated manner.

It is commonly used with FC, iSCSI and other supported block-storage configurations.

### **Q96. What is vCenter?**

vCenter Server is VMware's centralized management platform for vSphere environments.

It manages:

- ESXi hosts.
- Virtual machines.
- Clusters.
- Datastores.
- Virtual networking.
- HA.
- DRS.
- Other supported vSphere functions.

**Difference:**

- ESXi is the hypervisor running VMs.
- vCenter manages multiple ESXi hosts and their virtual infrastructure.

### **Q97. Explain ESXi Architecture.**

ESXi is a Type 1 hypervisor installed directly on physical server hardware.

Its simplified architecture:

```
+-----------------------------+
|          VM 1               |
| Guest OS + Applications     |
+-----------------------------+
|          VM 2               |
| Guest OS + Applications     |
+-----------------------------+
|          VM 3               |
| Guest OS + Applications     |
+-----------------------------+
|       ESXi Hypervisor       |
+-----------------------------+
| CPU | RAM | Storage | NICs  |
|     Physical Hardware       |
+-----------------------------+
```

ESXi:

- Manages CPU scheduling.
- Manages host memory.
- Provides virtual hardware to VMs.
- Connects virtual disks to datastores.
- Provides virtual networking.
- Manages VM execution.

### **Q98. What are the steps to install VMware ESXi?**

A typical installation workflow:

1. Verify server hardware compatibility.
2. Obtain the appropriate ESXi installation image.
3. Create bootable USB media or use BMC virtual media.
4. Attach the installation media to the server.
5. Power on and select the boot device.
6. Start the ESXi installer.
7. Accept the license agreement.
8. Select the target installation device.
9. Select keyboard layout.
10. Set the root password.
11. Confirm the installation.
12. Reboot after installation.
13. Configure the management network.
14. Verify the management IP.
15. Access the ESXi Host Client.

The exact screens and supported installation process vary by ESXi release and server hardware.

### **Q99. What is vMotion?**

vMotion is VMware technology for migrating a powered-on VM from one ESXi host to another with minimal interruption.

A simplified process:

1. Select the source host.
2. Select the destination host.
3. Check CPU and VM compatibility.
4. Verify the destination has sufficient resources.
5. Verify VM network availability.
6. Transfer VM memory and execution state.
7. Coordinate final switchover.
8. Resume execution on the destination host.

Traditional compute-only vMotion requires shared storage accessible to both hosts.

Some supported vSphere workflows also allow compute and storage to be migrated together, known as shared-nothing migration. [Broadcom: Shared storage and shared-nothing vMotion](https://knowledge.broadcom.com/external/article/403209/unable-to-migrate-vms-from-one-esxi-host.html?utm_source=chatgpt.com).

### **Q100. What is Storage vMotion?**

Storage vMotion migrates VM storage files from one datastore to another while the VM remains powered on.

Example:

A VM is stored on `Datastore1`. Its virtual disks can be moved to `Datastore2` without shutting down the VM, provided the platform supports the selected migration workflow.

The VM's compute execution remains on the same host in a storage-only migration.

### **Q101. What is the difference between vMotion and Storage vMotion?**

| vMotion                                                | Storage vMotion                                      |
| ------------------------------------------------------ | ---------------------------------------------------- |
| Migrates VM execution between ESXi hosts               | Migrates VM storage files                            |
| Transfers memory and execution state                   | Transfers virtual disks and related storage files    |
| Normally used for host maintenance                     | Used for storage maintenance or capacity balancing   |
| Traditional compute-only migration uses shared storage | Source and destination datastores must be accessible |

Both can be combined in a supported compute-and-storage migration.

### **Q102. What is VMware HA?**

HA stands for **High Availability**.

VMware HA helps restart affected VMs on surviving ESXi hosts after a host failure.

It uses FDM (Fault Domain Manager) agents on ESXi hosts.

The agents use management-network and datastore heartbeat mechanisms to monitor host availability.

When a failure is detected:

1. HA determines which host is unavailable.
2. It identifies affected VMs.
3. It selects healthy hosts.
4. It restarts the VMs on available hosts.

**Important:** HA restarts the VM; it does not provide the uninterrupted execution behavior of Fault Tolerance. [Broadcom: HA VM restart after host failure](https://knowledge.broadcom.com/external/article?legacyId=2036555\&utm_source=chatgpt.com).

### **Q103. What is VMware Fault Tolerance (FT)?**

Fault Tolerance provides continuous protection for supported VMs against eligible host failures.

It maintains:

- Primary VM.
- Secondary VM.

The primary executes the workload. The secondary is kept synchronized with the primary through the FT mechanism.

If the primary host fails, the secondary can take over, aiming to avoid the normal VM restart interruption.

FT requirements depend on the vSphere release, VM configuration, CPU compatibility, storage and networking. [Broadcom: FT compatibility and host requirements](https://knowledge.broadcom.com/external/article?legacyId=1033634\&utm_source=chatgpt.com).

### **Q104. What is the difference between HA and FT?**

| HA                                                   | FT                                                        |
| ---------------------------------------------------- | --------------------------------------------------------- |
| Restarts affected VMs                                | Uses a synchronized secondary VM                          |
| Downtime occurs during restart                       | Designed for continuous availability on eligible failures |
| General cluster availability                         | Stronger protection for selected VMs                      |
| Does not maintain an FT secondary execution instance | Maintains primary and secondary execution state           |

### **Q105. What is VMware DRS?**

DRS stands for **Distributed Resource Scheduler**.

It manages resource distribution across ESXi hosts in a cluster.

It monitors:

- CPU resource availability.
- Memory resource availability.
- VM demand.
- Cluster resource conditions.

DRS can recommend or automatically perform VM migrations using vMotion depending on the configured automation level.

DRS aims to ensure VMs have required resources; it does not necessarily force identical utilization on every host. [Broadcom: DRS resource balancing](https://knowledge.broadcom.com/external/article/330129/vcenter-server-indicates-that-the-distri.html?utm_source=chatgpt.com).

### **Q106. What is the difference between HA, FT and DRS?**

| Feature | Purpose                                                             |
| ------- | ------------------------------------------------------------------- |
| HA      | Restarts VMs after eligible host failures                           |
| FT      | Maintains synchronized VM execution for eligible failure protection |
| DRS     | Balances and allocates resources across hosts                       |

### **Q107. What is a VM Clone?**

A clone is a copy of an existing VM.

It creates another VM with its own virtual hardware configuration and virtual disk data according to the selected clone operation.

It is useful for:

- Development environments.
- Testing.
- Creating duplicate environments.
- Preparing multiple similar VMs.

### **Q108. What is the difference between a Snapshot and a Backup?**

**Snapshot:**

- Captures the VM's point-in-time state.
- Commonly stored on the VM's datastore.
- Useful for short-term rollback.
- Depends on the underlying VM disk chain.

**Backup:**

- Creates a recovery copy using a backup solution.
- Can be stored on separate storage or backup infrastructure.
- Designed for data protection and disaster recovery.

A snapshot is not a substitute for a backup.

### **Q109. What is the difference between a Snapshot and a Clone?**

| Snapshot                                  | Clone                         |
| ----------------------------------------- | ----------------------------- |
| Captures the state of an existing VM      | Creates another VM            |
| Used for rollback                         | Used for duplication          |
| Belongs to the source VM's snapshot chain | Creates a separate VM object  |
| Commonly short-term                       | Can be operated independently |

### **Q110. What is the difference between a Clone and a Template?**

**Clone:**

- Creates a separate VM copy.
- Can be powered on and operated as a VM.
- Useful for creating a duplicate environment.

**Template:**

- Prepared reusable base image.
- Used to deploy multiple VMs.
- Helps standardize VM configuration.

A clone is normally created for a separate workload, while a template is designed for repeated deployment.

# **6. LINUX**

### **Q111. What is a Linux Filesystem?**

A filesystem organizes and manages data on a storage device.

It defines how files and directories are stored, named and accessed.

Common filesystem types:

| Filesystem | Common usage        |
| ---------- | ------------------- |
| ext4       | Linux               |
| XFS        | Enterprise Linux    |
| ext3       | Older Linux systems |
| FAT32      | Removable media     |
| NTFS       | Windows             |
| VMFS       | VMware datastores   |

A filesystem normally needs to be created on a suitable block device or partition and mounted before normal file access.

### **Q112. What are the steps to create and mount a filesystem in Linux?**

Example using a dedicated test partition `/dev/sdb1`:

**1. Identify the device:**

```
lsblk
```

**2. Create an XFS filesystem:**

```
mkfs.xfs /dev/sdb1
```

**3. Create a mount point:**

```
mkdir -p /mnt/test
```

**4. Mount the filesystem:**

```
mount /dev/sdb1 /mnt/test
```

**5. Verify:**

```
df -h
lsblk
```

**6. Unmount:**

```
umount /mnt/test
```

**Warning:** `mkfs.xfs` formats the selected device and destroys its existing filesystem data. Verify the device identity and use only a dedicated test partition.

### **Q113. What is&#x20;**`/etc/fstab`**?**

`/etc/fstab` is the Linux configuration file used to define filesystems that should be mounted automatically.

A typical entry:

```
UUID=<UUID> /mnt/test xfs defaults 0 0
```

Fields:

1. Device identifier or UUID.
2. Mount point.
3. Filesystem type.
4. Mount options.
5. Dump setting.
6. Filesystem check order.

Using UUID is generally more reliable than depending on a device name such as `/dev/sdb1`, because device names can change.

Check UUID:

```
blkid /dev/sdb1
```

Test fstab entries:

```
mount -a
```

Red Hat documents persistent mounting through `/etc/fstab` and UUID-based device identification. [Red Hat: Persistent filesystem mounting](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/htmlsingle/managing_file_systems/index?utm_source=chatgpt.com).

### **Q114. What are Linux File Permissions?**

Linux permissions define who can read, write or execute a file or directory.

There are three permission categories:

- Owner.
- Group.
- Others.

There are three basic permissions:

| Permission | Symbol | Numeric value |
| ---------- | ------ | ------------- |
| Read       | r      | 4             |
| Write      | w      | 2             |
| Execute    | x      | 1             |

Example:

```
-rwxr-xr--
```

This means:

- Owner: read, write, execute.
- Group: read, execute.
- Others: read only.

### **Q115. How do you change file permissions using chmod?**

`chmod` changes file or directory permissions.

Symbolic example:

```
chmod u+x script.sh
```

Adds execute permission for the owner.

Numeric example:

```
chmod 755 script.sh
```

Meaning:

- Owner: 7 = read + write + execute.
- Group: 5 = read + execute.
- Others: 5 = read + execute.

Another example:

```
chmod 644 file.txt
```

Meaning:

- Owner: read and write.
- Group: read.
- Others: read.

### **Q116. What is chown?**

`chown` changes file or directory ownership.

Example:

```
chown user1 file.txt
```

Change both owner and group:

```
chown user1:group1 file.txt
```

Change recursively:

```
chown -R user1:group1 /data
```

Use recursive ownership changes carefully, especially on system directories.

### **Q117. How do you manage users in Linux?**

**Create a user:**

```
useradd user1
```

**Set a password:**

```
passwd user1
```

**Modify a user:**

```
usermod -aG wheel user1
```

Adds the user to the `wheel` group on systems where that group grants sudo access.

**Check user information:**

```
id user1
```

**Check groups:**

```
groups user1
```

**Switch user:**

```
su - user1
```

**Delete a user:**

```
userdel user1
```

Add `-r` only when you intend to remove the user's home directory and mail spool as well.

### **Q118. What are the basics of Linux Networking?**

Important networking concepts:

**IP Address:**\
Identifies a device on an IP network.

**MAC Address:**\
A link-layer hardware address used for communication on a local network.

**Subnet Mask:**\
Defines which part of an IPv4 address identifies the network and which part identifies the host.

**Default Gateway:**\
The router used to reach networks outside the local subnet.

**DNS:**\
Resolves hostnames to IP addresses and other DNS records.

**DHCP:**\
Automatically assigns network configuration such as IP address, subnet mask, gateway and DNS servers.

**TCP:**\
Connection-oriented transport protocol.

**UDP:**\
Connectionless transport protocol.

### **Q119. What is the difference between Static and Dynamic IP?**

**Static IP:**

- Configured manually or reserved administratively.
- Remains fixed unless changed.
- Useful for servers and management interfaces.

**Dynamic IP:**

- Commonly assigned through DHCP.
- May change according to the DHCP lease and network configuration.
- Reduces manual address configuration.

### **Q120. What is an IP Address and Subnet Mask?**

An IPv4 address identifies an interface on an IPv4 network.

Example:

```
IP Address: 192.168.1.10
Subnet Mask: 255.255.255.0
CIDR: /24
```

The `/24` means the first 24 bits identify the network.

For this example:

- Network address: `192.168.1.0`
- Host range: `192.168.1.1` to `192.168.1.254`
- Broadcast address: `192.168.1.255`

A subnet mask helps determine whether a destination is on the local network or must be reached through a router.

### **Q121. How do you configure a Static IP in RHEL using nmcli?**

First identify the connection:

```
nmcli connection show
```

Example:

```
nmcli connection modify "Wired connection 1" \
ipv4.method manual \
ipv4.addresses 192.168.1.10/24 \
ipv4.gateway 192.168.1.1 \
ipv4.dns 8.8.8.8
```

Activate it:

```
nmcli connection up "Wired connection 1"
```

Verify:

```
ip addr
ip route
nmcli device show
```

Use the actual connection name and approved network parameters for the environment. [Red Hat: nmcli network configuration](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/pdf/configuring_and_managing_networking/configuring-and-managing-networking.pdf?utm_source=chatgpt.com#page=30).

### **Q122. What is DNS?**

DNS stands for **Domain Name System**.

It translates domain names into IP addresses and provides other name-related records.

Example:

```
www.example.com
       |
       v
DNS Resolver
       |
       v
IP Address
```

Common DNS records:

| Record | Purpose                        |
| ------ | ------------------------------ |
| A      | Maps a name to an IPv4 address |
| AAAA   | Maps a name to an IPv6 address |
| CNAME  | Alias for another name         |
| MX     | Mail exchange                  |
| NS     | Name server                    |
| PTR    | Reverse lookup                 |

Useful commands:

```
nslookup example.com
```

```
dig example.com
```

### **Q123. How do you transfer files from Linux to Windows?**

There are several methods.

**1. SCP using OpenSSH**

From Linux, to a Windows system with OpenSSH Server enabled:

```
scp file.txt user@<WINDOWS_IP>:/C:/Users/user/
```

**2. SFTP**

```
sftp user@<WINDOWS_IP>
```

Then use:

```
put file.txt
```

**3. WinSCP**

- Install or open WinSCP on Windows.
- Select SFTP or SCP.
- Enter the Linux host IP.
- Enter username and password/key.
- Connect.
- Transfer files through the interface.

**4. SMB Shared Folder**

- Share a folder on Windows.
- Connect to the share from Linux using SMB/CIFS tools.
- Copy files through the mounted share.

The Windows system must have the relevant SSH service or file-sharing service enabled and firewall access configured. Microsoft documents `scp` and `sftp` as available OpenSSH utilities on supported Windows versions. [Microsoft: OpenSSH for Windows](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_overview?utm_source=chatgpt.com).

### **Q124. Which Linux commands are useful for Storage troubleshooting?**

| Command            | Purpose                                         |
| ------------------ | ----------------------------------------------- |
| `lsblk`            | Lists block devices                             |
| `blkid`            | Displays device filesystem and UUID information |
| `fdisk -l`         | Displays partition tables                       |
| `lsscsi`           | Lists SCSI devices                              |
| `lspci`            | Lists PCI devices                               |
| `nvme list`        | Lists NVMe devices                              |
| `nvme id-ctrl`     | Displays NVMe controller information            |
| `nvme smart-log`   | Displays NVMe health information                |
| `smartctl -a`      | Displays supported drive SMART information      |
| `multipath -ll`    | Displays multipath topology                     |
| `df -h`            | Displays filesystem capacity                    |
| `mount`            | Displays mounted filesystems                    |
| `dmesg`            | Displays kernel messages                        |
| `journalctl`       | Displays system journal logs                    |
| `cat /proc/mdstat` | Displays Linux software RAID status             |
| `mdadm --detail`   | Displays software RAID array details            |

These are important for checking physical-device discovery, driver initialization, health, RAID status and storage paths.

### **Q125. What is the difference between RPM, DNF, APT and dpkg?**

**RPM:**

- Low-level package format and package-management tool used by RHEL-family distributions.
- Can query, install and remove RPM packages.

**DNF:**

- Higher-level package manager used in modern RHEL-family distributions.
- Handles dependencies and repositories.

**dpkg:**

\- Low-level package management system for Debian-based distributions.

**APT:**

- Higher-level package manager for Debian/Ubuntu.
- Resolves dependencies through configured repositories.

| Tool | Main role                                   |
| ---- | ------------------------------------------- |
| RPM  | RPM package management                      |
| DNF  | High-level RHEL package management          |
| dpkg | Low-level Debian package management         |
| APT  | High-level Debian/Ubuntu package management |

### **Q126. How do you manage packages using RPM, DNF, APT and dpkg?**

**RHEL-family systems:**

Install:

```
sudo dnf install package_name
```

Remove:

```
sudo dnf remove package_name
```

List installed packages:

```
dnf list installed
```

Query an RPM package:

```
rpm -q package_name
```

**Ubuntu/Debian systems:**

Update package lists:

```
sudo apt update
```

Install:

```
sudo apt install package_name
```

Remove:

```
sudo apt remove package_name
```

List installed packages:

```
dpkg -l
```

Query a package:

```
dpkg -s package_name
```

For normal package installation, I prefer DNF on RHEL and APT on Ubuntu because they manage dependencies and repositories. Red Hat documents DNF as its package-management tool. [Red Hat: Managing software with DNF](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html-single/managing_storage_devices/index?utm_source=chatgpt.com).

**END OF PRIORITY 2 — A.**

**One item to explicitly add to the Storage section of Priority 2:**

### **Q. What is XOR parity calculation in RAID?**

XOR is a logical operation used to calculate parity in RAID 5.

| A | B | A XOR B |
| - | - | ------- |
| 0 | 0 | 0       |
| 0 | 1 | 1       |
| 1 | 0 | 1       |
| 1 | 1 | 0       |

Example:

```
Disk 1: 1010
Disk 2: 0110
--------------
Parity: 1100
```

If Disk 1 fails, it can be reconstructed:

```
Parity: 1100
Disk 2: 0110
--------------
Disk 1: 1010
```

The controller uses surviving data and parity to reconstruct missing information.

===================================================================================
# **PRIORITY 3 — B (SECONDARY)**

## **Complete Interview Questions and Answers**

# **1. STORAGE**

### **Q1. Explain the detailed SATA architecture.**

SATA stands for **Serial Advanced Technology Attachment**.

It is a serial storage interface used to connect compatible HDDs and SSDs to a host.

Basic architecture:

```
Host
  |
SATA Host Controller
  |
SATA Cable
  |
SATA Device
```

The SATA architecture contains four main layers:

1. **Application Layer:** Receives and processes storage commands.
2. **Transport Layer:** Constructs and processes Frame Information Structures (FIS).
3. **Link Layer:** Handles framing, link-level communication, encoding and error checking.
4. **Physical Layer:** Handles electrical signaling and physical data transmission.

A host sends a command through these layers. The device receives and processes it, and returns the response through the same protocol architecture.

### **Q2. What is FIS in SATA? Explain its types.**

FIS stands for **Frame Information Structure**.

It is the frame format used to exchange commands, control information and data between a SATA host and device.

Important FIS types include:

| FIS                     | Purpose                                                 |
| ----------------------- | ------------------------------------------------------- |
| Register Host-to-Device | Host sends commands and register information            |
| Register Device-to-Host | Device returns register information and status          |
| DMA Setup               | Coordinates DMA data transfer                           |
| DMA Activate            | Indicates DMA data transfer activation                  |
| PIO Setup               | Supports PIO data transfers                             |
| Data FIS                | Carries data                                            |
| Set Device Bits         | Communicates device status and notification information |

A simplified SATA command exchange:

1. Host prepares a command.
2. Host sends a Register H2D FIS.
3. Device processes the command.
4. Data transfer occurs using the required data-transfer mechanism.
5. Device sends completion/status information through an appropriate FIS.

SOF, EOF and CRC are related to frame transmission and integrity; they are not separate FIS types.

### **Q3. Explain the SATA Protocol Layers in more detail.**

**1. Application Layer**

- Receives commands from the host.
- Handles ATA command processing.
- Passes the command to the transport layer.

**2. Transport Layer**

- Converts commands into FIS structures.
- Processes incoming FIS information.

**3. Link Layer**

- Handles frame transmission.
- Performs link-level encoding and decoding.
- Uses CRC-based error detection.
- Manages link control and synchronization.

**4. Physical Layer**

- Establishes the physical connection.
- Handles electrical signaling.
- Transfers data between the host and device.

The purpose of these layers is to separate command processing from frame handling and physical transmission.

### **Q4. Explain SAS Architecture Layers and Protocols.**

SAS stands for **Serial Attached SCSI**.

It uses SCSI commands and serial communication to connect enterprise storage devices.

The main layers are:

**1. Application Layer**

- Handles storage command protocols.
- Receives commands from the host.

**2. Transport Layer**

\- Transfers command and data information.

**3. Port Layer**

\- Manages SAS ports and the PHYs associated with them.

**4. Link Layer**

- Handles frames, link control and primitives.
- Supports connection management and frame integrity.

**5. PHY Layer**

\- Handles signaling, encoding and decoding.

**6. Physical Layer**

\- Provides electrical and physical connectivity.

Important SAS protocols:

- **SSP — Serial SCSI Protocol:** Transfers SCSI commands.
- **STP — Serial ATA Tunneling Protocol:** Allows SATA commands to pass through SAS infrastructure.
- **SMP — Serial Management Protocol:** Used for SAS topology and expander management.

### **Q5. What are SAS Primitives?**

SAS primitives are low-level signaling sequences used for link initialization, communication control and frame handling.

Important examples:

| Primitive | Purpose                                           |
| --------- | ------------------------------------------------- |
| ALIGN     | Helps maintain alignment between transmitted data |
| IDLE      | Indicates idle link conditions                    |
| SOF       | Start of Frame                                    |
| EOF       | End of Frame                                      |
| OPEN      | Requests a connection                             |
| CLOSE     | Closes a connection                               |
| BREAK     | Breaks a connection                               |
| ACK       | Acknowledges frame reception                      |
| NAK       | Indicates a negative acknowledgement              |
| RRDY      | Receiver ready                                    |
| HOLD      | Requests temporary holding of transmission        |
| HOLDA     | Hold acknowledgement                              |
| COMINIT   | Used during link initialization                   |
| COMWAKE   | Used during wake-up/link initialization           |
| COMRESET  | Used to reset or initialize a link                |

Primitives are fundamental to SAS link operation and connection management.

### **Q6. Explain Fibre Channel layers in detail.**

Fibre Channel uses a layered architecture to transport storage protocols across a dedicated fabric.

The main FC layers are:

**FC-0 — Physical Layer**

- Defines the physical medium.
- Defines signaling and connectivity.

**FC-1 — Transmission Layer**

- Handles encoding and decoding.
- Provides transmission-level functions.

**FC-2 — Framing and Signaling Layer**

- Defines frame structure.
- Handles sequencing and exchange management.
- Supports flow-control mechanisms.

**FC-3 — Common Services Layer**

\- Defines common services.

**FC-4 — Protocol Mapping Layer**

\- Maps higher-level protocols to Fibre Channel.

Examples:

- FCP for SCSI.
- NVMe/FC for NVMe.

### **Q7. What is FCoE?**

FCoE stands for **Fibre Channel over Ethernet**.

It allows Fibre Channel frames to be transported over Ethernet networks.

It was introduced to support converged networking, allowing supported Ethernet infrastructure to carry both traditional network traffic and Fibre Channel storage traffic.

Important characteristics:

- Carries Fibre Channel frames directly over Ethernet.
- Uses Data Center Bridging (DCB) capabilities.
- Uses Priority Flow Control (PFC) to support lossless Ethernet behavior.
- Does not transport FC through TCP/IP like iSCSI.

Simplified architecture:

```
Server
  |
Converged Network Adapter
  |
Ethernet Network with DCB
  |
FCoE Switch
  |
Storage Array
```

### **Q8. What is NVMe over Fabrics (NVMe-oF)?**

NVMe-oF stands for **NVMe over Fabrics**.

It extends the NVMe command model across network fabrics, allowing a host to access remote NVMe storage.

Local NVMe uses PCIe connectivity. NVMe-oF uses a supported fabric transport.

Supported transports include:

- NVMe over RDMA.
- NVMe over Fibre Channel.
- NVMe over TCP.

Simplified architecture:

```
NVMe Host
    |
NVMe-oF Transport
    |
Storage Network
    |
NVMe Target
    |
NVMe Storage
```

Advantages:

- Remote NVMe storage access.
- High-performance storage connectivity.
- Multiple queue pairs.
- Low-latency access with appropriate transports.

### **Q9. What is RDMA?**

RDMA stands for **Remote Direct Memory Access**.

It allows one system to transfer data directly to or from the memory of another system with reduced CPU involvement compared with conventional network data-transfer paths.

Important characteristics:

- Reduced CPU overhead.
- Low latency.
- Efficient data transfer.
- High throughput.

Common RDMA technologies:

- InfiniBand.
- RoCE.
- iWARP.

RDMA is used in high-performance networking and supported NVMe-oF configurations.

### **Q10. Explain Storage Array Architecture.**

A Storage Array is an enterprise storage system that manages multiple drives and provides storage services to connected hosts.

Major components:

**1. Controllers / Nodes**

- Manage storage operations.
- Handle host I/O.
- Manage RAID, volumes and other storage functions.

**2. I/O Modules**

\- Provide host-side and backend connectivity.

**3. Drives**

\- HDDs and SSDs provide persistent storage capacity.

**4. Backplane**

\- Provides internal connectivity to drives.

**5. Expanders**

\- Provide connectivity to multiple storage devices.

**6. Power Supplies**

- Supply power to the storage system.
- May provide redundancy.

**7. Network Interfaces**

\- Provide host and management connectivity.

**8. Cache and Memory**

\- Support caching and other storage operations.

Simplified architecture:

```
       Servers
          |
   FC / iSCSI / NVMe-oF
          |
   Storage Controllers
          |
    I/O Modules
          |
     Backplane
          |
     Drive Enclosure
          |
      HDD / SSD
```

### **Q11. What is the difference between Active-Active and Active-Passive architecture?**

**Active-Active:**

- Both controllers or nodes are active.
- Both can process I/O according to the array architecture.
- Workloads may be distributed across controllers.
- Can provide higher aggregate throughput and high availability.

**Active-Passive:**

- One controller/node actively handles a particular workload.
- Another controller remains standby or passive for that workload.
- If the active controller fails, the passive controller takes over.
- Failback can occur when the original controller becomes healthy.

| Active-Active                         | Active-Passive                            |
| ------------------------------------- | ----------------------------------------- |
| Both nodes actively handle I/O        | One node handles the workload             |
| Can distribute workloads              | Uses a standby controller                 |
| May offer higher aggregate throughput | Provides standby failover                 |
| Architecture-specific path ownership  | Commonly uses preferred and standby paths |

The actual path behavior depends on the storage-array implementation and multipath policy.

### **Q12. What is a Storage Pool? Explain Storage Pool Management.**

A Storage Pool is a logical collection of physical storage capacity managed by a storage array.

It provides capacity from which logical volumes can be created.

A typical workflow:

1. Identify available physical drives.
2. Create RAID groups or select existing RAID groups.
3. Add supported capacity to a storage pool.
4. Verify pool health and available capacity.
5. Create volumes from the pool.
6. Configure thin or thick provisioning.
7. Map volumes to hosts.
8. Monitor pool utilization and performance.

Simplified relationship:

```
Physical Drives
      |
RAID Groups
      |
Storage Pool
      |
Volumes
      |
LUNs
      |
Hosts
```

The exact arrangement varies across storage-array manufacturers. Some systems abstract RAID groups and expose pools more directly.

### **Q13. What is Deduplication?**

Deduplication is a data-reduction technique that identifies duplicate data and stores only one unique copy.

Repeated data is represented through metadata or references.

Example:

Suppose three files contain the same data block.

Instead of storing three identical copies, a deduplication system may store one unique copy and use references for the duplicates.

Types:

- File-level deduplication.
- Block-level deduplication.

Benefit: Reduces storage capacity consumption.

### **Q14. What is Compression?**

Compression is a data-reduction technique that reduces the size of data by representing it more efficiently.

Example:

A 100 MB data set may be compressed to 70 MB, depending on its contents and the compression algorithm.

Difference:

- **Deduplication:** Eliminates repeated data.
- **Compression:** Reduces the size of stored data.

Both can be used together in storage arrays.

### **Q15. What is Remote Copy?**

Remote Copy is a storage-array data-protection feature used to copy data from a primary storage system to a secondary storage system at another location.

It is commonly used for:

- Disaster recovery.
- Business continuity.
- Remote data protection.
- Site-level recovery.

Remote Copy may use synchronous or asynchronous replication, depending on the product and configuration.

### **Q16. What is Storage Scalability?**

Storage scalability is the ability to increase storage capacity or performance as workload requirements grow.

**Scale Up (Vertical Scaling):**

- Add more drives or capacity to an existing system.
- Increase resources within a supported storage platform.

**Scale Out (Horizontal Scaling):**

- Add more storage nodes or systems.
- Distribute capacity and workload across multiple nodes.

Examples:

- Adding drives to a supported storage enclosure.
- Adding an expansion enclosure.
- Adding another storage node.
- Expanding a storage pool.

### **Q17. What is Iometer? How do you configure an Iometer test?**

Iometer is an I/O workload-generation and performance-testing tool.

It is used to measure:

- IOPS.
- Throughput.
- Response time.
- CPU utilization.
- Performance under different workloads.

Typical workflow:

1. Open Iometer.
2. Select the worker.
3. Select the disk target.
4. Configure the access specification.
5. Select or define the block size.
6. Set the read/write ratio.
7. Select sequential or random access.
8. Configure outstanding I/Os and workload parameters.
9. Set runtime and ramp-up.
10. Start the test.
11. Collect and analyse the result.

Important configuration parameters:

| Parameter         | Purpose                                 |
| ----------------- | --------------------------------------- |
| Block Size        | Amount of data in each I/O              |
| Read/Write Ratio  | Percentage of read and write operations |
| Sequential/Random | Defines access pattern                  |
| Outstanding I/Os  | Number of concurrent I/O requests       |
| Runtime           | Duration of the test                    |
| Ramp-up           | Initial period before measurement       |
| Target            | Storage device or test file             |

The workload must be configured consistently when comparing different drives.

### **Q18. What is FIO? Explain important FIO parameters.**

FIO stands for Flexible I/O Tester.

It is a storage performance-testing tool widely used in Linux environments.

Important parameters:

| Parameter           | Purpose                        |
| ------------------- | ------------------------------ |
| `--name`            | Test name                      |
| `--filename`        | Test file or target            |
| `--size`            | Test size                      |
| `--rw`              | Read/write pattern             |
| `--bs`              | Block size                     |
| `--iodepth`         | I/O queue depth                |
| `--numjobs`         | Number of jobs                 |
| `--runtime`         | Test duration                  |
| `--time_based`      | Run for a specified duration   |
| `--direct=1`        | Use direct I/O where supported |
| `--ioengine`        | Select I/O engine              |
| `--group_reporting` | Summarize job results          |

**Example — Random Read:**

```
fio --name=randread \
--filename=/mnt/test/fio.test \
--size=10G \
--rw=randread \
--bs=4k \
--iodepth=32 \
--numjobs=4 \
--runtime=60 \
--time_based \
--direct=1 \
--group_reporting
```

**Example — Mixed Read/Write:**

```
fio --name=mixed \
--filename=/mnt/test/fio-mixed.test \
--size=10G \
--rw=randrw \
--rwmixread=70 \
--bs=4k \
--iodepth=32 \
--numjobs=4 \
--runtime=60 \
--time_based \
--direct=1 \
--group_reporting
```

This creates a 70% read and 30% write workload.

FIO outputs:

- Read and write IOPS.
- Read and write throughput.
- Average latency.
- Latency percentiles.
- Error information.

**Safety:** These examples use dedicated test files. Raw-device write testing can destroy data; never run destructive workloads against an OS disk or a drive containing important data.

### **Q19. How do you perform Advanced Storage Performance Analysis?**

I would evaluate performance using a controlled workload.

Important measurements:

**1. IOPS:** Number of I/O operations per second.

**2. Throughput:** Data transferred per second.

**3. Latency:** Time required to complete I/O.

**4. Latency Percentiles:** Such as p95 and p99, showing the experience of slower requests.

**5. Queue Depth:** Number of outstanding I/O requests.

**6. Block Size:** Size of each I/O operation.

**7. Workload Pattern:** Sequential, random, read, write or mixed.

**8. CPU Utilization:** Determines whether the host or controller is becoming a bottleneck.

**9. Storage Health:** Check device health, temperature, controller status and media errors.

**10. RAID Status:** Verify optimal, degraded or rebuild state.

For accurate comparison:

- Use identical workload parameters.
- Establish a baseline.
- Allow appropriate warm-up and preconditioning.
- Check steady-state performance.
- Collect multiple results.
- Compare average and high-percentile latency.
- Investigate deviations.

A high IOPS value alone does not prove good performance if latency is also very high.

# **2. SERVERS**

### **Q20. What are the different vendor-specific BMC names?**

| Server Manufacturer | Management Interface      |
| ------------------- | ------------------------- |
| Dell                | iDRAC                     |
| HPE                 | iLO                       |
| Lenovo              | XClarity Controller (XCC) |
| Cisco               | CIMC                      |
| Supermicro          | BMC / IPMI interface      |
| Fujitsu             | iRMC                      |
| Huawei              | iBMC                      |
| IBM (older systems) | IMM                       |

These interfaces provide remote server management and hardware monitoring.

### **Q21. What BIOS configurations are commonly available in servers?**

BIOS/UEFI provides hardware and boot configuration options.

Common options include:

**1. Boot Configuration**

- Boot order.
- UEFI or Legacy boot.
- Boot device selection.

**2. Storage Configuration**

- SATA mode.
- AHCI or RAID mode where supported.
- Storage-controller settings.
- Drive visibility.

**3. CPU Configuration**

- Virtualization technology.
- Supported processor features.
- Power-management settings.

**4. Memory Configuration**

- Memory mode.
- Memory RAS options.
- Memory operating configuration.

**5. PCIe Configuration**

- Enable or disable supported slots.
- Slot configuration.
- PCIe-related settings.

**6. Security Configuration**

- Secure Boot.
- TPM settings.
- Firmware security options.

**7. Network Configuration**

- Supported onboard NIC settings.
- Network boot configuration.

**8. BMC Configuration**

\- Supported management-related configuration.

The exact options depend on server manufacturer, motherboard and BIOS version.

### **Q22. What is CMOS? What is the role of a CMOS battery?**

CMOS traditionally refers to the memory and circuitry associated with retaining certain firmware configuration and real-time-clock information.

The CMOS battery supplies backup power for the RTC and supported configuration-retention circuitry when normal system power is removed.

If the battery fails, possible symptoms include:

- Date and time resetting.
- RTC-related warnings.
- Configuration information not being retained on platforms that depend on battery-backed storage.

Modern servers may store UEFI variables and configuration data in non-volatile flash memory. Therefore, not every BIOS setting depends on the CMOS battery.

### **Q23. What is the difference between a Microprocessor and a Microcontroller?**

**Microprocessor:**

- Primarily contains the CPU processing unit.
- Usually relies on external memory and supporting components.
- Used in general-purpose computing systems.

Examples: Intel Xeon and AMD EPYC processors.

**Microcontroller:**

- Integrates CPU, RAM, non-volatile memory and I/O interfaces into a single chip.
- Used for embedded control applications.
- Common in appliances and industrial control systems.

| Microprocessor                                | Microcontroller                    |
| --------------------------------------------- | ---------------------------------- |
| General-purpose computing                     | Embedded control                   |
| Often requires external supporting components | Integrates more system components  |
| Used in servers and PCs                       | Used in dedicated embedded systems |

### **Q24. What is the difference between PCI and PCI-X?**

**PCI — Peripheral Component Interconnect**

- Older parallel expansion bus.
- Used to connect peripheral devices.
- Uses shared-bus architecture.

**PCI-X — PCI Extended**

- An extension of PCI.
- Improved bandwidth compared with conventional PCI.
- Used in older server systems.

| PCI                   | PCI-X                    |
| --------------------- | ------------------------ |
| Original parallel bus | Extended parallel bus    |
| Lower bandwidth       | Higher bandwidth         |
| Legacy systems        | Older enterprise servers |

PCI-X should not be confused with PCIe.

### **Q25. Explain ALU, Control Unit and Registers in detail.**

**ALU — Arithmetic Logic Unit**

The ALU performs:

- Arithmetic calculations.
- Logical operations.
- Comparisons.
- Bitwise operations.

Examples:

- Addition.
- Subtraction.
- AND.
- OR.
- XOR.

**Control Unit (CU)**

The Control Unit:

- Fetches and decodes instructions.
- Controls instruction execution.
- Coordinates internal CPU operations.
- Directs data movement between CPU components.

**Registers**

Registers are small, very fast storage locations inside the CPU.

Important examples:

- Program Counter (PC): Holds the address of the next instruction.
- Instruction Register (IR): Holds the current instruction.
- General-Purpose Registers: Hold operands and intermediate results.
- Stack Pointer: Holds the current stack location.
- Status/Flag Register: Holds condition flags and execution status.

Simplified instruction cycle:

```
Fetch
  |
Decode
  |
Execute
  |
Store Result
```

### **Q26. Explain the detailed Memory Hierarchy.**

Memory hierarchy arranges storage according to speed, capacity and cost.

A simplified hierarchy:

```
CPU Registers
     |
L1 Cache
     |
L2 Cache
     |
L3 Cache
     |
Main Memory (DRAM)
     |
Persistent Storage (SSD / HDD)
```

**Registers:**

- Located inside the CPU.
- Very small and extremely fast.

**L1 Cache:**

- Usually the smallest and fastest CPU cache.
- Typically close to or inside each core.

**L2 Cache:**

- Larger than L1.
- Usually slower than L1.

**L3 Cache:**

- Usually larger than L1 and L2.
- Commonly shared among CPU cores.

**DRAM:**

- Main system memory.
- Holds currently used programs and data.

**SSD/HDD:**

- Persistent storage.
- Retains data after power is removed.

As we move down the hierarchy, capacity generally increases while access latency increases.

### **Q27. What is the difference between Rack, Tower and Blade Servers?**

**Rack Server:**

- Designed to be installed in a server rack.
- Common sizes include 1U, 2U and 4U.
- Used in data centers.

**Tower Server:**

- Standalone tower-shaped cabinet.
- Suitable for small offices and environments without dedicated racks.

**Blade Server:**

- Compact server module installed inside a blade enclosure.
- Multiple blades share enclosure-level resources.
- Designed for high-density computing.

| Rack                           | Tower               | Blade                                |
| ------------------------------ | ------------------- | ------------------------------------ |
| Rack-mounted                   | Standalone          | Installed in blade enclosure         |
| Standard RU height             | Tower cabinet       | Compact module                       |
| Common in data centers         | Small offices       | High-density enterprise environments |
| Individual rack-mounted system | Independent cabinet | Shared enclosure infrastructure      |

**Rack Unit:** 1U = 1.75 inches = 44.45 mm.

# **3. PYTHON**

### **Q28. Explain Python Memory Management in detail.**

Python manages memory automatically.

In CPython, the main mechanisms include:

**1. Reference Counting**

- Every object maintains a reference count.
- The count increases when additional references point to the object.
- When the count reaches zero, the object can generally be deallocated.

**2. Garbage Collection**

- Handles cyclic references that reference counting alone cannot reclaim.
- Detects unreachable reference cycles.

**3. Python Heap**

\- Objects and data structures are allocated in memory managed by the Python runtime.

**4. Memory Allocator**

\- CPython has its own memory-allocation mechanisms for Python objects.

Example:

```
a = [1, 2, 3]b = a
```

Both variables refer to the same list.

```
del aprint(b)
```

Output:

```
[1, 2, 3]
```

The list still exists because `b` references it.

Check reference counts:

```
import sysa = []print(sys.getrefcount(a))
```

`getrefcount()` itself temporarily creates a reference, so the returned count includes that temporary reference.

**Important:** Reference counting and CPython's cyclic garbage collector are implementation details. Other Python implementations can use different memory-management mechanisms.

### **Q29. What is a Python Decorator?**

A decorator is a function that modifies or extends the behavior of another function without changing the original function's code.

It is commonly used for:

- Logging.
- Timing.
- Authentication.
- Reusable validation.
- Test wrappers.

Example:

```
def log_execution(func):    def wrapper():        print("Starting test")        func()        print("Test completed")    return wrapper@log_executiondef test_nvme_detection():    print("NVMe detected")test_nvme_detection()
```

Output:

```
Starting test
NVMe detected
Test completed
```

The decorator wraps the original function with additional behavior.

### **Q30. What is the LEGB Rule in Python?**

LEGB describes the order Python follows when resolving variable names.

1. **Local:** Inside the current function.
2. **Enclosing:** In an enclosing function.
3. **Global:** At module level.
4. **Built-in:** Names provided by Python.

Example:

```
name = "Global"def outer():    name = "Enclosing"    def inner():        name = "Local"        print(name)    inner()outer()
```

Output:

```
Local
```

Python finds the nearest matching name according to LEGB.

### **Q31. What is the difference between Mutable and Immutable Objects?**

**Mutable objects** can be modified after creation.

Examples:

- List.
- Dictionary.
- Set.

**Immutable objects** cannot be modified after creation.

Examples:

- Integer.
- Float.
- String.
- Tuple.

Example:

```
devices = ["nvme0", "nvme1"]devices.append("nvme2")
```

The original list is modified.

```
name = "NVMe"name = name + " SSD"
```

A new string object is produced; the original string is not modified.

### **Q32. What is the difference between Shallow Copy and Deep Copy?**

**Shallow Copy:**

- Creates a new outer object.
- Nested objects are still shared with the original.

**Deep Copy:**

- Recursively copies nested objects.
- Provides independent copies of nested mutable structures.

Example:

```
import copyoriginal = [[1, 2], [3, 4]]shallow = copy.copy(original)deep = copy.deepcopy(original)original[0].append(5)print(shallow)print(deep)
```

Output:

```
[[1, 2, 5], [3, 4]]
[[1, 2], [3, 4]]
```

### **Q33. What is a Context Manager in Python?**

A context manager manages setup and cleanup operations.

It is commonly used with the `with` statement.

Example:

```
with open("storage.log", "r") as file:    data = file.read()
```

The file is automatically closed when execution leaves the `with` block, including when an exception occurs.

Context managers can also be created using:

- `__enter__()`
- `__exit__()`
- `contextlib`

### **Q34. What is the difference between an Iterable and an Iterator?**

**Iterable:**\
An object that can return an iterator.

Examples:

- List.
- Tuple.
- String.
- Dictionary.

**Iterator:**\
An object that produces values one at a time using `__next__()`.

Example:

```
devices = ["nvme0", "nvme1"]iterator = iter(devices)print(next(iterator))print(next(iterator))
```

Output:

```
nvme0
nvme1
```

A generator is one type of iterator.

### **Q35. What are some useful Python built-in functions?**

| Function       | Purpose                                      |
| -------------- | -------------------------------------------- |
| `enumerate()`  | Iterates with index and value                |
| `zip()`        | Combines iterables element by element        |
| `any()`        | Returns True if at least one element is true |
| `all()`        | Returns True if all elements are true        |
| `map()`        | Applies a function to iterable elements      |
| `sorted()`     | Returns a sorted list                        |
| `reversed()`   | Returns a reverse iterator                   |
| `isinstance()` | Checks an object's type                      |
| `hasattr()`    | Checks whether an object has an attribute    |
| `getattr()`    | Retrieves an object's attribute              |
| `setattr()`    | Sets an object's attribute                   |

Examples:

**enumerate():**

```
devices = ["nvme0", "nvme1"]for index, device in enumerate(devices):    print(index, device)
```

**zip():**

```
devices = ["nvme0", "nvme1"]status = ["Healthy", "Critical"]for device, state in zip(devices, status):    print(device, state)
```

**any() and all():**

```
results = [True, True, False]print(any(results))print(all(results))
```

Output:

```
True
False
```

**isinstance():**

```
value = [1, 2, 3]print(isinstance(value, list))
```

Output:

```
True
```

# **4. TESTING**

### **Q36. What is SDLC? Explain its stages.**

SDLC stands for **Software Development Life Cycle**.

It describes the complete process of developing software.

Common stages:

**1. Requirement Gathering**

- Understand customer requirements.
- Identify functional and non-functional requirements.

**2. Planning**

- Estimate time, resources and cost.
- Define project scope.

**3. Design**

\- Prepare the software architecture and design.

**4. Development**

\- Developers write the code.

**5. Testing**

\- Testers verify functionality and identify defects.

**6. Deployment**

\- Software is released to the production environment.

**7. Maintenance**

- Fix defects.
- Improve functionality.
- Provide support.

The exact grouping of SDLC stages can differ between organizations.

### **Q37. What is STLC? Explain its stages.**

STLC stands for **Software Testing Life Cycle**.

It describes the activities performed by the testing team.

Common stages:

**1. Requirement Analysis**

- Understand requirements.
- Identify testable requirements.
- Clarify ambiguities.

**2. Test Planning**

\- Define test strategy, scope, effort and resources.

**3. Test Case Design**

- Prepare test scenarios and test cases.
- Identify test data.

**4. Test Environment Setup**

\- Prepare required hardware, software and configurations.

**5. Test Execution**

- Execute test cases.
- Record actual results.
- Report defects.

**6. Test Cycle Closure**

- Prepare test summary.
- Analyse results.
- Document lessons learned.

These stages can overlap depending on the project methodology.

### **Q38. What is the difference between White Box, Black Box and Grey Box Testing?**

**White Box Testing:**

- Tests internal code structure and logic.
- Requires knowledge of implementation.
- Commonly performed by developers or specialised testers.

**Black Box Testing:**

- Tests functionality without requiring knowledge of internal code.
- Validates input/output behavior against requirements.

**Grey Box Testing:**

\- Combines black-box testing with partial knowledge of internal design or implementation.

| White Box                           | Black Box                           | Grey Box                                            |
| ----------------------------------- | ----------------------------------- | --------------------------------------------------- |
| Internal code knowledge             | No internal code knowledge required | Partial internal knowledge                          |
| Focus on code logic                 | Focus on functionality              | Focus on interface and internal behavior            |
| Examples: statement/branch coverage | Examples: functional testing        | Examples: testing with knowledge of database/schema |

### **Q39. What is Equivalence Partitioning?**

Equivalence Partitioning is a black-box test design technique.

It divides the input domain into groups called equivalence partitions.

Each group is expected to behave similarly.

Example:

Suppose a firmware revision must contain exactly eight uppercase alphanumeric characters.

Valid partition:

\- Eight uppercase alphanumeric characters.

Invalid partitions:

- Fewer than eight characters.
- More than eight characters.
- Lowercase characters.
- Special characters.
- Empty input.

Example test values:

| Partition         | Test value  | Expected |
| ----------------- | ----------- | -------- |
| Valid             | `ABC12345`  | Accepted |
| Too short         | `ABC1234`   | Rejected |
| Too long          | `ABC123456` | Rejected |
| Lowercase         | `abc12345`  | Rejected |
| Special character | `ABC1234!`  | Rejected |

### **Q40. What is Boundary Value Analysis?**

Boundary Value Analysis tests values at and around the boundaries of valid input ranges.

Example:

Suppose a password must contain 8 to 15 characters.

Important test values:

| Test               | Input length |
| ------------------ | ------------ |
| Below minimum      | 7            |
| Minimum            | 8            |
| Just above minimum | 9            |
| Just below maximum | 14           |
| Maximum            | 15           |
| Above maximum      | 16           |

Boundary testing helps identify errors that occur at minimum and maximum limits.

### **Q41. What is Error Guessing?**

Error Guessing is a test design technique based on tester experience and knowledge of common failure patterns.

The tester predicts possible defects and creates test cases to expose them.

Example:

For an NVMe drive:

- Remove the drive during a supported hot-plug operation.
- Interrupt power during a controlled power-loss test.
- Use an unsupported firmware image in an isolated test environment.
- Test invalid namespace configuration.
- Test maximum supported queue depth.

The test ideas are derived from experience rather than a formal mathematical model.

### **Q42. What is RTM?**

RTM stands for **Requirement Traceability Matrix**.

It maps requirements to their related test cases and execution results.

Purpose:

- Verify requirement coverage.
- Identify missing test cases.
- Track execution status.
- Support impact analysis.
- Identify untested requirements.

Example:

| Requirement ID | Requirement     | Test Cases   | Status       |
| -------------- | --------------- | ------------ | ------------ |
| REQ-01         | NVMe detection  | TC-01, TC-02 | Pass         |
| REQ-02         | Firmware update | TC-03, TC-04 | Fail         |
| REQ-03         | Drive health    | TC-05        | Not Executed |

RTM can provide forward and backward traceability.

### **Q43. What are Entry Criteria and Exit Criteria?**

**Entry Criteria** define the conditions that must be satisfied before testing begins.

Examples:

- Build received.
- Installation completed.
- Test environment ready.
- Requirements available.
- Test cases prepared.

**Exit Criteria** define the conditions that must be satisfied before testing is considered complete.

Examples:

- Planned test cases executed.
- Critical test cases passed.
- Critical defects resolved or formally accepted.
- Required test coverage achieved.
- Test report completed.

Entry and exit criteria depend on project and release requirements.

### **Q44. What is the Waterfall Model?**

The Waterfall Model is a sequential software-development model.

One phase is generally completed before moving to the next.

Typical phases:

```
Requirements
     |
Design
     |
Development
     |
Testing
     |
Deployment
     |
Maintenance
```

Advantages:

- Structured approach.
- Clear documentation.
- Easier to plan when requirements are stable.

Disadvantages:

- Changes can be expensive.
- Testing may occur relatively late.
- Less flexible when requirements change frequently.

### **Q45. What is the V-Model?**

The V-Model is a development model in which development activities are associated with corresponding testing levels.

Simplified relationship:

```
Requirements          Acceptance Testing
      \                     /
   System Design       System Testing
        \                 /
   Architecture      Integration Testing
          \             /
     Module Design  Unit Testing
             \     /
              Coding
```

The left side represents specification and design.

The right side represents corresponding test levels.

Advantages:

- Testing is planned early.
- Clear relationship between requirements and tests.
- Supports traceability.

Limitation:

\- Less flexible when requirements change frequently.

### **Q46. What is the difference between Waterfall and the V-Model?**

| Waterfall                              | V-Model                                                |
| -------------------------------------- | ------------------------------------------------------ |
| Sequential development model           | Sequential model with corresponding testing activities |
| Testing is often a later phase         | Test planning starts during requirement/design stages  |
| Emphasizes progression through phases  | Emphasizes verification and validation relationships   |
| Less explicit development-test pairing | Clearer development-test pairing                       |

### **Q47. Explain Scrum Terminology.**

**Scrum:** A framework for managing complex work through short iterations called Sprints.

**Scrum Master:** Helps the team understand Scrum, removes impediments and supports effective use of the framework.

**Product Owner:** Responsible for maximizing product value and managing the Product Backlog.

**Sprint:** A fixed-length period in which the team works toward a Sprint Goal.

**Epic:** A large body of work that can be broken into smaller user stories.

**User Story:** A requirement described from the user's perspective.

**Subtask:** A smaller work item created to complete a larger task or story.

**Story Points:** Relative estimates of effort, complexity and uncertainty.

**Product Backlog:** The ordered list of product work.

**Sprint Backlog:** The selected Product Backlog items and plan for the current Sprint.

**Daily Scrum:** A short daily event for the Developers to inspect progress and adapt their plan.

**Sprint Review:** The team and stakeholders inspect the Sprint outcome and discuss future adaptations.

**Sprint Retrospective:** The team identifies ways to improve quality and effectiveness.

### **Q48. What is Performance Testing?**

Performance Testing evaluates how a system behaves under a given workload.

It measures:

- Response time.
- Throughput.
- Resource utilization.
- Stability.
- Scalability.

Common types:

**Load Testing:** Checks behavior under expected or specified workload.

**Stress Testing:** Pushes the system beyond expected limits to identify breaking points and failure behavior.

**Scalability Testing:** Checks how performance changes as workload or resources increase.

Example:

A storage system may be tested at increasing queue depths and read/write workload levels to measure IOPS, throughput and latency.

### **Q49. What is Security Testing?**

Security Testing identifies vulnerabilities and verifies whether a system protects data and resources.

Important security areas:

- Authentication.
- Authorization.
- Access control.
- Data confidentiality.
- Data integrity.
- Availability.
- Encryption.
- Input validation.
- Audit logging.
- Secure configuration.

Example:

For a storage management interface, security testing may include:

- Invalid login attempts.
- Role-based access checks.
- Unauthorized API requests.
- Session handling.
- TLS configuration.
- Sensitive information exposure.

Security tests must be performed within an authorized test environment.

# **5. VIRTUALIZATION**

### **Q50. Explain common Virtual Machine file extensions in VMware ESXi.**

| File             | Purpose                                       |
| ---------------- | --------------------------------------------- |
| `.vmx`           | VM configuration file                         |
| `.vmdk`          | Virtual disk descriptor or disk metadata      |
| `-flat.vmdk`     | Common virtual disk data extent               |
| `-delta.vmdk`    | Snapshot delta disk in certain formats        |
| `-sesparse.vmdk` | Snapshot-related sparse disk format           |
| `.vmsd`          | Snapshot metadata                             |
| `.vmsn`          | Snapshot state file; may contain memory state |
| `.vmem`          | VM memory backing file                        |
| `.vswp`          | VM memory swap file                           |
| `.nvram`         | VM firmware settings                          |
| `.log`           | VM log file                                   |
| `.vmxf`          | Additional VM configuration information       |

Important distinctions:

- `.vmx` describes VM configuration.
- `.vmdk` represents virtual disk structure and data.
- `.vmsd` records snapshot metadata.
- `.vmsn` stores snapshot state.
- `.vmem` is associated with memory backing.
- `.vswp` is a VM swap file used by ESXi.

The exact files present depend on VM state, disk format, snapshot state and configuration. .

### **Q51. Explain VMware ESXi Architecture in detail.**

VMware ESXi is a Type 1 bare-metal hypervisor installed directly on physical server hardware.

Important components:

**1. VMkernel**

- The core virtualization kernel.
- Manages CPU scheduling.
- Manages memory.
- Handles storage and networking.
- Supports VM execution.

**2. Virtual Machines**

- Run guest operating systems.
- Receive virtual CPU, memory, storage and network devices.

**3. VMX Process**

- Supports individual VM execution.
- Manages VM-specific operations and interactions with virtual devices.

**4. Management Agents**

- `hostd` manages ESXi host and VM operations.
- `vpxa` supports communication between ESXi and vCenter.

**5. Virtual Networking**

- Uses virtual switches and VMkernel network interfaces.
- Connects VMs and host services to networks.

**6. Storage Stack**

- Provides access to datastores and VM virtual disks.
- Supports local and shared storage technologies.

Simplified architecture:

```
+---------------------------+
| VM 1       | VM 2         |
| Guest OS   | Guest OS     |
+---------------------------+
|       VMX / VM Services   |
+---------------------------+
|          VMkernel         |
| CPU | Memory | Storage    |
| Networking | Scheduling   |
+---------------------------+
|       Physical Hardware   |
+---------------------------+
```

### **Q52. What is the difference between ESXi 7.0 and ESXi 8.0?**

Both are Type 1 hypervisors, but ESXi 8.0 introduced newer hardware support, virtualization enhancements and security capabilities.

| Feature                | ESXi 7.0                                                       | ESXi 8.0                                                  |
| ---------------------- | -------------------------------------------------------------- | --------------------------------------------------------- |
| Release generation     | Earlier vSphere 7                                              | Later vSphere 8                                           |
| Virtual hardware       | Up to version 19 on supported 7.0 updates                      | Version 20 introduced; version 21 supported with 8.0 U2   |
| DPU support            | No equivalent vSphere 8 Distributed Services Engine capability | Supports DPU-based workload offload                       |
| Security enhancements  | Existing Secure Boot and TPM capabilities                      | Newer security enhancements; TPM 1.2 support discontinued |
| CPU topology           | Older VM topology model                                        | Enhanced virtual topology controls                        |
| Hardware compatibility | Earlier certified hardware                                     | Newer certified hardware                                  |

vSphere 8 introduced the **vSphere Distributed Services Engine**, allowing supported network services to be offloaded to Data Processing Units (DPUs). [ESXi 8 new features](https://www.dell.com/support/manuals/en-ie/vmware-esxi-8.x/vmware_8.x_rn_pub/new-features?guid=guid-e102e86f-7261-4c13-8c0e-29b0912308ff\&lang=en-us\&utm_source=chatgpt.com).

VM hardware versions are important:

- ESXi 7.0 initial release: version 17.
- ESXi 7.0 U2: version 19.
- ESXi 8.0: version 20.
- ESXi 8.0 U2: version 21.

A VM with newer virtual hardware may not run on an older ESXi host. Hardware compatibility must be checked before migration or upgrade. [Broadcom: VM hardware compatibility](https://knowledge.broadcom.com/external/article?legacyId=1003746\&utm_source=chatgpt.com).

### **Q53. What is a VMware Cluster? How do you configure one?**

A VMware cluster is a logical group of ESXi hosts managed through vCenter.

A typical cluster configuration workflow:

1. Install and configure compatible ESXi hosts.
2. Configure management networking.
3. Configure vMotion networking.
4. Prepare shared storage where required.
5. Install or deploy vCenter Server.
6. Create a data center in vCenter.
7. Create a cluster.
8. Add the ESXi hosts.
9. Configure networking consistency.
10. Configure shared storage access.
11. Enable HA if required.
12. Enable DRS if required.
13. Configure admission control and resource policies.
14. Verify cluster health.

A cluster enables centralized resource and availability management.

### **Q54. Explain VMware HA configuration in more detail.**

HA provides VM restart capability after eligible ESXi host failures.

Important configuration areas:

**1. HA Enablement**

- Enable vSphere HA at cluster level.
- Deploy/configure FDM agents on hosts.

**2. Host Monitoring**

\- Monitor ESXi host availability using heartbeats.

**3. Datastore Heartbeating**

\- Use supported shared datastores to help distinguish host failure from management-network partition scenarios.

**4. Admission Control**

- Reserve enough cluster resources for the configured failure tolerance.
- Prevents excessive VM placement that would make the selected failure capacity unavailable.

**5. VM Restart Priority**

\- Determines restart priority of affected VMs.

**6. Host Isolation Response**

\- Defines what a host should do when it loses network connectivity to the HA cluster but may still be running.

**7. VM Monitoring**

\- Can monitor VM or application heartbeats when supported and configured.

**8. Verification**

- Check HA agent status.
- Check cluster health.
- Perform a controlled failure test in a lab environment.

HA is designed to restart VMs; it does not provide uninterrupted execution like FT.

### **Q55. Explain VMware FT requirements in more detail.**

Fault Tolerance maintains primary and secondary VM instances on different ESXi hosts.

Common requirements include:

1. Compatible ESXi hosts.
2. Compatible CPU and VM configurations.
3. Shared storage accessible to participating hosts.
4. Dedicated or suitably provisioned FT logging network connectivity.
5. Sufficient CPU and memory resources.
6. Supported VM hardware version and guest configuration.
7. Appropriate vCenter and licensing support.
8. Network and storage redundancy.

Working:

1. Primary VM runs on the source host.
2. Secondary VM runs on another host.
3. VM execution state is synchronized.
4. If the primary host fails, the secondary takes over.
5. A new secondary is created to restore redundancy.

FT limits and supported VM configurations depend on the vSphere release, hardware, licensing and configuration. I would check the exact Compatibility Guide rather than quote a universal maximum.

### **Q56. Explain VMware VM Resource Management.**

VMware manages VM resources through resource allocation and scheduling.

Important concepts:

**1. Shares**

- Relative priority when resources are contended.
- Higher shares receive a greater proportion of available resources.

**2. Reservation**

\- Guarantees a specified amount of resource capacity.

**3. Limit**

\- Restricts the maximum resource consumption.

**4. CPU Scheduling**

\- Hypervisor schedules vCPU execution on physical CPU resources.

**5. Memory Management**

- Allocates and manages physical memory for VMs.
- May use memory reclamation methods under pressure.

**6. NUMA**

\- Places VM memory and CPU resources with awareness of NUMA topology.

**7. Resource Pools**

\- Group VMs and provide hierarchical resource allocation.

Important distinction:

- Reservation = minimum guaranteed resource.
- Limit = maximum permitted resource.
- Shares = relative priority during contention.

A configured limit can restrict performance even when the physical host has unused resources.

# **6. LINUX**

### **Q57. Explain the Linux Filesystem Hierarchy.**

Linux uses a hierarchical directory structure starting from the root directory `/`.

Important directories:

| Directory | Purpose                                                                  |
| --------- | ------------------------------------------------------------------------ |
| `/`       | Root of the filesystem hierarchy                                         |
| `/root`   | Root user's home directory                                               |
| `/home`   | Regular users' home directories                                          |
| `/etc`    | System configuration files                                               |
| `/boot`   | Bootloader files and kernel images                                       |
| `/bin`    | Essential user commands (often merged into `/usr/bin`)                   |
| `/sbin`   | Essential system administration commands (often merged into `/usr/sbin`) |
| `/usr`    | User applications, libraries and shared data                             |
| `/var`    | Variable data such as logs and caches                                    |
| `/dev`    | Device files                                                             |
| `/proc`   | Process and kernel information                                           |
| `/sys`    | Kernel and device information                                            |
| `/tmp`    | Temporary files                                                          |
| `/run`    | Runtime system information                                               |
| `/opt`    | Optional software                                                        |
| `/mnt`    | Temporary mount point                                                    |
| `/media`  | Removable media mount locations                                          |
| `/lib`    | Essential shared libraries (often merged into `/usr/lib`)                |

Important log directory:

```
/var/log
```

Important configuration directory:

```
/etc
```

### **Q58. What is the difference between a Soft Link and Hard Link?**

**Soft Link (Symbolic Link):**

- Points to another file or directory by its path.
- Has its own inode.
- Can cross filesystem boundaries.
- Can become broken if the target is removed or moved.
- Can link to directories.

**Hard Link:**

- Another directory entry referring to the same inode.
- Shares the same underlying file data.
- Cannot normally cross filesystem boundaries.
- Cannot normally be created for directories by ordinary users.
- Remains accessible even if the original filename is deleted, as long as another hard link exists.

| Soft Link                      | Hard Link                                |
| ------------------------------ | ---------------------------------------- |
| References a pathname          | References the same inode                |
| Different inode                | Same inode                               |
| Cross-filesystem link possible | Same filesystem only                     |
| Can link directories           | Normally restricted to regular files     |
| Can become broken              | Remains valid while any hard link exists |

Create a soft link:

```
ln -s file.txt softlink.txt
```

Create a hard link:

```
ln file.txt hardlink.txt
```

Check inode:

```
ls -li
```

### **Q59. Explain Advanced Linux File Permissions.**

Linux uses three basic permissions:

- Read (`r`)
- Write (`w`)
- Execute (`x`)

They apply to:

- Owner.
- Group.
- Others.

Advanced permission features include:

**1. SUID — Set User ID**

For executable files, runs the program with the file owner's effective UID.

Example:

```
chmod u+s file
```

**2. SGID — Set Group ID**

For executable files, runs with the file's group identity.

On directories, new entries commonly inherit the directory's group.

```
chmod g+s directory
```

**3. Sticky Bit**

On directories, restricts deletion or renaming of entries so that normally only the file owner, directory owner or root can remove them.

Commonly used on `/tmp`.

```
chmod +t directory
```

**4. ACL — Access Control List**

Provides more granular permissions for individual users and groups.

View ACL:

```
getfacl file.txt
```

Set ACL:

```
setfacl -m u:user1:rwx file.txt
```

**5. umask**

Defines the default permissions removed from newly created files and directories.

Check:

```
umask
```

Example:

```
umask 022
```

The execute bit on a directory permits traversal/search, not execution of the directory as a program.

### **Q60. What is Service Management in Linux?**

A service is a background process or system component that provides functionality.

Examples:

- SSH service.
- Network service.
- Firewall service.
- Multipath service.

Modern RHEL systems use systemd for service management.

Common commands:

**Check status:**

```
systemctl status sshd
```

**Start service:**

```
systemctl start sshd
```

**Stop service:**

```
systemctl stop sshd
```

**Restart service:**

```
systemctl restart sshd
```

**Reload configuration where supported:**

```
systemctl reload sshd
```

**Enable at boot:**

```
systemctl enable sshd
```

**Disable at boot:**

```
systemctl disable sshd
```

**List running services:**

```
systemctl list-units --type=service --state=running
```

### **Q61. What are Linux Run Levels and Systemd Targets?**

Traditional SysV runlevels represent operating-system operating states.

Common runlevels:

| Runlevel | Traditional purpose                |
| -------- | ---------------------------------- |
| 0        | Halt / Power off                   |
| 1        | Single-user / Rescue               |
| 2        | Multi-user, distribution-dependent |
| 3        | Multi-user text mode               |
| 4        | Often unused or custom             |
| 5        | Multi-user graphical mode          |
| 6        | Reboot                             |

Modern Linux systems commonly use systemd targets instead.

| Systemd Target      | Purpose                   |
| ------------------- | ------------------------- |
| `poweroff.target`   | Shut down                 |
| `rescue.target`     | Rescue mode               |
| `multi-user.target` | Multi-user text mode      |
| `graphical.target`  | Graphical multi-user mode |
| `reboot.target`     | Reboot                    |

Check default target:

```
systemctl get-default
```

Change default target:

```
systemctl set-default multi-user.target
```

Switch target now:

```
systemctl isolate multi-user.target
```

The old runlevel model is retained for compatibility, but systemd targets are the modern mechanism.

### **Q62. Which Linux Logs are important for troubleshooting?**

Important log files include:

| File / Command      | Purpose                                                      |
| ------------------- | ------------------------------------------------------------ |
| `/var/log/messages` | General system messages on RHEL systems where configured     |
| `/var/log/secure`   | Authentication and security-related messages                 |
| `/var/log/boot.log` | Boot messages where configured                               |
| `/var/log/dmesg`    | Kernel ring-buffer messages saved to a file where configured |
| `dmesg`             | Displays kernel ring-buffer messages                         |
| `journalctl`        | Reads the systemd journal                                    |

Useful commands:

**View kernel messages:**

```
dmesg
```

**View current boot logs:**

```
journalctl -b
```

**View errors:**

```
journalctl -p err
```

**View service logs:**

```
journalctl -u sshd
```

**View previous boot logs:**

```
journalctl -b -1
```

For storage troubleshooting, I look for:

- Device initialization errors.
- Link resets.
- I/O timeouts.
- Controller errors.
- Media errors.
- Driver failures.
- Filesystem errors.

The availability of individual files such as `/var/log/messages` depends on the logging configuration. Systemd journal may be the primary source of logs on a particular system.

### **Q63. What is a Linux Kernel Module?**

A kernel module is code that can be loaded into or removed from the Linux kernel.

It provides functionality such as:

- Device drivers.
- Filesystem support.
- Network functionality.
- Other kernel features.

Examples include storage controller and network drivers.

Common commands:

**List loaded modules:**

```
lsmod
```

**Get module information:**

```
modinfo nvme
```

**Load a module with dependencies:**

```
modprobe nvme
```

**Unload a module using modprobe:**

```
modprobe -r module_name
```

**Load a module directly:**

```
insmod module_name.ko
```

**Unload a module directly:**

```
rmmod module_name
```

### **Q64. What is the difference between insmod and modprobe?**

| insmod                                      | modprobe                                           |
| ------------------------------------------- | -------------------------------------------------- |
| Directly inserts a module                   | Loads a module using module-management information |
| Does not automatically resolve dependencies | Resolves and loads dependencies                    |
| Requires a module file path                 | Usually uses module name                           |
| Lower-level operation                       | Higher-level module management                     |

Example:

```
insmod ./example.ko
```

```
modprobe example
```

`modprobe` is generally preferred for normal module management.

### **Q65. What are some additional useful Linux commands?**

| Command       | Purpose                                   |
| ------------- | ----------------------------------------- |
| `tar`         | Create or extract archives                |
| `gzip`        | Compress files                            |
| `zip`         | Create ZIP archives                       |
| `unzip`       | Extract ZIP archives                      |
| `wget`        | Download files                            |
| `curl`        | Transfer data using URLs                  |
| `uptime`      | Show system uptime and load averages      |
| `date`        | Display system date and time              |
| `uname -a`    | Display kernel and system information     |
| `hostnamectl` | Display or configure hostname information |
| `free -h`     | Show memory usage                         |
| `df -h`       | Show filesystem capacity                  |
| `ss -tulnp`   | Show network sockets and listening ports  |
| `ip addr`     | Show network addresses                    |
| `ip route`    | Show routing table                        |
| `crontab -e`  | Edit user cron jobs                       |
| `man`         | Open command manual pages                 |

Examples:

Create an archive:

```
tar -cvf backup.tar /data
```

Extract:

```
tar -xvf backup.tar
```

Download:

```
wget https://example.com/file.iso
```

View system uptime:

```
uptime
```

View kernel:

```
uname -r
```

### **Q66. What is Crontab?**

Crontab is used to schedule commands or scripts to run automatically at specific times.

Edit a user's crontab:

```
crontab -e
```

List scheduled jobs:

```
crontab -l
```

Crontab format:

```
* * * * * command
| | | | |
| | | | +--- Day of week
| | | +----- Month
| | +------- Day of month
| +--------- Hour
+----------- Minute
```

Example: Run a script every day at 10:00 AM:

```
0 10 * * * /home/user/backup.sh
```

Example: Run every five minutes:

```
*/5 * * * * /home/user/check_storage.sh
```

# **7. GIT**

### **Q67. What is Git? What is a Git Repository?**

Git is a distributed version-control system used to track changes in files and manage software development.

A Git Repository stores:

- Project files.
- Commit history.
- Branch information.
- Version history.
- Configuration and metadata.

There are two common repository locations:

**Local Repository:**

- Stored on the developer's computer.
- Used for local changes and commits.

**Remote Repository:**

- Hosted on services such as GitHub, GitLab or Bitbucket.
- Used for collaboration and sharing changes.

### **Q68. What are important Git commands?**

| Command         | Purpose                            |
| --------------- | ---------------------------------- |
| `git init`      | Initialize a repository            |
| `git clone`     | Copy a remote repository           |
| `git status`    | Check working-tree status          |
| `git add`       | Stage changes                      |
| `git commit`    | Save staged changes in history     |
| `git log`       | View commit history                |
| `git diff`      | View differences                   |
| `git branch`    | List or manage branches            |
| `git switch`    | Switch branches                    |
| `git checkout`  | Switch branches or restore files   |
| `git merge`     | Merge branches                     |
| `git fetch`     | Download remote changes            |
| `git pull`      | Fetch and integrate remote changes |
| `git push`      | Send local commits to a remote     |
| `git remote -v` | Display configured remotes         |

### **Q69. What is the difference between Git Push and Git Pull?**

**Git Push:**

- Sends local commits to a remote repository.
- Updates the remote branch.

```
git push origin main
```

**Git Pull:**

- Fetches remote changes.
- Integrates those changes into the current local branch.
- Usually uses merge or rebase behavior according to configuration.

```
git pull origin main
```

| Push                     | Pull                             |
| ------------------------ | -------------------------------- |
| Local to remote          | Remote to local                  |
| Uploads commits          | Downloads and integrates changes |
| Used to share local work | Used to update local work        |

### **Q70. What is Git Merge?**

Git Merge combines changes from one branch into another.

Example:

```
git switch main
git merge feature
```

This merges changes from `feature` into the current `main` branch.

Git may perform:

- Fast-forward merge.
- Three-way merge.
- Merge requiring conflict resolution.

### **Q71. Explain a Basic Git Branching Workflow.**

A typical workflow:

**1. Clone repository:**

```
git clone https://github.com/user/storage-project.git
```

**2. Enter repository:**

```
cd storage-project
```

**3. Check status:**

```
git status
```

**4. Create a feature branch:**

```
git switch -c nvme-validation
```

**5. Modify project files.**

**6. Stage changes:**

```
git add .
```

**7. Commit changes:**

```
git commit -m "Add NVMe validation tests"
```

**8. Push branch:**

```
git push -u origin nvme-validation
```

**9. Create a Pull Request** on GitHub/GitLab.

**10. After review and approval, merge the feature branch into the main branch.**

Git keeps the project history and allows developers to collaborate without directly overwriting one another's work. [GitHub: About Git](https://github.com/github/docs/blob/main/content/get-started/using-git/about-git.md?utm_source=chatgpt.com).

# **8. VERSION AWARENESS**

### **Q72. What is the current Ubuntu version?**

As of **9 December 2026**:

- Latest standard Ubuntu release: **Ubuntu 26.10 — Stonking Stingray**, released 15 October 2026.
- Latest LTS release: **Ubuntu 26.04.1 LTS — Resolute Raccoon**, released 27 August 2026.
- Ubuntu 24.04 LTS remains another supported LTS release.

For enterprise/server environments, LTS releases are generally preferred when long-term stability and support are the priority.

Verify installed version:

```
cat /etc/os-release
```

Or:

```
lsb_release -a
```

Ubuntu publishes the current release list and support lifecycle on its official release page. [Ubuntu: List of Releases](https://wiki.ubuntu.com/Releases?utm_source=chatgpt.com) [Ubuntu: Latest LTS](https://ubuntu.com/download/desktop?pubDate=20261201\&utm_source=chatgpt.com).

### **Q73. What is the current Red Hat Enterprise Linux version?**

As of **9 December 2026**:

- Latest major-version stream: **RHEL 10.3**, released 10 November 2026.
- Latest RHEL 9 minor release: **RHEL 9.9**, released 10 November 2026.

RHEL 9 and RHEL 10 are separate major-version streams. An organization may continue using RHEL 9 because of application, driver, hardware or compatibility requirements even when RHEL 10 is available.

Check installed version:

```
cat /etc/redhat-release
```

Check kernel version:

```
uname -r
```

`uname -r` identifies the running kernel, not the complete RHEL release number. [Red Hat: RHEL Release Dates](https://api.access.redhat.com/articles/red-hat-enterprise-linux-release-dates?utm_source=chatgpt.com).

### **Q74. Explain the ESXi 7.0, ESXi 8.0 and newer vSphere versions.**

**ESXi 7.0:**

- Earlier enterprise hypervisor generation.
- Supports virtual hardware versions up to 19 on supported 7.0 updates.
- General Support ended on 2 October 2025.

**ESXi 8.0:**

- Introduced virtual hardware version 20.
- Supports newer hardware and virtualization capabilities.
- Introduced the vSphere Distributed Services Engine for supported DPU offload.
- General Support ends on 11 October 2027.

**vSphere 9.x:**

- Newer generation after vSphere 8.
- Version 9.0 was released in June 2025.
- vSphere 9.1 was released in May 2026.
- Broadcom's knowledge base references ESXi 9.1.1 fixes in 2026.

Important VM hardware compatibility:

| ESXi generation          | Virtual hardware |
| ------------------------ | ---------------- |
| ESXi 7.0 initial release | Version 17       |
| ESXi 7.0 U2              | Version 19       |
| ESXi 8.0                 | Version 20       |
| ESXi 8.0 U2              | Version 21       |
| ESXi 9.0                 | Version 22       |

A newer VM hardware version is not automatically supported by older ESXi hosts.

For example, ESXi 7 hosts do not support VM hardware version 20 or higher. [Broadcom: ESXi 7 lifecycle](https://knowledge.broadcom.com/external/article/415405/end-of-general-support-for-vsphere-70.html?utm_source=chatgpt.com) [Broadcom: ESXi 8 lifecycle](https://knowledge.broadcom.com/external/article/460570/vsphere-80-%E3%81%AE-end-of-general-support-%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6.html?utm_source=chatgpt.com) [Broadcom: VM hardware versions](https://knowledge.broadcom.com/external/article?legacyId=1003746\&utm_source=chatgpt.com) [Broadcom: ESXi 9.1.1 issue resolution](https://knowledge.broadcom.com/external/article/457159?utm_source=chatgpt.com).

### **Q75. What are Platform-Specific Firmware Versions? How do you verify them?**

Firmware versions are specific to the server model and individual hardware components.

There is no single firmware version for an entire server.

Examples of components with their own firmware:

| Component            | Firmware information                        |
| -------------------- | ------------------------------------------- |
| Motherboard          | BIOS/UEFI version                           |
| BMC                  | iDRAC/iLO/BMC firmware                      |
| CPLD                 | CPLD version                                |
| RAID Controller      | Controller firmware                         |
| HBA                  | HBA firmware                                |
| NIC                  | NIC firmware                                |
| NVMe SSD             | NVMe firmware revision                      |
| SAS/SATA Drive       | Drive firmware revision                     |
| Backplane / Expander | Platform-specific firmware where applicable |

Useful commands:

**BIOS information:**

```
dmidecode -t bios
```

**BMC information:**

```
ipmitool mc info
```

**NVMe firmware revision:**

```
nvme id ctrl /dev/nvme0
```

Check the `fr` field.

**SATA/SAS drive information where supported:**

```
smartctl -i /dev/sdX
```

**NIC driver information:**

```
ethtool -i eth0
```

Before an update, verify:

1. Server model.
2. Component model.
3. Current firmware revision.
4. Target firmware revision.
5. Hardware and OS compatibility.
6. Release notes.
7. Required update order.
8. Required reset or reboot behavior.
9. Recovery procedure.

Firmware versions must always be checked against the manufacturer's compatibility matrix and release notes. A version suitable for one server generation may not be suitable for another.

**END OF PRIORITY 3 — B.**


