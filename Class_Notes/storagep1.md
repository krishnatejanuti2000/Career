# STORAGE — PRIORITY 1 (A+)
## Complete Interview Questions and Oral Answers

---

### Q1. What is RAID? Why do we use RAID?

RAID stands for Redundant Array of Independent Disks.

It is a storage technology that combines multiple physical drives into a logical storage arrangement.

We use RAID for four main reasons:

1. Performance — improves storage performance through parallel read and write operations, depending on the RAID level.
2. Redundancy — protects against supported drive failures.
3. Capacity — combines the capacity of multiple physical drives.
4. Availability — helps keep data accessible when a supported drive failure occurs.

Different RAID levels provide different combinations of performance, capacity and fault tolerance.

---

### Q2. Explain RAID 0, RAID 1, RAID 5 and RAID 6.

**RAID 0 — Striping**

- Requires a minimum of 2 drives.
- Divides data into blocks and distributes them across multiple drives.
- Improves performance through parallel operations.
- Does not provide redundancy.
- Failure of any member drive causes the RAID 0 data set to become inaccessible.

**RAID 1 — Mirroring**

- Requires a minimum of 2 drives for a two-drive mirror.
- Stores identical data on both drives.
- Provides redundancy.
- A two-drive mirror can tolerate one drive failure.
- Usable capacity is approximately the capacity of one drive.

**RAID 5 — Striping with Distributed Parity**

- Requires a minimum of 3 drives.
- Distributes data and parity across the drives.
- Can tolerate one drive failure.
- Missing data can be reconstructed using the surviving data and parity.

**RAID 6 — Striping with Dual Distributed Parity**

- Requires a minimum of 4 drives.
- Maintains two independent parity values per stripe.
- Can tolerate two simultaneous drive failures.
- Provides greater fault tolerance than RAID 5, but has higher parity overhead.

---

### Q3. What is the difference between RAID 0 and RAID 1?

RAID 0 uses striping, whereas RAID 1 uses mirroring.

In RAID 0, data is divided into blocks and distributed across multiple drives. This improves performance through parallel operations, but it does not provide redundancy.

In RAID 1, identical data is written to both mirror drives. This provides redundancy because one drive can fail while the other continues serving data.

For two equal-sized 1 TB drives:

- RAID 0 provides approximately 2 TB usable capacity.
- RAID 1 provides approximately 1 TB usable capacity.

RAID 0 focuses on performance and capacity, whereas RAID 1 focuses on data redundancy and availability.

---

### Q4. How do you calculate RAID usable capacity?

For equal-sized drives, the usable capacity depends on the RAID level.

The formulas are:

- RAID 0 = N × S
- RAID 1 (two-drive mirror) = S
- RAID 5 = (N − 1) × S
- RAID 6 = (N − 2) × S
- RAID 10 = (N / 2) × S

Here:

- N = Number of drives
- S = Capacity of the smallest drive

For example, if we have four 1 TB drives:

**RAID 5:**

(4 − 1) × 1 TB = 3 TB usable capacity.

**RAID 6:**

(4 − 2) × 1 TB = 2 TB usable capacity.

**RAID 10:**

(4 / 2) × 1 TB = 2 TB usable capacity.

For mixed-sized drives, RAID capacity calculations generally use the smallest drive capacity. Some additional capacity on larger drives may remain unused.

Actual host-visible capacity can be lower because of metadata, formatting and controller reservations.

---

### Q5. Explain striping, mirroring and parity.

**Striping:**

Striping divides data into smaller blocks and distributes those blocks across multiple drives.

It helps improve performance by allowing parallel operations.

RAID 0 uses striping.

**Mirroring:**

Mirroring stores identical copies of data on two or more drives.

It provides redundancy because another copy is available if one drive fails.

RAID 1 uses mirroring.

**Parity:**

Parity is calculated information stored across drives. It helps reconstruct missing data when a supported drive failure occurs.

RAID 5 uses distributed single parity, whereas RAID 6 uses distributed dual parity.

