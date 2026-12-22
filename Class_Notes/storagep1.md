# STORAGE — PRIORITY 1 (25 QUESTIONS)

## Q1. What is Storage? Explain Primary Storage, Secondary Storage, Local Storage and Remote Storage.

Storage is the technology used to store digital data so that it can be accessed and used whenever required.

In a computer or server environment, storage holds operating systems, application files, databases, user data, logs and other information.

### 1. Primary Storage

Primary storage refers to memory that is directly accessible by the CPU.

Examples include:
- CPU Registers.
- Cache Memory.
- RAM (Random Access Memory).

Primary storage provides fast access to data and instructions currently required for processing.

RAM is volatile memory, meaning its contents are normally lost when power is removed.

### 2. Secondary Storage

Secondary storage provides persistent storage for data and applications.

Examples include:
- HDD.
- SATA SSD.
- SAS SSD.
- NVMe SSD.

Unlike RAM, secondary storage retains data even after the system is powered off.

### 3. Local Storage

Local storage refers to storage devices directly attached to or installed within a server.

Examples include:
- Internal SATA SSD connected through a SATA controller.
- SAS SSD connected through a SAS HBA.
- NVMe SSD connected through PCIe.
- Directly attached JBOD enclosure.

### 4. Remote Storage

Remote storage refers to storage accessed by a server through a network rather than through a direct local connection.

Examples include:

- SAN (Storage Area Network): Provides remote block-level storage using technologies such as Fibre Channel and iSCSI.
- NAS (Network Attached Storage): Provides remote file-level storage using protocols such as NFS and SMB.
- NVMe over Fabrics: Provides remote NVMe storage access through supported network transports.

### Important Difference

Primary versus Secondary describes the role of storage in the memory hierarchy.

Local versus Remote describes how storage is connected and accessed.

For example, an NVMe SSD installed in a server is both secondary storage and local storage.


---

## Q2. What is RAID? Why do we use RAID?

RAID stands for Redundant Array of Independent Disks.

RAID is a storage technology that combines multiple physical drives into a logical storage arrangement to achieve different combinations of performance, capacity and fault tolerance.

We use RAID for four main reasons:

### 1. Performance

RAID can improve read and write performance by distributing I/O operations across multiple drives and enabling parallel operations, depending on the RAID level.

For example, RAID 0 uses striping to distribute data across multiple drives, allowing parallel I/O operations.

### 2. Redundancy

RAID provides redundancy against supported drive failures.

For example:
- RAID 1 uses mirroring.
- RAID 5 uses distributed parity.
- RAID 6 uses dual distributed parity.

These RAID levels allow data to be accessed or reconstructed after supported drive failures.

### 3. Capacity

RAID combines the capacity of multiple physical drives into a logical storage arrangement.

The usable capacity depends on the RAID level and the number and size of the drives.

### 4. Availability

RAID helps maintain storage availability even when supported drive failures occur.

For example, RAID 5 can tolerate one drive failure. Even when one drive fails, the array can continue serving I/O in a degraded state using the surviving drives and parity information.

Therefore, RAID improves storage performance, provides redundancy, combines storage capacity and helps maintain data availability.

Important: RAID is not a backup solution. It does not protect against every form of data loss, such as accidental deletion, malware or site-level disasters.


---

## Q3. Explain RAID 0, RAID 1, RAID 5 and RAID 6. What are their main characteristics?

### 1. RAID 0 — Striping

RAID 0 is a non-redundant RAID level that requires a minimum of two drives.

It uses block-level striping, where data is divided into blocks and distributed across multiple physical drives in the RAID group.

It improves read and write performance by enabling parallel I/O operations across multiple drives.

However, RAID 0 does not provide redundancy or fault tolerance. If any member drive fails, the entire RAID 0 array becomes inaccessible because parts of the data may be lost.

### 2. RAID 1 — Mirroring

RAID 1 is a redundant RAID level that requires a minimum of two drives for a two-drive mirror.

It uses mirroring, where identical data is maintained across the mirror drives.

It provides redundancy because a two-drive mirror can tolerate one drive failure. Even if one drive fails, the system can continue accessing data from the surviving drive.

RAID 1 can provide improved read performance because read requests may be served by either mirror member, depending on the controller implementation.

For write operations, identical data must be written to all mirror members. Therefore, RAID 1 does not guarantee increased write throughput.

### 3. RAID 5 — Striping with Distributed Parity

RAID 5 is a redundant RAID level that requires a minimum of three drives.

It uses block-level striping with distributed parity, where data blocks and parity blocks are distributed across all drives in the RAID group.

Parity is generally calculated using the XOR operation.

RAID 5 can tolerate one drive failure.

If a drive fails, the RAID controller uses the surviving data blocks and parity information to reconstruct the missing data. The array continues operating in a degraded state until redundancy is restored.

One important characteristic of RAID 5 is its partial-stripe write penalty.

A conventional read-modify-write operation requires four I/O operations:
- Read old data.
- Read old parity.
- Write new data.
- Write new parity.

Full-stripe writes can avoid reading the old data and parity before calculating the new parity.

RAID 5 provides good read performance through parallel operations, but small random writes can be affected by the parity write penalty.

### 4. RAID 6 — Striping with Dual Distributed Parity

RAID 6 is a redundant RAID level that requires a minimum of four drives.

It uses block-level striping with dual distributed parity, where data blocks and two independent parity values, called P and Q, are distributed across all drives in the RAID group.

P parity is calculated using the XOR operation, whereas Q parity uses Reed-Solomon-style coding based on Galois Field arithmetic.

RAID 6 can tolerate two simultaneous drive failures.

If two drives fail, the RAID controller uses the surviving data and the two parity values to reconstruct the missing information.

It provides good read performance because data is distributed across multiple drives, allowing parallel read operations.

However, small partial-stripe writes involve additional parity calculations and I/O operations.

A conventional read-modify-write operation requires six I/O operations:
- Read old data.
- Read old P parity.
- Read old Q parity.
- Write new data.
- Write new P parity.
- Write new Q parity.

Full-stripe writes can avoid reading the old data and parity because the controller calculates new parity using the complete stripe.

RAID 6 provides greater fault tolerance than RAID 5, but it has higher parity overhead and a greater partial-stripe write penalty.


---

## Q4. How do you calculate RAID usable capacity?

Usable capacity refers to the amount of storage capacity available for data storage after accounting for redundancy and the RAID-level overhead.

The usable capacity depends on the RAID level, number of drives and capacity of each drive.

For equal-sized drives, the formulas are:

### 1. RAID 0

RAID 0 uses striping without redundancy.

Formula:

Usable Capacity = Number of Drives × Smallest Drive Capacity

Example:

If we have two drives, each with 1 TB capacity:

2 × 1 TB = 2 TB

Therefore, RAID 0 provides 2 TB usable capacity.

### 2. RAID 1

RAID 1 uses mirroring and stores identical data across mirror drives.

For equal-sized drives:

Usable Capacity = Smallest Drive Capacity

Example:

If we have two drives, each with 1 TB capacity:

Usable Capacity = 1 TB

Therefore, RAID 1 provides 1 TB usable capacity.

### 3. RAID 5

RAID 5 requires a minimum of three drives and uses distributed parity.

Formula:

Usable Capacity = (Number of Drives − 1) × Smallest Drive Capacity

Example:

If we have three drives, each with 1 TB capacity:

(3 − 1) × 1 TB = 2 TB

Therefore, RAID 5 provides 2 TB usable capacity.

### 4. RAID 6

RAID 6 requires a minimum of four drives and uses dual distributed parity.

Formula:

Usable Capacity = (Number of Drives − 2) × Smallest Drive Capacity

Example:

If we have four drives, each with 1 TB capacity:

(4 − 2) × 1 TB = 2 TB

Therefore, RAID 6 provides 2 TB usable capacity.

### 5. RAID 10

RAID 10 combines mirroring and striping.

It requires a minimum of four drives, with an even number of drives.

Formula:

Usable Capacity = (Number of Drives / 2) × Smallest Drive Capacity

Example:

If we have four drives, each with 1 TB capacity:

(4 / 2) × 1 TB = 2 TB

Therefore, RAID 10 provides 2 TB usable capacity.


### Important Capacity Formulas

| RAID Level | Usable Capacity |
|---|---|
| RAID 0 | N × S |
| RAID 1 (two-drive mirror) | S |
| RAID 5 | (N − 1) × S |
| RAID 6 | (N − 2) × S |
| RAID 10 | (N / 2) × S |
| RAID 01 | (N / 2) × S |

Where:

- N = Number of drives
- S = Capacity of the smallest drive


---


## Q5. Explain Striping, Mirroring, Parity and XOR Parity.

### 1. Striping

Striping is a technique in which data is divided into smaller blocks and distributed across multiple physical drives in a RAID group.

It improves read and write performance by enabling parallel I/O operations across multiple drives.

RAID 0 uses block-level striping.

### 2. Mirroring

Mirroring is a technique in which identical copies of data are maintained across two or more drives.

It provides redundancy because if one drive fails, the surviving mirror drive can continue providing access to the data.

**Read Performance:** Read performance can improve because read requests may be served by either mirror drive, depending on the controller implementation.

**Write Performance:** Write performance is not guaranteed to improve because the same data must be written to all mirror drives.

RAID 1 uses mirroring.

### 3. Parity

Parity is calculated information generated from data blocks and distributed across drives in a RAID group.

It helps reconstruct missing data when a supported drive failure occurs.

RAID 5 uses single distributed parity, whereas RAID 6 uses dual distributed parity.

### 4. XOR Parity

XOR stands for Exclusive OR.

It is a logical operation commonly used to calculate RAID 5 parity.

- 0 XOR 0 = 0
- 0 XOR 1 = 1
- 1 XOR 0 = 1
- 1 XOR 1 = 0

Example:

Drive 1: 1010
Drive 2: 0110
----------------
Parity:  1100

If Drive 1 fails, the controller can reconstruct its data using the surviving data and parity.

Parity:  1100
Drive 2: 0110
----------------
Drive 1: 1010

This works because:

A XOR B XOR B = A

### Conclusion

- Striping distributes data to improve performance.
- Mirroring maintains identical copies for redundancy.
- Parity provides information for reconstructing missing data.
- XOR is used for parity calculation and reconstruction.

---

## Q6. What is the difference between RAID 10 and RAID 01?

Both RAID 10 and RAID 01 are nested RAID levels that combine RAID 1 (Mirroring) and RAID 0 (Striping). The main difference is the order in which these techniques are applied.

### RAID 10 (RAID 1+0)
- RAID 10 combines mirroring first and striping second.
- Drives are grouped into mirror pairs, and data is striped across those pairs.
- Minimum requirement: 4 drives.
- Usable capacity: (N / 2) × S
- It provides good read/write performance and redundancy.
- It can tolerate multiple drive failures, provided that both drives in the same mirror pair do not fail.

### RAID 01 (RAID 0+1)
- RAID 01 combines striping first and mirroring second.
- Data is striped across two drive groups, and one group mirrors the other.
- Minimum requirement: 4 drives.
- Usable capacity: (N / 2) × S
- It provides good performance and redundancy.
- It has lower fault tolerance than RAID 10. If one drive fails in a striped group, that entire group is considered failed. A subsequent failure in the other group can cause data loss.

### Key Difference
RAID 10 creates mirror pairs first and then stripes across them, whereas RAID 01 creates striped groups first and then mirrors those groups.

Both provide 50% usable capacity when all drives have equal capacity.

---


## Q7. What is the difference between RAID 5 and RAID 6?

