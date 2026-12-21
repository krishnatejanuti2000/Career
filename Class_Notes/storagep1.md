# STORAGE — PRIORITY 1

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

### Comparison Table

| Characteristic | RAID 5 | RAID 6 |
|---|---|---|
| Minimum drives | 3 | 4 |
| Parity | Single distributed parity | Dual distributed parity |
| Parity values | One | Two (P and Q) |
| Drive-failure tolerance | 1 drive | 2 drives |
| Usable capacity | (N − 1) × S | (N − 2) × S |
| Parity overhead | Lower | Higher |
| Partial-stripe read-modify-write | 4 I/O operations | 6 I/O operations |

### 1. RAID 5
- Uses striping with one distributed parity block per stripe.
- Can tolerate one drive failure.
- Provides more usable capacity than RAID 6 with the same number and size of drives.
- A conventional partial-stripe read-modify-write operation requires four I/O operations:
  - Read old data.
  - Read old parity.
  - Write new data.
  - Write new parity.

### 2. RAID 6
- Uses striping with two independent distributed parity values, called P and Q.
- Can tolerate two simultaneous drive failures.
- Provides less usable capacity than RAID 5 with the same number and size of drives because it uses an additional parity block.
- A conventional partial-stripe read-modify-write operation requires six I/O operations:
  - Read old data.
  - Read old P parity.
  - Read old Q parity.
  - Write new data.
  - Write new P parity.
  - Write new Q parity.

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