---

### Q6. What is XOR parity calculation?

XOR stands for Exclusive OR.

It is a logical operation commonly used to calculate parity in RAID 5.

The XOR truth table is:

| A | B | A XOR B |
|---|---|---------|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

For example:

Disk 1: 1010
Disk 2: 0110
Parity: 1100

If Disk 1 fails, the controller can reconstruct its data using the surviving data and parity.

Parity: 1100
Disk 2: 0110
Reconstructed Disk 1: 1010

The important point is that XOR allows the RAID controller to reconstruct missing information using surviving data and parity.

---

### Q7. How do you create and manage RAID?

We can create RAID using hardware RAID or software RAID.

**1. Hardware RAID**

For hardware RAID, I generally use the RAID controller's management utility, such as StorCLI for supported Broadcom/MegaRAID controllers.

First, identify the available controllers:

    sudo storcli show

Inspect the controller:

    sudo storcli /c0 show

Identify the physical drives:

    sudo storcli /c0/eall/sall show

Create a RAID 5 virtual drive using three physical drives:

    sudo storcli /c0 add vd type=raid5 drives=252:0,252:1,252:2

Verify the virtual drives:

    sudo storcli /c0/vall show

Verify the physical drive status:

    sudo storcli /c0/eall/sall show

Before creating RAID, I verify the controller, enclosure IDs, slot IDs, drive compatibility and whether the drives contain required data.

**2. Software RAID**

For Linux software RAID, I use the mdadm utility.

First, identify the available drives:

    lsblk

Create a RAID 5 array using three dedicated test drives:

    sudo mdadm --create /dev/md5 --level=5 --raid-devices=3 /dev/sda /dev/sdb /dev/sdc

Check the RAID synchronization or rebuild progress:

    cat /proc/mdstat

Check detailed array information:

    sudo mdadm --detail /dev/md5

Examine RAID metadata on an individual drive:

    sudo mdadm --examine /dev/sda

To demonstrate a drive failure and rebuild:

    sudo mdadm --manage /dev/md5 --fail /dev/sda

    sudo mdadm --manage /dev/md5 --remove /dev/sda

    sudo mdadm --manage /dev/md5 --add /dev/sdd

Monitor the rebuild:

    watch cat /proc/mdstat

After rebuild completion, verify the array again:

    sudo mdadm --detail /dev/md5

These commands must be used only with verified dedicated test drives. RAID creation and management operations can destroy existing data.

---

### Q8. What is a Hot Spare?

A Hot Spare is an unused compatible drive reserved to replace a failed RAID member automatically.

The working process is:

1. A RAID member drive fails.
2. The RAID controller detects the failure.
3. It identifies an eligible Hot Spare.
4. Rebuild begins.
5. Missing data is reconstructed onto the Hot Spare.
6. After a successful rebuild, RAID redundancy is restored.

There are two important types:

**Local or Dedicated Hot Spare:**

It is reserved for a particular RAID group.

**Global Hot Spare:**

It is available to eligible RAID groups managed by the controller.

A Hot Spare helps reduce the time during which a RAID group operates without full redundancy.

---

### Q9. How do you configure a Hot Spare using StorCLI?

First, identify the available drives and their enclosure and slot IDs.

    sudo storcli /c0/eall/sall show

To configure a Global Hot Spare:

    sudo storcli /c0/e252/s4 add hotsparedrive

To configure a Dedicated Hot Spare for drive group 0:

    sudo storcli /c0/e252/s4 add hotsparedrive dgs=0

Verify the configuration:

    sudo storcli /c0/eall/sall show

    sudo storcli /c0 show

Here:

- c0 represents controller 0.
- e252 represents the example enclosure ID.
- s4 represents example slot 4.
- dgs=0 means the spare is dedicated to drive group 0.

The actual controller, enclosure, slot and drive-group IDs must be obtained from the controller output.

---

### Q10. How do you identify whether a physical drive belongs to a RAID group?