RAID 5 and RAID 6 both use block-level striping with distributed parity, but they differ in the number of parity values, drive-failure tolerance, usable capacity and write overhead.

| Characteristic | RAID 5 | RAID 6 |
|---|---|---|
| Minimum drives | 3 | 4 |
| Parity | Single distributed parity | Dual distributed parity |
| Parity values | One | Two (P and Q) |
| Drive-failure tolerance | 1 drive | 2 drives |
| Usable capacity | (N − 1) × S | (N − 2) × S |
| Parity overhead | Lower | Higher |
| Partial-stripe read-modify-write | 4 I/O operations | 6 I/O operations |

### RAID 5
- Uses striping with one distributed parity block per stripe.
- Can tolerate one drive failure.
- Provides more usable capacity than RAID 6 with the same number and size of drives.
- A conventional partial-stripe read-modify-write operation requires four I/O operations: read old data, read old parity, write new data and write new parity.

### RAID 6
- Uses striping with two independent distributed parity values, called P and Q.
- Can tolerate two simultaneous drive failures.
- Provides less usable capacity than RAID 5 with the same number and size of drives because it uses an additional parity block.
- A conventional partial-stripe read-modify-write operation requires six I/O operations: read old data, read old P parity, read old Q parity, write new data, write new P parity and write new Q parity.

### Main Difference
RAID 5 uses single distributed parity and tolerates one drive failure, whereas RAID 6 uses dual distributed parity and tolerates two drive failures. RAID 6 provides greater fault tolerance at the cost of additional capacity and write overhead.

---

## Q8. What is the difference between a RAID Controller and an HBA?

A RAID Controller manages multiple physical drives and presents them to the operating system as logical or virtual drives.

Its responsibilities include:
- Creating and managing RAID arrays.
- Performing striping, mirroring and parity calculations.
- Managing hot spares and drive failures.
- Performing RAID rebuild operations.

An HBA (Host Bus Adapter) primarily establishes connectivity between the host server and storage devices.

For example, a SAS HBA provides connectivity between the server and SAS or SATA drives. In a typical non-RAID or pass-through configuration, it exposes individual physical drives to the operating system rather than combining them into a hardware RAID virtual drive.

The main difference is that a RAID Controller primarily manages hardware RAID, whereas an HBA primarily provides host-to-storage connectivity.

---


## Q9. What is the difference between Hardware RAID and Software RAID?

### Hardware RAID

Hardware RAID is managed by a dedicated RAID controller.

The RAID controller performs operations such as:
- Creating and managing RAID arrays.
- Performing striping, mirroring and parity calculations.
- Managing drive failures and rebuild operations.
- Managing hot spares.

The RAID controller generally presents logical or virtual drives to the operating system instead of individual physical drives.

### Software RAID

Software RAID is managed by the operating system using software RAID functionality.

In Linux, we use the `mdadm` utility to configure and manage software RAID. The actual RAID operations are handled by the Linux kernel's MD RAID subsystem.

Software RAID uses the host system's CPU and memory resources to perform RAID operations.

The OS manages the individual physical drives and also exposes the resulting software RAID device.

### Main Difference

Hardware RAID is managed by a dedicated RAID controller, whereas Software RAID is managed by the operating system using host system resources.

---

## Q10. How do you create and manage RAID? How do you identify which physical drives belong to a RAID group?

### 1. Hardware RAID

Hardware RAID is created and managed using a dedicated RAID controller. In Linux, we can use the StorCLI utility with supported RAID controllers.

```bash
# 1. Check available RAID controllers
sudo storcli show

# 2. Inspect RAID controller c0
sudo storcli /c0 show

# 3. Identify physical drives connected to controller c0
sudo storcli /c0/eall/sall show

# 4. Create RAID 5
sudo storcli /c0 add vd type=raid5 drives=252:0,252:1,252:2

# 5. Verify virtual drives
sudo storcli /c0/vall show

# 6. Verify physical drives and controller
sudo storcli /c0/eall/sall show
sudo storcli /c0 show
```

### **2. Software RAID**

Software RAID is created and managed by the operating system using the `mdadm` utility in Linux.

```
# 1. Identify available block devices
lsblk

# 2. Create RAID 5
sudo mdadm --create /dev/md5 --level=5 --raid-devices=3 /dev/sdb1 /dev/sdc1 /dev/sdd1

# 3. Inspect RAID creation and synchronization
cat /proc/mdstat

# 4. Inspect detailed RAID information
sudo mdadm --detail /dev/md5

# 5. Examine RAID metadata on an individual member
sudo mdadm --examine /dev/sdb1
```

### **Important Commands**

- `storcli /c0/eall/sall show` — Identifies physical drives.
- `storcli /c0/vall show` — Displays virtual drives.
- `mdadm --detail` — Displays RAID array details and member devices.
- `mdadm --examine` — Displays RAID metadata on an individual member.
- `cat /proc/mdstat` — Displays RAID status and synchronization progress.


---


## Q11. What is a Hot Spare? Explain its types and how it works during a drive failure.

A Hot Spare is an additional standby drive configured in a RAID subsystem. It is reserved to replace a failed member drive and help restore RAID redundancy.

### Types of Hot Spares

1. Dedicated Hot Spare:
   - Reserved for a specific RAID group.
   - It can replace a failed drive only in that assigned RAID group.

2. Global Hot Spare:
   - Available to multiple eligible RAID groups.
   - It can replace a failed drive in any compatible RAID group.

### Working of a Hot Spare

Consider a RAID 5 group configured with one hot spare.

1. When a member drive fails, the RAID group enters a degraded state.
2. The RAID controller detects the failure.
3. The controller assigns the hot spare as the replacement drive.
4. It reconstructs the missing information using surviving data and parity.
5. The reconstructed data is written to the hot spare.
6. After the rebuild completes, the RAID group regains its redundancy.

When the administrator replaces the failed physical drive, the controller may perform a copyback operation to transfer data from the hot spare to the replacement drive, depending on controller support and configuration.

The hot spare then becomes available again for future drive failures.

---


## Q12. What is the difference between HDD and SSD? Explain their basic architecture.

### 1. HDD (Hard Disk Drive)

An HDD is a mechanical storage device that stores data magnetically on rotating platters.

Its main components include:
- Platters: Store data magnetically.
- Spindle motor: Rotates the platters.
- Read/write heads: Read and write data.
- Actuator arm: Moves the heads to the required location.

The HDD accesses data by rotating the platters and positioning the read/write heads.

### 2. SSD (Solid State Drive)

An SSD is a storage device that stores data in NAND flash memory. It does not contain moving mechanical components.

Its main components include:
- NAND Flash: Stores user data persistently.
- SSD Controller: Manages data access and internal SSD operations.
- DRAM: May be used for caching and mapping tables, depending on the SSD design.
- Firmware: Controls SSD operations.

The SSD controller manages operations such as wear leveling, garbage collection, bad-block management and error correction.

### 3. Main Differences

| HDD | SSD |
|---|---|
| Uses magnetic platters. | Uses NAND flash memory. |
| Contains moving mechanical components. | Has no moving mechanical components. |
| Higher access latency. | Lower access latency. |
| Generally slower. | Generally faster. |
| Generally lower cost per GB. | Generally higher cost per GB. |
| Affected by mechanical wear. | Endurance is limited mainly by NAND flash P/E cycles. |

HDDs are commonly used for cost-effective, high-capacity storage, whereas SSDs are preferred for high-performance workloads requiring low latency and high I/O operations.

---

## Q13. Explain SSD Architecture and the role of the SSD Controller, NAND Flash and DRAM.

### 1. NAND Flash Memory

NAND Flash is the non-volatile memory where actual user data is stored.

Its internal organization is generally:

Cell → Page → Block → Plane → Die → Package

- Cell: Stores data as electrical charge and represents one or more bits.
- Page: A group of cells. Read and program operations happen at the page level.
- Block: A group of pages. Erase operations happen at the block level.
- Plane: A group of blocks within a die.
- Die: A NAND memory unit containing planes.
- Package: Contains one or more NAND dies.

### 2. SSD Controller

The SSD Controller is the brain of the SSD. It manages communication between the host and NAND flash.

Its responsibilities include:
- Processing read and write commands.
- Managing the Flash Translation Layer (FTL).
- Wear leveling.
- Garbage collection.
- Bad-block management.
- Error correction.

The controller executes these operations using its firmware.

### 3. DRAM

DRAM is volatile memory that may be present inside an SSD.

Its responsibilities include:
- Caching FTL mapping information.
- Temporarily holding data and metadata, depending on the SSD design.
- Helping the controller access mapping information quickly.

DRAM loses its contents when power is removed. Therefore, persistent metadata must be maintained in non-volatile storage.

### Overall Working

The host sends a read or write request to the SSD controller. The controller processes the request, uses the FTL to identify the physical NAND location, and performs the required operation on NAND flash.

DRAM helps the controller access mapping information quickly.

---

## Q14. What is NVMe? Why was it introduced?

NVMe stands for Non-Volatile Memory Express.

It is a high-performance storage communication protocol designed specifically for non-volatile memory devices, especially SSDs.

NVMe SSDs typically communicate with the host through the PCIe interface.

PCIe provides the high-speed connection between the host and the NVMe SSD, while NVMe defines how storage commands and data are exchanged.

### Why was NVMe introduced?

Earlier SSDs commonly used SATA with the AHCI protocol. However, SATA/AHCI had limitations in terms of command processing overhead, queueing and parallelism.

NVMe was introduced to overcome these limitations and utilize the performance capabilities of modern flash storage.

### Advantages of NVMe
- Lower command-processing overhead.
- Lower latency.
- Multiple submission and completion queues.
- Higher parallelism.
- Better utilization of multi-core processors.
- Higher throughput using PCIe bandwidth.

### Important Difference

PCIe is the high-speed interconnect, whereas NVMe is the storage communication protocol that operates over it.

---

## Q15. Explain NVMe Architecture and Working.

NVMe architecture consists of the Host, NVMe Driver, PCIe Root Complex, NVMe Controller and NAND Flash.

### NVMe Read Operation

1. The application requests data from the operating system.
2. The NVMe driver prepares an NVMe read command and places it in the next available Submission Queue Entry (SQE), which resides in host memory.
3. The driver updates the Submission Queue Tail Doorbell register to notify the NVMe controller that a new command is available.
4. The NVMe controller fetches the command from the Submission Queue using DMA.
5. The controller validates and processes the command.
6. It uses the Flash Translation Layer (FTL) to translate the requested Logical Block Address (LBA) into the corresponding physical NAND location.
7. The controller reads the requested data from NAND Flash.
8. The controller transfers the data directly into the designated host memory buffers Physical Region Pages(PRP) using DMA.
9. After processing the command, the controller writes a completion entry into the Completion Queue (CQ), which also resides in host memory.
10. The controller notifies the host using an interrupt (MSI/MSI-X), or the host detects completion by polling the Completion Queue.
11. The host processes the completion entry and updates the Completion Queue Head Doorbell to inform the controller that the consumed entries can be reused.

This is the basic NVMe read command-processing flow.

---

## Q16. Explain NVMe Submission Queues, Completion Queues and Doorbell Registers.

### 1. Submission Queue (SQ)

The Submission Queue is located in host memory. It stores NVMe commands submitted by the host to the NVMe controller.

The host NVMe driver places new commands into the next available Submission Queue Entry,The driver updates the Submission Queue Tail Doorbell register to notify the NVMe controller that a new command is available and the NVMe controller fetches them using DMA.

### 2. Completion Queue (CQ)

The Completion Queue is also located in host memory. It stores completion entries generated by the NVMe controller after processing commands.

The host checks the Completion Queue through polling or interrupt-based notification.

### 3. Doorbell Registers

Doorbell registers are used by the host to notify the NVMe controller about queue updates.

There are two important doorbell registers:

**Submission Queue Tail Doorbell:**
- Updated by the host.
- Informs the NVMe controller that new commands have been added to the Submission Queue.

**Completion Queue Head Doorbell:**
- Updated by the host after consuming completion entries.
- Informs the controller that the consumed Completion Queue entries can be reused.

### Overall Working

1. The host places a command in the Submission Queue.
2. The host updates the SQ Tail Doorbell.
3. The controller fetches and processes the command.
4. The controller places a completion entry in the Completion Queue.
5. The host receives notification through an MSI-X interrupt or detects completion through polling.
6. The host consumes the completion entry and updates the CQ Head Doorbell.

---

## Q17. What is the difference between an NVMe Controller and an NVMe Namespace?

### 1. NVMe Controller

The NVMe Controller is the main processing component of an NVMe SSD. It manages communication between the host and the SSD's internal storage.

Its responsibilities include:
- Processing NVMe commands.
- Processing Submission and Completion Queues.
- Managing data transfers using DMA.
- Managing the Flash Translation Layer (FTL).
- Performing wear leveling, garbage collection and bad-block management.

### 2. NVMe Namespace

An NVMe Namespace is a logical storage unit presented by the NVMe Controller to the host.

It represents a range of Logical Block Addresses (LBAs) that the host can access as block storage.

Each namespace has a unique Namespace ID (NSID).

A single NVMe Controller can expose multiple namespaces, depending on the device's capabilities and configuration.

### Main Difference

The NVMe Controller manages command processing and access to storage, whereas the Namespace represents the logical storage capacity accessible to the host.

---

## Q18. What are NVMe Admin Commands and I/O Commands? Explain their differences.

NVMe defines two major categories of commands: Admin Commands and I/O Commands.

### 1. Admin Commands

Admin Commands are used for administration, configuration and management of the NVMe Controller and its namespaces.

Examples:

- Identify: Retrieves controller or namespace information.
- Get Log Page: Retrieves health, error and other log information.
- Create I/O Submission Queue: Creates an I/O Submission Queue in host memory.
- Create I/O Completion Queue: Creates an I/O Completion Queue in host memory.
- Set Features: Configures controller features.

### 2. I/O Commands

I/O Commands are used for normal data operations between the host and the NVMe SSD.

Examples:

- Read: Reads data from the NVMe SSD to the host.
- Write: Writes data from the host to the NVMe SSD.
- Flush: Requests that previously completed writes in a volatile write cache be committed to non-volatile storage.
- Write Zeroes: Writes zeros to the specified logical blocks.
- Dataset Management: Provides information about data ranges, including ranges that can be deallocated.

### Main Difference

Admin Commands are used for controller administration and configuration, whereas I/O Commands are used for normal data access and management.

---

## Q19. How do you identify NVMe drives, check their firmware version and perform a firmware update?

### 1. Identify NVMe Drives and Check Firmware

# List NVMe devices and firmware revisions
sudo nvme list

# Display controller information and firmware revision
sudo nvme id-ctrl /dev/nvme0 | grep -i fr

### 2. Obtain Firmware

Download the compatible firmware image from the SSD manufacturer's official website and transfer it to the host.

### 3. Download Firmware to the SSD

sudo nvme fw-download /dev/nvme0 --fw=firmware_image.bin

### 4. Commit Firmware

sudo nvme fw-commit /dev/nvme0 --slot=1 --action=1

Action 1 replaces the firmware in the selected slot and schedules activation at the next controller reset.

### 5. Activate and Verify

Perform the required controller reset according to the manufacturer's procedure.

Then verify the firmware version:

sudo nvme list

sudo nvme id-ctrl /dev/nvme0 | grep -i fr

Compare the firmware revision before and after the update to confirm successful activation.

---

## Q20. What is the difference between DAS, SAN and NAS?

DAS, SAN and NAS are the three core storage architectures, defined by how storage connects to a host/client and how storage is presented for use.

### 1. DAS — Direct-Attached Storage
- Storage devices are connected directly to a host without a storage network or fabric in between.
- Uses direct interfaces such as **PCIe/NVMe, SAS, SATA and USB**.
- For example, an internal NVMe SSD connects through PCIe, and Linux detects it as a local block device (such as `/dev/nvme0n1`).
- It provides local block-device access, and the **host OS** generally manages partitioning, filesystem creation and mounting.
- **Advantages:** Simple architecture, lower infrastructure complexity, direct communication and lower infrastructure cost.
- **Disadvantages:** Limited storage sharing, less flexible storage utilization and limited centralized enterprise management.
- **Typical use case:** Local or directly attached server storage.

### 2. SAN — Storage Area Network
- A dedicated storage networking architecture that provides centralized **block-level storage access** to multiple authorized servers.
- Connects servers through **HBAs**, SAN fabrics and switches to a centralized **Storage Array**.
- Commonly uses **Fibre Channel (FC)** and **iSCSI**.
- The storage array manages physical drives and creates logical storage units called **LUNs**, which are mapped and presented to the required hosts.
- The host discovers the presented LUN as a block device (such as `/dev/sdb`) and manages its own filesystem.
- **Advantages:** Centralized storage management, shared storage access, scalability, flexible provisioning and high availability through redundant paths and components.
- **Disadvantages:** Higher infrastructure cost, greater configuration complexity and more complicated troubleshooting involving HBAs, switches, zoning, LUN mapping and multipathing.
- **Typical use case:** Enterprise block-storage workloads requiring centralized storage and high availability.

### 3. NAS — Network Attached Storage
- A storage system connected to a standard Ethernet/IP network that provides centralized **file-level access** to multiple clients.
- Uses standard **TCP/IP networking** with **NFS** (commonly Linux/Unix) and **SMB/CIFS** (commonly Windows).
- The NAS system manages its internal physical drives, RAID or storage pools, filesystem and NAS software, then provides shared folders and directories to clients.
- It provides **file-level access**, meaning the **NAS system** manages the underlying filesystem.
- Clients access shared files and directories through the network rather than directly managing the NAS system's physical storage blocks.
- **Advantages:** Simple file sharing, centralized file storage, multi-client access and centralized filesystem management.
- **Disadvantages:** Depends on network connectivity, network performance can affect access, and multiple clients may compete for shared resources.
- **Typical use case:** Shared team directories, centralized document storage and shared-file workloads.

### 4. Important Architectural Difference
- **SAN:** The storage array manages the underlying physical storage and presents block-level storage (LUNs) to the host. The host manages the filesystem.
- **NAS:** The NAS system manages the underlying physical storage and filesystem, presenting files and directories to clients.

### 5. Quick Comparison

| Characteristic | DAS | SAN | NAS |
|---|---|---|---|
| Connectivity | Direct connection | Storage network | IP network |
| Access type | Local/block | Block-level | File-level |
| Technologies | SATA, SAS, PCIe/NVMe, USB | FC, iSCSI | NFS, SMB/CIFS |
| Filesystem managed by | Host | Host | NAS system |
| Storage object | Local block device | LUN | Files/directories |
| Centralized storage | Limited | Yes | Yes |
| Complexity | Low | High | Moderate |
| Typical usage | Local storage | Enterprise block storage | Shared file storage |

---

## Q21. What is the difference between Block-Level Storage and File-Level Storage?

### 1. Block-Level Storage
- Block-level storage provides raw storage capacity to the host in the form of addressable blocks.
- The host accesses these blocks using Logical Block Addresses (LBAs).
- The host is responsible for partitioning the device, creating a filesystem and mounting it.
- Examples include local HDDs, SSDs, NVMe drives and SAN LUNs.

### 2. File-Level Storage
- File-level storage provides access to data in the form of files and directories rather than raw storage blocks.
- Clients access files over a network using protocols such as NFS and SMB/CIFS.
- The storage system, such as a NAS, manages the underlying physical drives and filesystem.
- Clients can access and manage shared files and directories according to their permissions.

### 3. Main Difference
Block-level storage provides raw blocks, and the host manages the filesystem. File-level storage provides files and directories, and the storage system manages the filesystem.

---

## Q22. What is the difference between SATA and SAS?

SATA stands for **Serial Advanced Technology Attachment**, whereas SAS stands for **Serial Attached SCSI(Small Computer System Interface)**.

Both are serial storage interfaces used to connect HDDs and SSDs to a host system. However, they differ in speed, connectivity, command sets and architecture.

### 1. Command Set
- SATA uses ATA commands to communicate with storage devices.
- SAS uses SCSI commands to communicate with storage devices.

### 2. Controller
- SATA drives are connected through SATA host controllers, commonly using the AHCI interface.
- SAS drives are connected through SAS HBAs or SAS RAID controllers.

### 3. Supported Speed
- SATA supports a maximum interface speed of 6 Gbps.
- SAS supports a maximum interface speed of 12 Gbps.

### 4. Cable Length
- SATA cable length is generally limited to 1 meter.
- SAS supports cable lengths of up to approximately 10 meters, depending on the cable and implementation.

### 5. Number of Devices Supported
- SATA generally connects one device directly to one host port.
- SAS supports expanders, which allow multiple storage devices to connect within a SAS domain.
- A SAS domain can theoretically address up to 65,535 devices, although actual support depends on the HBA and expander topology.

### 6. Queue Depth
- SATA uses Native Command Queuing (NCQ), which supports up to 32 outstanding commands.
- SAS supports command queuing with a deeper queue.  up to 256 commands, depending on device support.

### 7. Port Connectivity
- SATA drives generally have a single port and a single communication path.
- SAS drives can support dual ports, allowing two independent paths to the same drive when the system is configured for multipath connectivity.

### 8. Data Transmission
- SATA uses half-duplex communication.
- SAS supports full-duplex communication, allowing simultaneous data transmission and reception.

### 9. Cost and Usage
- SATA is generally less expensive and commonly used in desktops, laptops and cost-sensitive storage environments.
- SAS is more expensive and commonly used in enterprise servers and data centers.

### 10. Compatibility
- SAS controllers can support compatible SATA drives.
- SATA controllers cannot support SAS drives.

**Conclusion:**

SATA is a cost-effective storage interface, whereas SAS is designed for enterprise storage environments that require higher interface speeds, advanced connectivity, dual-port support and better scalability.

---

## Q23. What is the difference between Fibre Channel and iSCSI?

Fibre Channel (FC) and iSCSI (Internet Small Computer System Interface) are storage networking technologies used to provide remote block-level storage through a SAN (Storage Area Network).

The main difference is that Fibre Channel uses a dedicated storage network, whereas iSCSI uses a TCP/IP network to transfer SCSI commands.

### 1. Fibre Channel (FC)

Fibre Channel is a dedicated high-speed storage networking technology used in enterprise storage environments.

**Basic Architecture:**

Server → FC HBA → FC Switch → Storage Array → LUN

**How it works:**

1. The server uses an FC HBA (Fibre Channel Host Bus Adapter) to connect to the storage network.
2. The FC HBA connects to an FC switch using Fibre Channel cables.
3. The FC switch establishes communication between the server and the storage array.
4. The storage array presents LUNs (Logical Unit Numbers) to the server.
5. Fibre Channel commonly transports SCSI commands using FCP (Fibre Channel Protocol).
6. FC devices and ports are identified using WWN (World Wide Name), including WWPN (World Wide Port Name).