For hardware RAID, I use StorCLI.

    sudo storcli /c0/eall/sall show

I check important fields in the output:

- EID:Slt — Enclosure ID and slot.
- DID — Device ID.
- DG — Drive Group number.
- State — Physical drive state.
- Size — Drive capacity.

For example, if a drive shows DG=0 and State=Onln, it means that the physical drive is an online member of drive group 0.

Other important states include:

- GHS — Global Hot Spare.
- DHS — Dedicated Hot Spare.
- UGood — Unconfigured Good drive.

A hot spare is not an ordinary active member of a RAID group.

For Linux software RAID, I use:

    cat /proc/mdstat

    sudo mdadm --detail /dev/md0

    sudo mdadm --examine /dev/sdX

The mdadm --detail command shows array membership, whereas mdadm --examine checks RAID metadata on an individual device.

---

### Q11. What is the difference between RAID 10 and RAID 01?

RAID 10 means RAID 1 + RAID 0.

It creates mirrored pairs first and then stripes data across those mirror pairs.

RAID 01 means RAID 0 + RAID 1.

It creates striped sets first and then mirrors one complete stripe set to another.

**RAID 10:**

- Minimum 4 drives.
- Mirroring happens first.
- Striping happens across mirrored pairs.
- Can tolerate multiple drive failures if at least one drive remains operational in each affected mirror pair.

**RAID 01:**

- Minimum 4 drives.
- Striping happens first.
- One striped set is mirrored to another.
- A failure in one stripe set can cause the entire set to be treated as failed.

Both generally provide approximately 50% usable capacity with equal-sized drives.

RAID 10 generally provides better multiple-drive failure tolerance than RAID 01.

---

### Q12. What is the difference between RAID 5 and RAID 6?

RAID 5 and RAID 6 both use block-level striping with distributed parity.

The main difference is the number of parity blocks and their fault tolerance.

**RAID 5:**

- Maintains one parity block per stripe.
- Requires a minimum of 3 drives.
- Can tolerate one drive failure.
- Has lower parity overhead.
- Provides higher usable capacity for the same number of drives.

**RAID 6:**

- Maintains two independent parity blocks per stripe.
- Requires a minimum of 4 drives.
- Can tolerate two simultaneous drive failures.
- Has higher parity overhead.
- Provides lower usable capacity for the same number of drives.

RAID 6 offers greater fault tolerance than RAID 5, whereas RAID 5 offers more usable capacity.

---

### Q13. What is the difference between HDD and SSD?

HDD stands for Hard Disk Drive, whereas SSD stands for Solid State Drive.

**HDD:**

- Uses magnetic platters to store data.
- Contains mechanical components such as a spindle motor, actuator arm and read/write heads.
- Has mechanical seek time and rotational latency.
- Generally has higher random-access latency.
- Generally has lower cost per GB.

**SSD:**

- Uses NAND flash memory to store data.
- Has no moving mechanical components.
- Uses an SSD controller to manage storage operations.
- Has lower random-access latency and generally higher random IOPS.
- Generally has higher cost per GB.
- NAND flash has limited Program/Erase endurance.

So, HDDs use mechanical magnetic storage, whereas SSDs use electronic NAND flash storage.

---

### Q14. Explain SSD architecture and the role of the SSD controller.

An SSD mainly consists of three components:

**1. SSD Controller**

The SSD controller is the brain of the SSD.

Its responsibilities include:

- Receiving commands from the host.
- Managing NAND read, write and erase operations.
- Translating logical block addresses into physical NAND locations through the Flash Translation Layer.
- Performing wear leveling.
- Managing garbage collection.
- Handling bad-block management.
- Implementing error correction and other device-management functions.

**2. NAND Flash**

NAND flash provides persistent data storage.

It is organized into cells, pages, blocks and dies.

Important operational rules:

- Reads generally happen at page granularity.
- Programs or writes generally happen at page granularity.
- Erases happen at block granularity.