**Important Points:**
- FC uses dedicated Fibre Channel networking infrastructure.
- It requires FC HBAs and FC switches in a switched fabric.
- Common FC speeds include 8, 16 and 32 Gbps.
- It is commonly used in enterprise servers and data centers.
- It supports features such as zoning and multipathing.

### 2. iSCSI (Internet Small Computer System Interface)

iSCSI transports SCSI commands over a TCP/IP network using Ethernet.

**Basic Architecture:**

Server → Ethernet NIC / iSCSI HBA → Ethernet Switch → IP Network → Storage Array → LUN

**How it works:**

1. The server uses an iSCSI initiator to communicate with the storage array.
2. The initiator sends SCSI commands through the iSCSI protocol.
3. iSCSI encapsulates the SCSI commands and transfers them over TCP/IP using an Ethernet network.
4. The storage array has an iSCSI target that receives and processes the commands.
5. The storage array presents LUNs to the server.
6. iSCSI initiators and targets are identified using IQN (iSCSI Qualified Name).

**Important Points:**
- iSCSI uses Ethernet networking infrastructure.
- It can use a standard Ethernet NIC with a software iSCSI initiator or a hardware-based iSCSI HBA.
- It commonly uses TCP port 3260.
- It can use existing Ethernet infrastructure, reducing implementation costs.
- It is commonly used in enterprise storage environments.
- It supports multipathing for redundancy and availability.

### 3. Main Differences

- **Networking:** FC uses dedicated Fibre Channel networking, whereas iSCSI uses TCP/IP over Ethernet.
- **Controller:** FC uses FC HBAs, whereas iSCSI commonly uses Ethernet NICs with an iSCSI initiator.
- **Switch:** FC uses FC switches, whereas iSCSI uses Ethernet switches.
- **Command Transport:** FC commonly transports SCSI commands through FCP, whereas iSCSI encapsulates SCSI commands over TCP/IP.
- **Identification:** FC uses WWNs/WWPNs, whereas iSCSI uses IQNs.
- **Speed:** My institute notes mention FC speeds up to 32 Gbps and iSCSI speeds up to 10 Gbps. Actual speed depends on the FC generation and Ethernet network.
- **Cost:** FC infrastructure is generally more expensive, whereas iSCSI is generally more cost-effective.
- **Usage:** Both technologies are used in enterprise SAN environments.

**Conclusion:**

Fibre Channel provides dedicated storage networking with FC HBAs and FC switches, whereas iSCSI provides block-level storage over existing TCP/IP Ethernet networks. Both allow servers to access remote storage LUNs and support multipathing.

---

## Q24. What is a LUN? How is it mapped to a host?

LUN stands for **Logical Unit Number**.

It is an identifier used to identify a logical unit presented by a storage target to a host.

In enterprise storage environments, a LUN commonly refers to a logical block-storage volume created from a storage pool or RAID group and presented to a server.

### How is a LUN mapped to a host?

LUN mapping is the process of assigning a logical storage volume to a particular host or server so that the host can access that storage.

The mapping process involves the following steps:

1. **Create a Storage Pool:** Combine physical drives into a RAID group or storage pool to provide usable storage capacity.

2. **Create a Volume:** Create a logical volume from the available storage pool.

3. **Assign a LUN ID:** Assign a unique LUN identifier to the created volume.

4. **Register the Host:** Identify and register the host using its storage identity.
   - Fibre Channel: WWPN of the host HBA.
   - iSCSI: IQN of the host initiator.

5. **Map the LUN:** Map the created volume to the registered host or host group.

6. **LUN Masking:** Configure access permissions to control which hosts can see and access particular LUNs.

7. **Discover the LUN:** Rescan the host to discover the newly mapped storage device.

### Zoning vs LUN Masking

- Zoning is configured on the Fibre Channel switch. It controls communication between initiator and target ports.
- LUN masking is configured on the storage array. It controls which hosts can access particular LUNs.

**Conclusion:**

LUN mapping allows storage administrators to present logical storage volumes from a centralized storage array to specific servers while controlling storage access through host mapping and LUN masking.

---

## Q25. What is Multipathing? Explain its importance in enterprise storage.

Multipathing is a storage technology that provides multiple independent communication paths between a server and the same storage device or LUN.

In enterprise storage environments, a server can access the same LUN through multiple physical paths instead of depending on a single connection.

### 1. How Multipathing Works

1. The server connects to the storage array through multiple HBA ports and independent storage paths.
2. These paths may use different cables, switches and storage controller ports.
3. The storage array presents the same LUN through multiple paths.
4. The host operating system identifies these paths, and multipathing software manages them.
5. If one path fails, the multipathing software redirects I/O through another available path.

### 2. Types of Multipathing

**Active-Active:**
- Multiple paths remain active simultaneously.
- I/O operations can be distributed across available paths, depending on the load-balancing configuration.
- It improves overall throughput and provides path redundancy.

**Active-Passive:**
- One path remains active, and another path stays on standby.
- Normally, I/O operations travel through the active path.
- If the active path fails, the standby path takes over.
- When the failed path becomes available again, it can be restored according to the configuration.

### 3. Advantages of Multipathing

1. **Path Redundancy:** Provides multiple communication paths between the server and storage array.

2. **High Availability:** Helps maintain continuous storage access even if one path fails.

3. **Failover:** Automatically switches I/O to another available path during a path failure.

4. **Load Balancing:** Distributes I/O across multiple active paths in supported configurations to improve throughput.

5. **Reduced Downtime:** Prevents a single cable, HBA port or switch-port failure from immediately interrupting storage access.

### 4. Linux Command

To check multipathing information in Linux:

```bash
sudo multipath -ll
```

It displays multipath devices, their paths and their current status.

**Conclusion:**

Multipathing is important in enterprise storage because it provides path redundancy, high availability, failover and load balancing, helping servers maintain continuous access to shared storage.

---

# STORAGE — PRIORITY 2

---

## Q1. Explain RAID 3 and RAID 4.

Both RAID 3 and RAID 4 use **byte/block striping with a dedicated parity drive**. They require at least three drives and can tolerate one drive failure.

- **RAID 3:** Uses **byte-level striping**. Data is split across the data drives, with parity stored on a separate drive. It is suited to large sequential transfers, but the drives work in a synchronized manner and the dedicated parity drive can become a bottleneck.
- **RAID 4:** Uses **block-level striping**. Each data block can be read independently from its drive, while parity remains on a dedicated drive. The dedicated parity drive can become a write bottleneck.

| Feature | RAID 3 | RAID 4 |
|---|---|---|
| Striping | Byte-level | Block-level |
| Parity | Dedicated drive | Dedicated drive |
| Minimum drives | 3 | 3 |
| Failure tolerance | 1 drive | 1 drive |
| Main limitation | Synchronized access | Parity-drive write bottleneck |

**Usable capacity:** For `N` equal-sized drives of size `S`, capacity is `(N - 1) × S`.

**Key point:** RAID 3 stripes at the byte level; RAID 4 stripes at the block level. Both use a dedicated parity drive.

---

## Q2. Explain RAID 50 and RAID 60.

RAID 50 and RAID 60 are nested RAID levels. They combine multiple parity RAID groups and stripe data across those groups.

### RAID 50 — RAID 5 + RAID 0

- Multiple RAID 5 groups are striped together using RAID 0.
- Each RAID 5 group can tolerate **one drive failure**.
- A common minimum layout is six drives: two three-drive RAID 5 groups.

**Example — six 1 TB drives:**

```text
                 RAID 50
              /          \
          RAID 5          RAID 5
         D1 D2 D3        D4 D5 D6
```

Usable capacity = `2 × (3 - 1) × 1 TB = 4 TB`.

RAID 50 can survive multiple failures only when no individual RAID 5 group loses more than one drive.

### RAID 60 — RAID 6 + RAID 0

- Multiple RAID 6 groups are striped together using RAID 0.
- Each RAID 6 group can tolerate **two drive failures**.
- A common minimum layout is eight drives: two four-drive RAID 6 groups.

**Example — eight 1 TB drives:**

```text
                 RAID 60
              /          \
          RAID 6          RAID 6
        D1 D2 D3 D4     D5 D6 D7 D8
```

Usable capacity = `2 × (4 - 2) × 1 TB = 4 TB`.

RAID 60 can survive up to two failures in each RAID 6 group, provided neither group exceeds its two-drive tolerance.

| Feature | RAID 50 | RAID 60 |
|---|---|---|
| Group type | RAID 5 | RAID 6 |
| Parity per group | Single | Dual |
| Failures tolerated per group | 1 | 2 |
| Common minimum drives | 6 | 8 |
| Trade-off | More capacity per group | Higher fault tolerance, more parity overhead |

**Key point:** Always evaluate failures per RAID group. Do not assume that RAID 50 or RAID 60 can tolerate a fixed total number of failures regardless of which drives fail.

---

## Q3. What is RAID Initialization? Explain Rebuild and Copyback.

These are three different RAID operations.

### 1. RAID Initialization

RAID initialization prepares a newly created virtual/logical drive for use. Depending on the controller, it may initialize RAID metadata and parity information.

- **Fast initialization:** Performs a quick initialization of required metadata or selected areas; it does not necessarily initialize parity across the entire logical drive.
- **Full initialization:** Performs a more complete initialization and can take longer. Its exact effect on existing data depends on the controller and operation, so treat it as potentially destructive.
- **Background initialization:** Runs while the logical drive may be available, depending on controller support and configuration.

### 2. Rebuild

A **rebuild** reconstructs the missing data of a failed RAID member onto an eligible replacement drive or hot spare.

**Example (RAID 5):** A drive fails, the array becomes degraded, and the controller uses the surviving data and parity to reconstruct the missing member on a hot spare or replacement drive. When the rebuild completes, redundancy is restored. Performance may be reduced during the rebuild.

### 3. Copyback

**Copyback** transfers the rebuilt data from a hot spare to the newly installed replacement drive. After it completes, the replacement drive takes the failed member's place and the hot spare can return to standby, depending on controller policy.

| Operation | Purpose |
|---|---|
| Initialization | Prepare a newly created logical drive and initialize required metadata/parity |
| Rebuild | Reconstruct a failed member onto a replacement drive or hot spare |
| Copyback | Move rebuilt data from a hot spare to the replacement drive |

**Useful checks:**

```bash
sudo storcli /c0 show                 # Controller / virtual-drive status
sudo storcli /c0/eall/sall show       # Physical-drive status
watch cat /proc/mdstat                # Linux mdraid rebuild progress
sudo mdadm --detail /dev/md0          # Linux mdraid details
```

StorCLI is for supported hardware RAID controllers; `mdadm` is for Linux software RAID. Actual controller, enclosure, slot and array identifiers must be confirmed on the test system.

---

## Q4. What are ORCE and ORLM?

These are online RAID reconfiguration operations supported by some RAID controllers.

- **ORCE — Online RAID Capacity Expansion:** Increases the usable capacity of a supported RAID group or logical drive, commonly by adding compatible drives and expanding the logical drive.
- **ORLM — Online RAID Level Migration:** Changes a supported RAID group from one RAID level to another while preserving its data, for example a supported RAID 1-to-RAID 5 migration. Additional drives may be required.

| Operation | What changes? | Example |
|---|---|---|
| ORCE | Usable capacity | Expand a supported RAID group |
| ORLM | RAID level/layout | Migrate a supported RAID 1 group to RAID 5 |

Both operations depend on the controller, source/destination RAID levels, drive count and compatibility. Not every migration path is supported, and there is no universal StorCLI command for every controller.

---

## Q5. What is a RAID Consistency Check?

A **RAID consistency check** verifies that the data and parity in a redundant RAID group are consistent. It is mainly relevant to parity RAID levels such as RAID 5 and RAID 6.

**Basic process:**
1. The controller reads data and stored parity.
2. It recalculates the expected parity from the data.
3. It compares the calculated parity with the stored parity.
4. It reports a mismatch and may correct an eligible inconsistency, depending on controller policy.

It helps detect parity inconsistencies that could affect recovery after a drive failure. The operation creates background I/O and may affect performance.

```bash
sudo storcli /c0 show cc/ConsistencyCheck
```

**Remember:** A consistency check checks RAID data/parity consistency. It is not a backup or a check that application data is logically correct. Patrol Read has a different purpose: checking physical-drive media readability.

---

## Q6. What is Patrol Read?

**Patrol Read** is a background RAID-controller operation that scans physical drives to detect potential media errors, such as unreadable sectors, before normal host I/O requests those locations.

The controller reads drive locations and reports or handles detected media problems according to the drive and controller capabilities. It helps identify potential disk problems early, but it does not replace backups or application-level data validation.

```bash
sudo storcli /c0 show patrolread   # Check status
sudo storcli /c0 start patrolread  # Start, if supported
```

| Consistency Check | Patrol Read |
|---|---|
| Checks data/parity consistency in a RAID group | Scans physical drives for media-read problems |

---

## Q7. What are SAS Expanders? Explain Edge and Fan-out Expanders.

A **SAS expander** is a switching component in a SAS domain that allows an HBA/initiator to communicate with more SAS devices than it could connect to directly.

- **Edge Expander:** Provides connectivity to end devices such as SAS HDDs and SSDs.
- **Fan-out Expander:** Connects to other expanders, commonly Edge Expanders, to extend the SAS topology and support more devices.

```text
             Server HBA
                 |
          Fan-out Expander
             /       \
       Edge Expander  Edge Expander
            |             |
        SAS Drives     SAS Drives
```

**Why it matters:** Enterprise enclosures may contain many drive bays, while an HBA has a limited number of PHY connections. Expanders provide the connectivity between the HBA and those drives.

**Validation point:** If a drive is not detected, check the HBA-to-expander path, expander health/power, expander-to-backplane connections and PHY/link status—not only the drive itself.

---

## Q8. What are SAS PHYs and Ports? Explain Narrow and Wide Ports.

- **PHY:** The physical SAS communication interface that transmits and receives data over one SAS link.
- **SAS Port:** A logical port formed from one or more PHYs.
- **Narrow Port:** Contains one PHY.
- **Wide Port:** Combines two or more PHYs into one logical port, providing higher aggregate bandwidth.

```text
Narrow Port:                 Wide Port:
  SAS Port                    SAS Port
     |                      /   |   |   \
   PHY 1                  PHY1 PHY2 PHY3 PHY4
```

A four-PHY wide port can provide up to four times the aggregate link bandwidth of a single PHY when all PHYs negotiate the same rate, before protocol overhead and implementation limits.

**Validation point:** Check whether the expected PHYs are up, the negotiated link rate is correct, and the expected wide port is formed. A failed PHY may reduce available bandwidth or affect connectivity.

---

## Q9. What is SAS WWN?

**WWN** means **World Wide Name**. In SAS, the identifier is commonly called a **SAS address** and is a 64-bit value used to identify SAS devices and ports in the storage topology.

It helps distinguish initiator ports, target devices such as SAS drives, and expander-related SAS components. It is useful when correlating a drive with its enclosure slot or tracing a SAS path.

Do not confuse these identifiers:

| Identifier | Meaning |
|---|---|
| SAS address / WWN | SAS device or port identifier |
| Serial number | Manufacturer-assigned physical-drive identifier |
| `/dev/sdX` | Linux device name; may change with discovery order |

Useful checks include:

```bash
lsscsi -t
ls -l /sys/class/sas_device/
```

The information exposed depends on the HBA driver and platform.

---

## Q10. Explain SCSI Architecture, SCSI Command Descriptor Block (CDB) and important SCSI Commands.

**SCSI (Small Computer System Interface)** defines a storage command architecture. An initiator sends commands to a target, which provides one or more logical units (LUs).

### Main Components

- **Initiator:** Sends SCSI commands; for example, a host HBA or software iSCSI initiator.
- **Target:** Receives and processes commands; for example, a storage device or storage-array target port.
- **Logical Unit (LU):** An addressable logical storage unit presented by the target, identified in its addressing context by a LUN.
- **CDB:** The command block sent by the initiator to request an operation.

```text
Host / Initiator
       |
 SCSI command layer
       |
SAS / Fibre Channel / iSCSI transport
       |
     Target
       |
 Logical Unit (LUN)
       |
  Storage media
```

SCSI is the command architecture; SAS, Fibre Channel and iSCSI are transports that can carry SCSI commands.

### SCSI Command Descriptor Block (CDB)

A **CDB** contains the command's **opcode** and the parameters required for that operation. Depending on the command, these can include the starting LBA, transfer length and other command-specific fields.

For example, a READ CDB specifies which logical blocks the initiator wants to read and how many blocks are involved.

### Important SCSI Commands

| Command | Purpose |
|---|---|
| INQUIRY | Retrieves device identification and supported information |
| TEST UNIT READY | Checks whether the logical unit is ready |
| READ / WRITE | Reads from or writes to logical blocks |
| READ CAPACITY | Reports logical-unit capacity and block size |
| REQUEST SENSE | Retrieves error/sense information |
| REPORT LUNS | Reports logical units accessible through a target |
| SYNCHRONIZE CACHE | Requests synchronization of cached data to non-volatile media |
| UNMAP | Informs the device that specified logical blocks are no longer needed |

Useful Linux inspection commands:

```bash
lsscsi -t
sudo sg_inq /dev/sgX
sudo sg_turs /dev/sgX
sudo sg_readcap /dev/sgX
```

`/dev/sgX` is an example; identify the correct device first. Commands that modify storage state must only be run on an approved test device.

---

## Q11. Explain PCIe Architecture, Lanes, Switches and PCIe Device Enumeration.

**PCIe (Peripheral Component Interconnect Express)** is a high-speed serial interface used to connect devices such as NVMe SSDs, network cards and GPUs to the host.

### Main Components

- **Root Complex (RC):** Connects the CPU/memory side of the system to the PCIe hierarchy.
- **Root Port:** Provides a connection from the Root Complex to a PCIe link or device.
- **PCIe Switch:** Expands connectivity; it has an upstream connection toward the Root Complex and downstream connections toward devices or other switches.
- **Endpoint:** The PCIe device, such as an NVMe SSD.

```text
             CPU / Memory
                  |
             Root Complex
                  |
               Root Port
                  |
              PCIe Switch
              /         \
          Endpoint    Endpoint
          NVMe SSD    NIC / GPU
```

### PCIe Lane

A **lane** consists of one differential pair for transmitting and one differential pair for receiving. A PCIe link can combine multiple lanes, such as x1, x4, x8 or x16. More lanes provide greater potential bandwidth. The negotiated link speed and width depend on the capabilities of both ends and the platform configuration.

### PCIe Device Enumeration

Enumeration is the process by which firmware and/or the operating system discovers PCIe functions and configures them so that the OS can use them.

In simplified terms:
1. The system detects devices and bridges in the PCIe hierarchy.
2. It assigns bus/device/function addresses (BDFs) and reads configuration information.
3. It allocates required resources, including memory address ranges described by BARs.
4. The operating system identifies the device and binds a suitable driver.

A **BAR (Base Address Register)** describes a device resource, commonly a memory-mapped register area used by its driver.

Useful Linux commands:

```bash
lspci -nn       # List PCI devices and IDs
lspci -t        # Show PCIe topology
sudo lspci -vv  # Show detailed link and device information
lspci -k        # Show associated drivers
sudo dmesg | grep -i -E 'pci|pcie'
```

**Storage validation example:** If an NVMe SSD does not appear in `lspci`, investigate slot/backplane connection, power/reset, link training, switch path and BIOS/UEFI configuration. If it appears in `lspci` but no `/dev/nvme...` device is created, check driver binding, kernel messages, controller initialization and namespace availability.

---

## Q12. What is NVMe Namespace Management?

An **NVMe Namespace** is a logical block-storage unit exposed by an NVMe controller. It contains a range of LBAs and is identified by a **Namespace Identifier (NSID)**. One controller can support one or multiple namespaces, depending on its capabilities.

For example, `/dev/nvme0` refers to the controller, while `/dev/nvme0n1` commonly refers to namespace 1 exposed through that controller.

### Main Namespace Management Operations

1. **Create Namespace:** Creates a namespace with requested size/capacity and an LBA format supported by the controller. The controller returns an NSID.
2. **Attach Namespace:** Makes an existing namespace accessible to selected controller(s).
3. **Detach Namespace:** Removes a namespace's association with selected controller(s); the namespace itself can continue to exist.
4. **Delete Namespace:** Deletes the namespace.

**Important distinction:** Creating a namespace does not automatically attach it to a controller. It must be attached before that controller can expose it to the host.

```text
Check controller capabilities
          |
    Create namespace
          |
       Get NSID
          |
    Attach to controller
          |
  Verify namespace on host

Removal: Detach  ->  Delete
```

Useful `nvme-cli` checks and management commands:

```bash
sudo nvme list                         # Visible controllers and namespaces
sudo nvme list-ns /dev/nvme0           # Namespace IDs on a controller
sudo nvme id-ns /dev/nvme0n1           # Namespace information

# Management examples — replace placeholders with actual values
sudo nvme create-ns /dev/nvme0 --nsze=<blocks> --ncap=<blocks> --flbas=<format>
sudo nvme attach-ns /dev/nvme0 --namespace-id=<NSID> --controllers=<CNTLID>
sudo nvme detach-ns /dev/nvme0 --namespace-id=<NSID> --controllers=<CNTLID>
sudo nvme delete-ns /dev/nvme0 --namespace-id=<NSID>
```

The device must support namespace management, and exact options depend on the `nvme-cli` version and controller. Create, detach and delete operations change storage visibility or layout. Run them only on an approved test SSD after confirming the controller, NSID, capacity and data-protection requirements—never on the protected system drive.

---

## Q13. Explain NAND Cells, Pages, Blocks and Dies. What are SLC, MLC, TLC and QLC?

NAND Flash stores data in **cells**. Cells are grouped into pages, pages into blocks, and blocks are organized within dies (often with planes inside a die).

```text
NAND Die
  └── Plane(s)
       └── Block(s)
            └── Page(s)
                 └── NAND Cells
```

- **Cell:** Stores bits by holding charge at a programmed threshold-voltage level.
- **Page:** A group of cells and the basic unit commonly used for NAND read/program operations.
- **Block:** A group of pages and the basic erase unit. NAND erase is performed at block granularity.
- **Die:** A NAND silicon unit containing arrays of blocks/planes. Multiple dies can allow internal parallel operations.

### NAND Types

The names describe how many bits are stored in each cell:

| Type | Bits per cell | General characteristics |
|---|---:|---|
| SLC | 1 | Highest endurance and typically fastest programming; lowest density and highest cost per bit |
| MLC | 2 | Higher density than SLC; generally more endurance than TLC/QLC |
| TLC | 3 | Higher density and lower cost per bit; more complex programming and lower endurance than SLC/MLC |
| QLC | 4 | Highest density among these; generally lower endurance and more demanding error correction |

More bits per cell require more distinguishable voltage states. This increases storage density but generally makes programming and error management more complex.