**3. DRAM Cache**

DRAM is present in some SSD designs.

It can store FTL mapping information and assist with buffering and other internal operations.

Not every SSD has DRAM; DRAM-less SSDs also exist.

Simplified architecture:

Host
  |
SATA / SAS / PCIe
  |
SSD Controller
  |
  +------ DRAM (if present)
  |
  +------ NAND Flash

---

### Q15. What is NVMe? Why was it introduced?

NVMe stands for Non-Volatile Memory Express.

It is a high-performance storage protocol designed primarily for non-volatile memory devices, especially NAND flash-based SSDs, connected through PCIe.

NVMe was introduced because older storage interfaces and command protocols could not efficiently utilize the performance and parallelism of modern flash-based SSDs.

NVMe uses PCIe connectivity to provide high-speed communication between the host and the NVMe SSD.

Its important features include:

1. PCIe connectivity — provides high-speed communication.
2. Multiple Submission and Completion Queues — supports multiple command submission and completion queues.
3. High queue depth — allows many commands to remain outstanding.
4. Parallel command processing — allows multiple commands to be processed concurrently.
5. Efficient command processing — reduces protocol overhead and makes better use of flash-storage performance.

Therefore, NVMe was introduced to improve storage performance, reduce latency and efficiently utilize the capabilities of modern SSDs.

---

### Q16. Explain NVMe architecture and working.

NVMe architecture consists of the application, operating system, NVMe driver, host memory, NVMe controller and NAND flash.

The Submission Queue and Completion Queue are located in host memory.

**Working:**

1. An application requests a read or write operation.
2. The operating system and NVMe driver prepare the NVMe command.
3. The driver places the command into the Submission Queue in host memory.
4. The host updates the Submission Queue Tail Doorbell to notify the NVMe controller.
5. The NVMe controller fetches the command from host memory using DMA over PCIe.
6. The controller processes the command and performs the requested storage operation.
7. For a READ, the controller transfers data into host memory buffers identified by PRP entries, using DMA.
8. The controller writes a completion entry into the Completion Queue.
9. The controller can notify the host using an MSI-X interrupt, or the host driver can detect completion through polling.
10. The NVMe driver reads the completion entry and checks the command status.
11. The host updates the Completion Queue Head Doorbell to indicate that it has consumed the completion entry and freed queue space.

**Important terms:**

- SQ — Submission Queue; the host places commands here.
- CQ — Completion Queue; the controller places completion entries here.
- DMA — Direct Memory Access; transfers data between the controller and host memory.
- PRP — Physical Region Page; identifies physical host-memory pages used for data transfer.
- MSI-X — An interrupt mechanism used to notify the host about command completion.
- Polling — The host driver checks the Completion Queue for new entries.
- SQ Tail Doorbell — Notifies the controller about newly submitted commands.
- CQ Head Doorbell — Notifies the controller about completion entries consumed by the host.

---

### Q17. What is the difference between an NVMe controller and a namespace?

**NVMe Controller:**

The NVMe controller manages communication between the host and the SSD's internal storage.

It processes NVMe commands and manages internal SSD operations.

Example Linux device node:

    /dev/nvme0

**NVMe Namespace:**

A namespace is a logical storage space made available by an NVMe controller.

It contains logical blocks that the host can access.

Example Linux device node:

    /dev/nvme0n1

The difference is:

- /dev/nvme0 represents the NVMe controller character device.
- /dev/nvme0n1 represents Namespace 1 as a block device that the operating system can access.

An NVMe controller may expose one or more namespaces, depending on its capabilities and configuration.

---

### Q18. What are NVMe Admin Commands? Explain their uses.

NVMe Admin Commands are used to manage, configure, identify and monitor an NVMe controller.

Important Admin Commands include:

| Admin Command | Purpose |
|----------------|---------|
| Identify | Retrieves controller or namespace information |
| Get Log Page | Retrieves health, error and other supported log information |
| Get Features | Reads supported feature settings |
| Set Features | Changes supported feature settings |
| Abort | Requests cancellation of a command |
| Create I/O Queue | Creates an I/O Submission or Completion Queue |
| Delete I/O Queue | Deletes an I/O Queue |
| Firmware Image Download | Downloads a firmware image |
| Firmware Commit | Commits a downloaded firmware image |
| Namespace Management | Creates or deletes supported namespaces |

These commands are used for controller identification, monitoring, configuration and management.

Actual command availability depends on controller capabilities and the NVMe specification revision.

---

### Q19. What are NVMe I/O Commands?

NVMe I/O Commands are used to perform normal storage operations on a namespace.

Important examples include:

**1. Read:**
Reads data from a namespace.

**2. Write:**
Writes data to a namespace.

**3. Flush:**
Requests that volatile write data be committed to non-volatile storage.

**4. Write Zeroes:**
Writes zeroes to specified logical blocks.

**5. Compare:**
Compares supplied data with data stored in the namespace.

**6. Dataset Management:**
Handles logical block management, including deallocation operations where supported.

The main difference is that Admin Commands manage the controller, whereas I/O Commands perform normal data operations.

---

### Q20. Which NVMe CLI commands are used to identify drives and check firmware?

For NVMe device identification and monitoring, I use the nvme-cli utility.

First, check the installed utility version:

    nvme version

List NVMe devices:

    nvme list

Identify the controller:

    nvme id ctrl /dev/nvme0

Older nvme-cli 2.x syntax:

    nvme id-ctrl /dev/nvme0

Identify the namespace:

    nvme id ns /dev/nvme0n1

Older syntax:

    nvme id-ns /dev/nvme0n1

To check the firmware revision, I use the Identify Controller command:

    nvme id ctrl /dev/nvme0

The firmware revision is displayed in the **fr** field.

To check SSD health information:

    nvme log smart /dev/nvme0

Older syntax:

    nvme smart-log /dev/nvme0

Current nvme-cli 3.x groups commands, while older 2.x versions commonly use hyphenated command names. The available syntax depends on the installed version.

---

### Q21. How do you update NVMe firmware?

I follow a controlled firmware-update procedure.

**Step 1 — Record the current firmware version**

    nvme id ctrl /dev/nvme0

**Step 2 — Download the approved firmware image**

I obtain the correct firmware image from the SSD vendor and verify its compatibility with the device.

**Step 3 — Download the firmware to the NVMe controller**

    nvme fw download /dev/nvme0 --fw=/path/to/firmware.bin

**Step 4 — Commit the firmware**

    nvme fw commit /dev/nvme0 --slot=1 --action=1

Here:

- --slot=1 is an illustrative firmware slot. I first check the supported slots.
- --action=1 means replace and activate the selected image at the next reset in this example.

**Step 5 — Perform the required reset**

Firmware Commit does not automatically reset the device. The required activation and reset procedure depends on controller and platform support.

**Step 6 — Verify the update**

    nvme id ctrl /dev/nvme0

    nvme log smart /dev/nvme0

I verify the new firmware revision and the device's health.

Before performing the update, I check the vendor release notes, compatibility requirements and recovery procedure. I never interrupt the update unless the vendor's procedure permits it.

---

### Q22. What is the difference between DAS, SAN and NAS?

**DAS — Direct Attached Storage**

DAS is directly connected to a server.

Examples include internal SATA, SAS or NVMe drives and directly attached JBOD enclosures.

**SAN — Storage Area Network**

SAN provides remote block-level storage to servers through a dedicated storage network or fabric.

Common technologies include Fibre Channel and iSCSI.

**NAS — Network Attached Storage**

NAS provides file-level storage over an IP network.

It allows clients to access shared files and directories.

Common protocols include NFS and SMB/CIFS.

**Main differences:**

| DAS | SAN | NAS |
|-----|-----|-----|
| Directly attached storage | Storage network/fabric | IP network |
| Usually host-specific | Shared block storage | Shared file storage |
| SATA, SAS, NVMe | FC, iSCSI, NVMe-oF | NFS, SMB |