**Key point:** Pages are programmed/read, blocks are erased, and SLC/MLC/TLC/QLC indicate 1/2/3/4 bits per cell respectively.

---

## Q14. What is FTL (Flash Translation Layer)?

The **Flash Translation Layer (FTL)** is the SSD controller's firmware/software layer that maps the host's logical block addresses (LBAs) to physical NAND locations.

The host addresses data using LBAs, but NAND stores data in physical pages. Because SSDs use out-of-place writes, the physical location of an LBA can change. The FTL maintains the mapping so the host can continue using the same LBA.

### Basic Working

**Read:** Host requests an LBA → FTL looks up its physical page → controller reads that page and returns the data.

**Write/update:** Host writes an LBA → controller programs the new data into a free page → FTL updates the LBA-to-physical mapping → the old page becomes invalid.

The FTL also supports flash-management functions such as garbage collection, wear leveling and bad-block management.

```text
Host LBA
   |
  FTL mapping
   |
Physical NAND page
```

**Key point:** The FTL hides NAND's physical layout and out-of-place write behavior from the host.

---

## Q15. What is Wear Leveling?

**Wear Leveling** is an SSD firmware technique that distributes erase cycles across NAND blocks so that some blocks do not wear out much earlier than others.

NAND blocks have a limited number of program/erase (P/E) cycles. The controller tracks block wear, commonly using erase counts, and moves data or directs new writes to balance usage. The FTL is updated when data is moved.

### Types of Wear Leveling

- **Dynamic Wear Leveling:** Distributes new writes among available blocks, generally choosing blocks with lower erase counts. It focuses on blocks participating in new writes.
- **Static Wear Leveling:** Also moves cold data (data that rarely changes) from lightly worn blocks so those blocks can be used for new writes. This helps balance wear across both active and inactive blocks.

**Why it matters:** It helps use NAND more evenly and extends the useful life of the SSD. It does not eliminate NAND wear; it balances it.

---

## Q16. What is Garbage Collection?

**Garbage Collection (GC)** is an internal SSD process that reclaims NAND space occupied by invalid pages so that the blocks can be reused.

Because NAND updates use out-of-place writes, old pages become invalid. Those pages cannot be reused individually until their containing block is erased.

### Basic GC Process

1. The controller selects a block with invalid pages to reclaim.
2. It reads and preserves the valid pages in that block.
3. It writes those valid pages to another free location and updates the FTL mapping.
4. It erases the original block.
5. The erased block returns to the free-block pool.

**Background GC** performs this cleanup during idle or lower-activity periods when possible, preparing free blocks before they are needed by future host writes. GC can affect write latency and contributes to internal NAND writes.

**Key point:** GC moves valid data, erases blocks containing obsolete pages, and creates reusable free blocks.

---

## Q17. What is Write Amplification?

**Write Amplification (WA)** occurs when the SSD writes more data to NAND internally than the host requested.

It happens because SSD firmware may need to move valid pages during garbage collection or wear leveling in addition to programming the host's data.

### Write Amplification Factor (WAF)

\[
\text{WAF} = \frac{\text{Total NAND writes}}{\text{Host writes}}
\]

**Example:** If the host writes 100 GB and the NAND receives 150 GB of writes:

`WAF = 150 / 100 = 1.5`

This means the NAND received 1.5 times the host-written data.

Higher WAF means more internal NAND writing, which can consume endurance faster and may affect performance because internal work competes for SSD resources. WAF depends on workload, drive fill level, firmware and SSD design.

---

## Q18. What is Over-Provisioning?

**Over-Provisioning (OP)** is physical NAND capacity reserved by the SSD for internal management and not exposed as normal host-addressable capacity.

The extra reserve gives the controller more free blocks for operations such as garbage collection, wear leveling and bad-block replacement. This can help reduce write amplification and maintain sustained performance, especially under write-heavy or nearly-full conditions.

**Example:** If an SSD contains 1,000 GB of raw NAND but exposes 960 GB to the host, 40 GB is reserved from normal host access.

`Reserved capacity = 1,000 GB - 960 GB = 40 GB`

OP percentage must be interpreted using the stated denominator (raw NAND capacity or host-visible capacity), because vendors and documents may calculate it differently.

**Key point:** OP is not a user data partition. It is reserved working capacity managed internally by the SSD controller.

## Q19. What are TRIM and UNMAP?

**TRIM** and **UNMAP** are deallocation commands that inform a storage device that specified logical blocks are no longer required by the host.

- **TRIM** is commonly associated with ATA/SATA SSDs.
- **UNMAP** is the SCSI command used with SCSI-based storage, such as SAS devices and supported SAN LUNs.
- NVMe provides a similar function through the **Dataset Management command with the Deallocate attribute**.

When a file is deleted, the operating system can notify the storage device that the file's logical blocks are no longer needed. The SSD can then avoid copying those pages during future garbage collection.

**Important:** TRIM/UNMAP do not normally erase NAND immediately. They mark the specified logical ranges as no longer required; the controller reclaims the physical NAND later.

**Linux check:**

```bash
lsblk -D
sudo fstrim -av
```

`lsblk -D` displays discard capability information. `fstrim` requests that a mounted filesystem notify the underlying storage of unused ranges, provided the filesystem and storage path support it.

---

## Q20. What is ECC? Explain Correctable and Uncorrectable Errors.

**ECC (Error Correction Code)** is used by the SSD controller to detect and correct data errors that occur when reading NAND Flash.

The controller stores error-correction information along with the data. During a read, it uses this information to check the data and correct errors within the supported correction capability.

- **Correctable error:** The error is within the ECC engine's capability, so the controller reconstructs the correct data and continues the read.
- **Uncorrectable error:** The error exceeds the correction capability. The controller cannot reliably recover the data and may return an I/O error to the host.

NAND errors can increase due to cell wear, data retention effects and electrical interference. Modern enterprise SSDs commonly use advanced ECC techniques such as LDPC.

**Key point:** ECC helps maintain data integrity, but it cannot guarantee recovery from every possible error.

---

## Q21. What is SMART? How do you check SSD Health?

**SMART (Self-Monitoring, Analysis and Reporting Technology)** provides health and operational information that helps monitor a storage device.

Common health information includes:

- Temperature and power-on hours.
- Available spare capacity and percentage used.
- Media/data integrity errors and critical warnings.
- Total data written and power cycles.

**For an NVMe SSD:**

```bash
sudo nvme smart-log /dev/nvme0
```

**For a SATA/SAS drive supported by smartmontools:**

```bash
sudo smartctl -a /dev/sdX
```

For an SSD behind a hardware RAID controller, a controller-specific utility or pass-through option may be required.

When checking health, review critical warnings, temperature, available spare, percentage used, media errors and the error log. Interpret the values using the device manufacturer's documentation.

**Key point:** SMART helps identify health degradation, but a healthy SMART report does not guarantee that a drive cannot fail.

---

## Q22. What is SSD Endurance? Explain P/E Cycles.

**SSD Endurance** is the amount of data an SSD is designed to write over its specified lifetime under defined workload and operating conditions.

**P/E stands for Program/Erase.** A P/E cycle refers to programming and erasing a NAND block. NAND cells have limited P/E endurance; repeated program and erase operations gradually wear the cells and increase the possibility of errors.

The SSD controller monitors NAND health and wear, uses wear leveling to distribute erase activity, and can retire blocks that are no longer reliable.

**Key point:** P/E cycles are a NAND endurance characteristic. SSD endurance also depends on NAND type, workload, write amplification, over-provisioning and controller/firmware design.

---

## Q23. What are TBW and DWPD?

Both are measures used to describe SSD write endurance.

- **TBW (Terabytes Written):** The total amount of host data writes an SSD is rated to handle over its specified endurance period.
- **DWPD (Drive Writes Per Day):** The number of times the SSD's full usable capacity can be written per day during the specified rating period.

### Formula

\[
\text{TBW} = \text{Capacity} \times \text{DWPD} \times 365 \times \text{Years}
\]

**Example:** A 1 TB SSD rated at 1 DWPD for five years has an approximate endurance rating of:

\[
1 \times 1 \times 365 \times 5 = 1{,}825\ \text{TB}
\]

Use consistent capacity units and check the manufacturer's actual TBW rating and warranty conditions.

**Key point:** TBW represents total rated writes, whereas DWPD represents the rated daily write workload relative to the drive's capacity.

---

## Q24. What are PLP and SPOR?

- **PLP (Power Loss Protection):** Protects against unexpected power loss. Enterprise SSDs may use stored energy, commonly from capacitors, to allow the controller to commit protected in-flight data and critical metadata to non-volatile storage.
- **SPOR (Sudden Power-Off Recovery):** Refers to the SSD's recovery process after an unexpected power interruption. When power returns, the firmware performs recovery operations to restore a consistent internal state and make the drive operational again.

| PLP | SPOR |
|---|---|
| Protects data during a power interruption. | Describes recovery after the sudden power-off. |
| Uses protection mechanisms such as stored energy in supported designs. | Uses firmware recovery procedures when the drive powers up again. |

**Key point:** PLP and SPOR are related but different. PLP helps protect data at the time power is lost; SPOR handles recovery after power is restored. The exact protection and recovery behavior depends on the SSD design.

---

## Q25. Explain iSCSI Discovery and Session Establishment.

iSCSI is a protocol that carries SCSI commands over TCP/IP. It allows a server (initiator) to access block storage provided by a remote storage target.

### 1. iSCSI Discovery

Discovery identifies the iSCSI targets available through a target portal (IP address and TCP port). In SendTargets discovery, the initiator contacts the portal and receives the available target names (IQNs).

### 2. Session Establishment

After discovery, the initiator selects a target and performs an iSCSI login. The target validates the login and any configured authentication. After a successful login, an iSCSI session is established and the initiator can send SCSI commands to the target.

### Typical Flow

```text
Server / iSCSI Initiator
        |
        |  Target Portal IP
        v
   iSCSI Discovery
        |
        |  Target IQN returned
        v
   Select Target
        |
        v
   iSCSI Login
        |
        v
   Session Established
        |
        v
   Discover Mapped LUNs
```

### Common Linux Commands

```bash
# Discover targets through a portal
iscsiadm -m discovery -t sendtargets -p <TARGET_IP>

# Log in to the selected target
iscsiadm -m node -T <TARGET_IQN> -p <TARGET_IP> --login

# Check established sessions
iscsiadm -m session

# Rescan the session for newly mapped LUNs
iscsiadm -m session --rescan

# Log out
iscsiadm -m node -T <TARGET_IQN> -p <TARGET_IP> --logout
```

iSCSI commonly uses TCP port **3260**.

**Key point:** Discovery finds available targets; login establishes the session through which SCSI commands and storage I/O are carried.

---

## Q26. Explain Fibre Channel Architecture and its important port types, WWN and WWPN.

**Fibre Channel (FC)** is a high-speed networking technology commonly used to provide block-level storage access in an enterprise SAN.

### Basic Architecture

```text
Server
  |
FC HBA
  |
FC Switch / Fabric
  |
Storage Array FC Port
  |
Mapped LUN
```

The server's FC HBA connects to an FC switch. The switch forms the fabric and provides connectivity to the storage array. The array presents LUNs to authorized hosts.

### Important FC Port Types

| Port | Meaning and purpose |
|---|---|
| **N_Port** | Node port on an end device, such as an FC HBA or storage array port. Connects to the fabric. |
| **F_Port** | Switch fabric port that connects an N_Port device to the switch. |
| **E_Port** | Expansion port used to connect one FC switch to another through an Inter-Switch Link (ISL). |

### WWN, WWPN and WWNN

- **WWN (World Wide Name):** A globally unique identifier used in Fibre Channel networks.
- **WWPN (World Wide Port Name):** Identifies a specific FC port.
- **WWNN (World Wide Node Name):** Identifies the FC node or device.

For example, a dual-port FC HBA normally has a separate WWPN for each physical port. WWPNs are commonly used when registering hosts and configuring SAN zoning.

**Key point:** WWPN identifies the individual port; WWNN identifies the node. FC switches connect devices into the fabric, while WWNs identify the devices and ports in that fabric.

---

## Q27. What is SAN Zoning? Explain Soft and Hard Zoning.

**SAN zoning** is a Fibre Channel switch configuration that controls which devices are allowed to communicate with one another within an FC fabric. It divides the fabric into logical zones.

For example, a zone can contain a server's HBA WWPN and the storage array port WWPN that the server needs to access.

### Types of Zoning

- **Soft zoning:** Controls device visibility through the fabric name service. It commonly uses WWPN-based zone membership. By itself, name-service visibility control is not necessarily the same as hardware traffic enforcement.
- **Hard zoning:** Enforces zone restrictions in the FC switch hardware. Depending on the switch and configuration, membership and enforcement can be based on switch ports or WWPNs.

The exact implementation depends on the FC switch vendor.

**Key point:** Zoning controls communication at the FC fabric level. It does not replace LUN masking, which controls which hosts can access particular storage volumes on the array.

---

## Q28. What is LUN Masking? What is a Host Group?

**LUN masking** is an access-control mechanism on a storage array. It controls which hosts are allowed to discover and access a particular LUN.

For example, if a LUN is mapped and masked to Server A, Server B should not be able to access it unless Server B is also authorized.

### Host Group

A **Host Group** is a logical collection of host identities configured on a storage array. It can contain identifiers such as:

- FC WWPNs.
- iSCSI IQNs.

Instead of mapping a LUN separately to several hosts, an administrator can map it to a host group, subject to the array's configuration and supported behavior.

### Difference

| SAN Zoning | LUN Masking |
|---|---|
| Configured on the FC fabric/switch. | Configured on the storage array. |
| Controls which FC devices can communicate. | Controls which hosts can access specific LUNs. |

**Key point:** In an FC SAN, zoning provides fabric connectivity and LUN masking provides storage-level access control. Both are commonly required for a host to access its intended LUN.

---

## Q29. What is a Storage Snapshot?

A **storage snapshot** is a point-in-time representation of a volume or dataset. It allows the data to be viewed or recovered as it existed when the snapshot was taken.

Snapshots are commonly used for:

- Recovering from accidental changes or deletion.
- Creating temporary test or development copies.
- Short-term rollback and data-protection workflows.

Many arrays create space-efficient snapshots by initially sharing data blocks with the source volume and tracking changes using techniques such as **Copy-on-Write** or **Redirect-on-Write**. The exact method depends on the storage platform.

**Key point:** A snapshot is useful for point-in-time recovery, but it is not automatically an independent backup. A snapshot stored on the same array may also be affected by failure of that array.

---

## Q30. What is the difference between Synchronous and Asynchronous Replication?

Replication maintains a copy of data on another storage system, commonly at a separate location.

- **Synchronous replication:** A write is coordinated with the remote system before the primary acknowledges it, according to the array's implementation. This can provide a near-zero or zero Recovery Point Objective (RPO) for acknowledged writes under supported failure conditions. It is sensitive to network latency and can increase write latency.
- **Asynchronous replication:** The primary acknowledges the write before the remote copy is fully updated. Changes are transferred later, so the remote system can lag behind. It supports greater distance and latency, but writes not yet replicated may be lost if the primary fails.

| Synchronous | Asynchronous |
|---|---|
| Remote write is coordinated before acknowledgement. | Primary can acknowledge before remote update completes. |
| Very low or zero RPO under supported conditions. | A non-zero RPO is possible. |
| More sensitive to network latency. | More tolerant of distance and latency. |
| Can increase host write latency. | Usually lower impact on primary write latency. |

**Key point:** Synchronous replication prioritizes keeping the remote copy up to date; asynchronous replication prioritizes lower primary write latency and supports longer-distance replication at the cost of a possible replication lag.

---

## Q31. What is the difference between Thin and Thick Provisioning?

Provisioning describes how a storage array allocates physical capacity when creating a volume or LUN.

- **Thin provisioning:** The array presents a logical capacity to the host, but physical capacity is consumed as data is written. It improves capacity utilization, but administrators must monitor the storage pool to prevent it from running out of physical space.
- **Thick provisioning:** The array reserves the volume's physical capacity when the volume is created. This gives more predictable capacity allocation, but consumes pool capacity upfront even if the host has not written all the data.

| Thin Provisioning | Thick Provisioning |
|---|---|
| Physical capacity is allocated as data is written. | Physical capacity is reserved upfront. |
| Improves capacity utilization. | Provides more predictable reserved capacity. |
| Requires monitoring for pool exhaustion and overcommitment. | Consumes capacity earlier. |

**Key point:** Thin provisioning allocates physical space on demand; thick provisioning reserves the configured capacity in advance. Thin provisioning does not create extra physical capacity, so the pool must be monitored carefully.

---

# STORAGE — PRIORITY 3 (SECONDARY)

## Q1. Explain detailed SATA Architecture, ATA fundamentals, Protocol Layers and FIS types.

**SATA (Serial Advanced Technology Attachment)** is a serial interface used to connect SATA HDDs and SSDs to a host. It uses the **ATA command set** to request storage operations and transfers those commands and data through SATA frames.

### Basic architecture

```text
Host / Operating System
        |
SATA Host Controller
        |
SATA Link and Cable
        |
SATA Device (HDD / SSD)
```

### ATA fundamentals

- **ATA** defines the storage command set used to communicate with the device.
- The host issues commands such as `IDENTIFY DEVICE`, `READ`, `WRITE`, `FLUSH CACHE` and supported SMART commands.
- **SATA** provides the serial connection and protocol layers used to transfer ATA commands, data and status between the host and device.
- A direct SATA connection is point-to-point: one host port connects to one SATA device.

### SATA protocol layers

| Layer | Main responsibility |
|---|---|
| **Application** | Handles ATA commands and command execution requests. |
| **Transport** | Places command, control and data information into Frame Information Structures (FIS). |
| **Link** | Handles frame transmission, synchronization, flow control and CRC-based error detection. |
| **Physical** | Handles electrical signaling and bit transmission over the SATA connection. |

### Important FIS types

**FIS** stands for **Frame Information Structure**. It is the frame format used to exchange commands, status, control information and data between the SATA host and device.

| FIS type | Purpose |
|---|---|
| **Register Host-to-Device** | Host sends ATA command and register information to the device. |
| **Register Device-to-Host** | Device returns register information and command status. |
| **DMA Setup** | Provides information needed to coordinate a DMA transfer. |
| **DMA Activate** | Indicates that the device is ready to proceed with a DMA data transfer. |
| **PIO Setup** | Provides information for a PIO data transfer. |
| **Data FIS** | Carries the actual data. |
| **Set Device Bits** | Communicates device status and notification information. |

**Simplified command flow:** The host sends a Register Host-to-Device FIS, the device processes the ATA command, data is transferred using the selected method, and the device returns status through an appropriate FIS.

**Key point:** ATA defines the commands; SATA defines the serial interface and the way those commands, data and status are transported. SOF, EOF and CRC are frame-control/integrity mechanisms, not separate FIS types.

---

## Q2. Explain SAS Architecture Layers and SAS Primitives.

**SAS (Serial Attached SCSI)** is a serial storage interface used in enterprise environments. It transports SCSI commands and supports SAS devices, expanders and supported SATA devices.

### SAS architecture layers

| Layer | Main responsibility |
|---|---|
| **Application** | Handles the storage command protocol presented by the host. |
| **Transport** | Transfers command and data information using the selected SAS protocol. |
| **Port** | Manages SAS ports and the PHYs that form them. |
| **Link** | Handles frames, link control, connection management and primitives. |
| **PHY** | Handles PHY-level signaling and encoding/decoding functions. |
| **Physical** | Provides the electrical interface and physical connectivity. |

### Important SAS protocols

- **SSP (Serial SCSI Protocol):** Transports SCSI commands to SAS devices.
- **STP (Serial ATA Tunneling Protocol):** Allows communication with SATA devices through SAS infrastructure.
- **SMP (Serial Management Protocol):** Used to manage and discover SAS expanders and the SAS topology.

### SAS primitives

SAS primitives are low-level ordered signaling sequences used for link initialization, connection management, frame boundaries and flow control.

| Primitive | Purpose |
|---|---|
| **OPEN** | Requests a connection to another SAS address. |
| **CLOSE** | Closes an established connection. |
| **BREAK** | Aborts or breaks a connection. |
| **SOF / EOF** | Mark the start and end of a frame. |
| **ACK / NAK** | Acknowledge successful frame reception or indicate a negative acknowledgement. |
| **RRDY** | Indicates receiver readiness. |
| **HOLD / HOLDA** | Temporarily pause transmission and acknowledge the hold condition. |
| **ALIGN** | Maintains alignment of transmitted data. |
| **IDLE** | Indicates an idle link condition. |
| **IDENTIFY** | Identifies the attached SAS device or expander and communicates identification information during link setup. |

**Link-initialization note:** SAS PHYs also use an **Out-of-Band (OOB) sequence** before normal high-speed communication. SAS OOB signaling includes **COMINIT** and **COMSAS**, followed by speed negotiation. These OOB signals are not the same category as the normal frame/link primitives listed above. **COMWAKE** and **COMRESET** are commonly associated with SATA OOB signaling; do not list them as ordinary SAS primitives.

**Key point:** SAS protocols define how commands and management information are transported; SAS primitives provide low-level link signaling, while OOB signaling initializes the physical link before normal communication begins.

---

## Q3. Explain Fibre Channel Layers in detail.

**Fibre Channel (FC)** is a high-speed storage networking technology commonly used to connect enterprise servers and storage arrays through a dedicated SAN fabric. It uses a layered architecture to transport storage protocols.

### Fibre Channel layers

| Layer | Responsibility |
|---|---|
| **FC-0 — Physical** | Defines the physical media, connectors, signaling and link speeds. |
| **FC-1 — Transmission** | Defines transmission coding, encoding/decoding and related transmission functions. |
| **FC-2 — Framing and Signaling** | Defines frame format, addressing, sequences, exchanges, and link-level flow-control mechanisms. |
| **FC-3 — Common Services** | Defines services common to multiple FC protocols or ports. |
| **FC-4 — Protocol Mapping** | Maps upper-layer protocols onto Fibre Channel. Examples include **FCP** for SCSI and **NVMe/FC** for NVMe. |

### Simplified architecture

```text
Storage Protocols (SCSI / NVMe)
             |
       FC-4: Protocol Mapping
             |
       FC-3: Common Services
             |
     FC-2: Frames and Signaling
             |
       FC-1: Transmission
             |
        FC-0: Physical
             |
       Fibre Channel Link
```

**Key point:** FC-0 and FC-1 handle the physical transmission; FC-2 handles frames and exchanges; FC-4 allows storage protocols such as SCSI and NVMe to use the Fibre Channel fabric.

---

## Q4. What is FCoE (Fibre Channel over Ethernet)?

**FCoE (Fibre Channel over Ethernet)** carries Fibre Channel frames directly over Ethernet networks. It allows supported Ethernet infrastructure to carry storage traffic and regular network traffic over converged infrastructure.

### How it works