---

### Q23. What is the difference between block-level and file-level storage?

**Block-Level Storage:**

Block-level storage presents storage as addressable logical blocks to the host.

The host operating system manages partitions and filesystems.

Examples include internal SSDs and SAN LUNs.

**File-Level Storage:**

File-level storage presents files and directories through a filesystem-sharing protocol.

The storage system manages the filesystem and provides shared file access to clients.

Examples include NAS systems using NFS or SMB.

The main difference is that block storage provides addressable blocks, whereas file storage provides files and directories.

---

### Q24. What is the difference between SATA and SAS?

SATA stands for Serial Advanced Technology Attachment.

SAS stands for Serial Attached SCSI.

**SATA:**

- Uses ATA commands.
- Commonly used in client and cost-sensitive storage.
- Generally supports single-port drive connectivity.
- Uses SATA host controllers.
- Has a simpler expansion architecture.

**SAS:**

- Uses SCSI commands.
- Commonly used in enterprise storage.
- Supports dual-port devices.
- Uses SAS HBAs or RAID controllers.
- Supports SAS expanders for connecting multiple devices.

SATA is commonly used for cost-sensitive storage, whereas SAS is widely used in enterprise storage environments where features such as dual-port connectivity and SAS expansion are important.

---

### Q25. What is the difference between Fibre Channel and iSCSI?

Both Fibre Channel and iSCSI are used to connect servers to remote block-level storage.

**Fibre Channel:**

- It is a dedicated storage-network technology.
- Uses Fibre Channel HBAs and FC switches.
- Commonly carries SCSI commands through FCP.
- Uses WWNs and WWPNs for device and port identification.
- Uses a Fibre Channel fabric for communication.

**iSCSI:**

- Transports SCSI commands over TCP/IP.
- Uses Ethernet networks.
- Commonly uses an Ethernet NIC and a software iSCSI initiator.
- Uses initiator and target IQNs for identification.
- Commonly uses TCP port 3260.

The main difference is that Fibre Channel uses a dedicated storage fabric, whereas iSCSI transports SCSI commands over standard IP networks using TCP/IP.

---

### Q26. What is a LUN? How is it mapped to a host?

LUN stands for Logical Unit Number.

Technically, a LUN identifies a logical unit presented by a storage target. In everyday enterprise-storage terminology, LUN is also commonly used to refer to the presented logical block-storage volume.

A typical LUN mapping process is:

1. Create or select a storage pool.
2. Create a volume from the available storage capacity.
3. Assign a LUN identifier.
4. Register the host in the storage array.
5. Configure the host identity, such as WWPN for Fibre Channel or IQN for iSCSI.
6. Map the LUN to the host or host group.
7. Apply the required access controls.
8. Discover the LUN from the host.
9. Verify its capacity and accessibility.

After successful mapping and discovery, the host can access the presented block storage.

---

### Q27. What is Multipathing?

Multipathing provides multiple physical or logical paths between a server and a storage device.

It is commonly used in enterprise SAN environments to provide path redundancy and maintain storage availability.

Important benefits include:

1. **Path Redundancy:** Multiple paths are available between the server and storage.
2. **Failover:** If one path fails, I/O can continue through another healthy path.
3. **Failback:** When the failed path becomes healthy again, it can be restored according to the configured policy.
4. **Load Balancing:** I/O can be distributed across available paths, depending on the configured multipath policy.

For example, if a server is connected to a storage array through two independent paths and Path 1 fails, I/O can continue through Path 2, provided the alternate path and multipath configuration are healthy.

In Linux, I use the following commands:

Check multipath devices:

    multipath -ll

Check the multipath service:

    systemctl status multipathd

Check block devices:

    lsblk

The multipath -ll output shows the multipath device, WWID, path groups, individual paths and their states.

As a validation engineer, I would also verify that I/O continues through the alternate healthy path when one path fails.