1. The server uses a **Converged Network Adapter (CNA)** to handle Ethernet and Fibre Channel traffic.
2. Fibre Channel frames are encapsulated in Ethernet frames.
3. **FIP (FCoE Initialization Protocol)** supports discovery and setup of FCoE virtual links between FCoE nodes and forwarders.
4. The Ethernet network uses suitable **Data Center Bridging (DCB)** features, including **Priority-based Flow Control (PFC)**, to support lossless handling for the FCoE traffic class.
5. An FCoE-capable switch or **FCoE Forwarder (FCF)** forwards the traffic toward the Fibre Channel fabric and storage array.

### Simplified architecture

```text
Server
  |
Converged Network Adapter (CNA)
  |
Ethernet Network with DCB
  |
FCoE-capable Switch / FCF
  |
Fibre Channel Fabric
  |
Storage Array
```

### Important characteristics

- Carries Fibre Channel frames over Ethernet; it does not encapsulate SCSI directly in TCP/IP.
- Uses Ethernet infrastructure with appropriate DCB support for FCoE traffic.
- Supports converged networking, reducing the need for separate physical Ethernet and FC cabling in a compatible design.
- FCoE is distinct from **iSCSI**, which carries SCSI commands over TCP/IP.

**Key point:** FCoE transports Fibre Channel frames over Ethernet. It preserves Fibre Channel storage communication while using a converged Ethernet network; it is not simply Fibre Channel running over TCP/IP.

## Q5. What is NVMe over Fabrics (NVMe-oF)? What is RDMA?

**NVMe over Fabrics (NVMe-oF)** extends the NVMe command set across a network fabric so a host can access remote NVMe storage. Local NVMe normally communicates over PCIe, whereas NVMe-oF uses a supported fabric transport.

### Architecture and transports

```text
NVMe Host
    |
Storage Fabric / Network
    |
NVMe Target
    |
NVMe Storage
```

Common NVMe-oF transports include:

- **NVMe over RDMA** — uses an RDMA-capable fabric.
- **NVMe over Fibre Channel (NVMe/FC)** — uses a Fibre Channel fabric.
- **NVMe over TCP** — uses TCP/IP over Ethernet.

**RDMA (Remote Direct Memory Access)** allows a system to transfer data to or from memory on another system with low latency and reduced CPU involvement compared with a conventional networking data path. Common RDMA technologies include InfiniBand, RoCE and iWARP.

### Relationship

RDMA is one transport option for NVMe-oF; it is not another name for NVMe-oF. NVMe-oF provides remote NVMe command access, while RDMA provides an efficient way to move data between host and target memory.

**Key point:** NVMe-oF makes NVMe storage accessible across a fabric. RDMA is one supported transport that can provide low-latency, low-CPU-overhead data transfer.

---

## Q6. Explain Storage Array Architecture, including controllers, enclosures, JBOD and expanders.

A **storage array** is an enterprise system that manages multiple drives and presents logical storage to hosts. A typical array contains controllers, host-facing and drive-facing connectivity, drive enclosures, and physical HDDs or SSDs.

### Main components

- **Controllers:** Receive host I/O, manage logical storage, coordinate reads and writes, and provide functions such as RAID or pool management and cache handling.
- **Front-end ports:** Connect the array to hosts through protocols such as Fibre Channel or iSCSI.
- **Back-end ports:** Connect controllers to drive enclosures and the underlying storage.
- **Cache:** High-speed memory used to manage read and write operations. Protected-cache behavior depends on the array design.
- **Drive enclosure:** Houses the drives and provides power, cooling and internal connectivity.
- **JBOD (Just a Bunch of Disks):** A drive enclosure or shelf that presents individual drives to the connected storage system; it is not itself a RAID level. RAID or other storage management may be performed by the external controller or host.
- **SAS expander:** Allows a SAS connection to reach multiple drives or other expanders, increasing connectivity within the supported SAS topology.

### Simplified architecture

```text
                 Servers
                    |
             FC / iSCSI / Other
                    |
             Front-end Ports
                    |
             Storage Controllers
              /             \
           Cache          Back-end Ports
                                |
                         SAS Expander
                                |
                         Drive Enclosure
                                |
                           HDDs / SSDs
```

**Key distinction:** The controller processes and manages storage I/O; the enclosure houses and connects the drives; a JBOD shelf presents drives; and the expander expands SAS connectivity. Exact layouts vary by vendor and product.

---

## Q7. What is the difference between Active-Active and Active-Passive Architecture?

These terms describe how redundant controllers or nodes service storage workloads.

### Active-Active

- Both controllers are active and can service I/O according to the array design.
- Workloads may be distributed across controllers.
- It can provide higher aggregate processing capability while maintaining redundancy.
- A particular LUN may still have a preferred or optimized controller/path.

### Active-Passive

- One controller services a particular storage resource during normal operation.
- The other controller is available as the alternate or standby side for that resource.
- If the active controller fails, service can fail over to the alternate controller.
- The recovered controller may resume its preferred role after failback, depending on policy.

| Active-Active | Active-Passive |
|---|---|
| Multiple controllers can actively service workloads. | One controller normally services the resource; the other is the alternate. |
| Work may be distributed across controllers. | Alternate controller takes over during a failure. |
| May provide higher aggregate throughput. | Provides redundancy through standby/takeover. |

**Key point:** Active-Passive does not mean the standby controller is powered off. Also, real arrays may use asymmetric Active-Active designs where a LUN has a preferred controller even though both controllers are active overall. Always check the product's path and ownership behavior.

---

## Q8. What is a Storage Pool? Explain Storage Pool Management.

A **storage pool** is a logical collection of managed physical storage capacity in an array. Administrators allocate capacity from the pool to create logical volumes, which can then be presented to hosts.

### Simplified relationship

```text
Physical Drives
      |
RAID Groups / Storage Organization
      |
Storage Pool
      |
Logical Volumes
      |
LUNs / Host Presentation
      |
Hosts
```

The exact relationship between RAID groups and pools varies by storage platform; some systems abstract RAID details within the pool.

### Basic pool-management workflow

1. Identify available drives and check their health.
2. Create or select the required RAID groups or storage capacity.
3. Add the supported capacity to a storage pool.
4. Check pool health and available capacity.
5. Create volumes from the pool and choose thin or thick provisioning as required.
6. Map the volumes to the intended hosts or host groups.
7. Monitor capacity usage, performance and alerts to avoid pool exhaustion.

**Key point:** RAID or the array's protection scheme organizes and protects physical storage; the pool provides managed capacity from which logical volumes can be allocated. Pool implementation is vendor-specific.

---

---

## Q9. What are Deduplication and Compression?

Both are **data-reduction techniques** used to reduce the physical storage capacity required for data.

### 1. Deduplication

Deduplication identifies duplicate data and stores one unique copy. Other identical copies are represented using metadata or references.

**Example:** If multiple virtual machines contain the same data blocks, the storage system may store one copy of those blocks and reference it from the other virtual machines.

Deduplication can operate at different granularities, such as file-level or block-level.

### 2. Compression

Compression represents data more efficiently so that it occupies less physical space.

**Example:** A 100 MB dataset might compress to 70 MB. The actual reduction depends on how compressible the data is.

### Main difference

| Deduplication | Compression |
|---|---|
| Removes duplicate data copies. | Reduces the size of data representation. |
| Works by identifying repeated content. | Works by encoding data more efficiently. |

**Key point:** Storage systems may use deduplication and compression together. The amount of space saved depends on the data and the array implementation.

---

## Q10. What is Remote Copy?

**Remote Copy** is a storage-array data-protection feature that copies data from a primary storage system to a secondary storage system, usually at a different location.

It is used for:
- Disaster recovery.
- Business continuity.
- Remote data protection and site-level recovery.

### Basic working

```text
Primary Storage Array
        |
        |  Replication Link
        v
Secondary Storage Array
        |
   Remote Copy
```

The primary system sends updates to the secondary system according to the configured replication method. Remote Copy may use **synchronous or asynchronous replication**; the behavior depends on the product and configuration.

**Key point:** Remote Copy maintains a remote copy of storage data so that it can support recovery if the primary system or site becomes unavailable. It is not, by itself, a guarantee that every application can resume without recovery steps.

---

## Q11. What is Storage Scalability? Explain Scale Up and Scale Out.

**Storage scalability** is the ability of a storage environment to increase capacity or performance as workload requirements grow.

### 1. Scale Up (Vertical Scaling)

Scale Up means increasing the resources of an existing storage system.

Examples:
- Adding supported drives or capacity to an existing array.
- Adding an expansion enclosure to increase the capacity of that system.
- Increasing supported system resources, such as controller or cache resources, where the platform allows it.

### 2. Scale Out (Horizontal Scaling)

Scale Out means adding more storage nodes or systems and distributing capacity and, where supported, workloads across them.

Example:

```text
Existing Storage Node
          |
     Add Nodes
          v
Multiple Storage Nodes
          |
Distributed Capacity / Workload
```

### Main difference

| Scale Up | Scale Out |
|---|---|
| Increases resources within an existing system. | Adds nodes or systems to the storage environment. |
| Expansion is within the supported limits of that platform. | Capacity and workload can be distributed across multiple nodes. |

**Key point:** Scale Up expands an existing system; Scale Out expands the environment by adding systems or nodes. The available options depend on the storage architecture.

---

## Q12. Explain Storage Performance Testing using Iometer and FIO.

**Iometer** and **FIO (Flexible I/O Tester)** are workload-generation tools used to measure storage performance under controlled I/O patterns.

Common measurements include:
- **IOPS:** Number of I/O operations completed per second.
- **Throughput:** Amount of data transferred per second.
- **Latency / Response Time:** Time taken to complete an I/O.

### 1. Iometer

Iometer is commonly used through a graphical interface to configure and run storage workloads.

Typical test workflow:
1. Select the worker and storage target.
2. Configure the access specification and block size.
3. Set the read/write ratio and sequential or random access pattern.
4. Configure outstanding I/Os, runtime and ramp-up period.
5. Run the test and record IOPS, throughput and response time.

### 2. FIO

FIO is a flexible command-line I/O testing tool commonly used in Linux environments.

Important parameters:

| Parameter | Purpose |
|---|---|
| `--name` | Test name. |
| `--filename` | Test file or target. |
| `--size` | Test data size. |
| `--rw` | Read/write pattern, such as `read`, `write`, `randread` or `randwrite`. |
| `--bs` | Block size per I/O. |
| `--iodepth` | Number of outstanding I/Os per job, where supported by the selected I/O engine. |
| `--numjobs` | Number of jobs. |
| `--runtime` | Test duration. |
| `--time_based` | Runs the workload for the specified duration. |
| `--direct=1` | Uses direct I/O where supported, bypassing the normal page-cache path. |
| `--ioengine` | Selects the I/O engine. |
| `--group_reporting` | Displays grouped job results. |

**Example — 4 KB random-read workload using a dedicated test file:**

```bash
fio --name=randread \
    --filename=/mnt/test/fio.test \
    --size=10G \
    --rw=randread \
    --bs=4k \
    --iodepth=32 \
    --ioengine=libaio \
    --numjobs=1 \
    --runtime=60 \
    --time_based \
    --direct=1 \
    --group_reporting
```

FIO reports read/write IOPS, throughput, latency statistics and errors, depending on the workload.

**Important testing point:** To compare two drives fairly, keep the workload parameters and test conditions consistent. Run write workloads only against a dedicated test file or test device; never target an OS disk or a device containing important data. Ensure the test path has sufficient free space before running the test.

---

# STORAGE PRIORITY 3 — COMPLETED
