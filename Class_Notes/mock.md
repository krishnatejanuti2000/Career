# Study Syllabus

## 1. Storage

### RAID
- RAID fundamentals
- Striping, Mirroring and Parity
- RAID 0, RAID 1, RAID 5, RAID 6
- RAID 3 and RAID 4
- RAID 50 and RAID 60
- RAID 5 vs RAID 6
- RAID 10 vs RAID 01
- RAID 10 vs RAID 01 Diagrams
- RAID capacity calculation
- XOR Parity Calculation
- RAID Controller vs HBA
- Hardware RAID vs Software RAID
- RAID creation and management
- RAID Initialization
- RAID Consistency Check
- Patrol Read
- ORCE and ORLM
- Hot Spare
- Local vs Global Hot Spare
- RAID degraded state and rebuild
- RAID Copyback
- mdadm Commands
- StorCLI Commands

### SSD & Flash
- HDD vs SSD
- SSD architecture and SSD Controller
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

### NVMe
- NVMe architecture and working
- NVMe Submission Queue and Completion Queue
- NVMe Admin vs I/O Queues
- NVMe Admin Commands
- NVMe CLI Commands
- NVMe Namespace Management
- NVMe Firmware Version and Firmware Update
- NVMe over Fabrics
- RDMA

### SATA, SAS & SCSI
- SATA vs SAS
- Detailed SATA Architecture and FIS
- SATA Protocol Layers
- SAS Architecture Layers and Primitives
- SAS Expanders
- SAS PHYs and Ports
- SAS WWN
- SCSI Architecture
- SCSI CDB and Commands

### SAN, NAS & Enterprise Storage
- DAS vs SAN vs NAS
- Block-Level vs File-Level Storage
- FC vs iSCSI
- FC Architecture and Port Types
- Detailed FC Layers
- FCoE
- WWN and WWPN
- iSCSI Discovery and Session Establishment
- LUN fundamentals and mapping
- LUN Masking
- Host Groups
- SAN Zoning
- Soft vs Hard Zoning
- Multipathing fundamentals
- Path Failover and Failback
- Storage Array Architecture
- Active-Active vs Active-Passive
- Storage Pool Management
- Snapshots
- Synchronous vs Asynchronous Replication
- Remote Copy
- Thin vs Thick Provisioning
- Deduplication
- Compression
- Storage Scalability
- Detailed Iometer and FIO Configuration
- Advanced Storage Performance Analysis

---

## 2. Servers

### Server Hardware & Architecture
- Server Architecture
- Physical Server Components
- Rack, Tower and Blade Server Comparisons
- Backplane and Connectivity
- PSU Fundamentals
- CPU Architecture
- Detailed CPU ALU and Control Unit
- Memory Architecture
- Detailed Memory Hierarchy
- DIMM Types
- DDR Generations
- PCI vs PCI-X
- PCIe Generations and Lanes

### BIOS, Firmware & Logic
- BIOS
- BIOS vs UEFI
- Detailed BIOS Configuration
- CMOS and CMOS Battery
- POST
- Firmware Fundamentals
- Firmware Update Procedures
- Firmware Programming Procedures
- Driver vs Firmware
- Microprocessor vs Microcontroller
- CPLD
- CPLD Architecture and Firmware

### Out-of-Band Management
- BMC
- Vendor-Specific BMC Names
- IPMI and ipmitool Commands
- Redfish
- Dediprog

---

## 3. Python

### Data Types & Functions
- Python Data Types
- Lists, Tuples and Dictionaries
- List vs Tuple
- Dictionary Operations
- Less Common Built-in Functions
- Functions
- Function Arguments
- *args
- Lambda Functions
- filter() and reduce()
- Generators

### Object-Oriented Programming (OOP)
- Classes and Objects
- self, init and super()
- Class, Instance and Static Variables
- Inheritance
- Types of Inheritance
- Multiple Inheritance
- MRO

### Memory & Coding
- Python Memory Management
- Advanced Python Memory Management
- Reference Counting
- Additional Advanced Language Concepts
- Regular Expressions
- IP Address Validation
- Python Coding Problems
- Python Coding Exercises

### Pytest
- Pytest Fundamentals
- Pytest Fixtures
- Pytest Execution
- Pytest Test Selection
- Pytest Test Ordering

---

## 4. Testing

### Testing Types & Design
- Smoke Testing
- Sanity Testing
- Retesting
- Regression Testing
- Regression vs Retesting
- Practical Release Testing Scenarios
- White Box, Black Box and Grey Box Testing
- Equivalence Partitioning
- Boundary Value Analysis
- Error Guessing
- Performance and Security Testing

### Lifecycles, Agile & Defects
- SDLC and STLC
- Waterfall and V-Model
- Agile Methodology
- Scrum Planning
- Detailed Scrum Terminology
- Test Case Design
- RTM
- Entry and Exit Criteria
- Test Execution and Reporting
- Bug Life Cycle
- Bug Reporting
- Bug Configuration

---

## 5. Virtualization

### Hypervisor & ESXi
- Virtualization Fundamentals
- Hypervisor
- Type 1 vs Type 2 Hypervisor
- ESXi Architecture
- Detailed ESXi Architecture
- ESXi Installation
- ESXi 7 vs ESXi 8

### Virtual Machines
- Virtual Machine
- VM Creation
- Virtual Machine File Extensions
- VM Clone
- Template
- Template Deployment
- Snapshot
- Snapshot vs Backup
- Snapshot vs Clone
- Clone vs Template
- Detailed VM Resource Management

### Storage, Networking & Clusters
- Datastore
- VMFS
- Virtual Switch (vSwitch)
- Standard vs Distributed vSwitch
- vCenter
- vMotion
- Storage vMotion
- Detailed Cluster Configuration
- HA
- Advanced HA Configuration
- FT
- Advanced FT Requirements
- DRS

---

## 6. Linux

### Installation, Boot & Services
- Linux OS Installation
- Linux Booting Process
- Process Management
- Service and Run-Level Management
- Kernel Modules
- Logs and Troubleshooting
- Package Management
- Package Managers

### Storage & Filesystems
- Disk and Partition Management
- Linux Storage Commands
- Filesystem Management
- Detailed Filesystem Hierarchy
- Soft Link vs Hard Link
- Multipath Verification

### Users, Networking & Commands
- User Management
- File Permissions
- Advanced File Permissions
- Networking Fundamentals
- IP Address and Subnet Mask
- DNS
- Linux-to-Windows File Transfer
- Linux Commands
- Additional Linux Commands

---

## 7. Git

- Git Repository
- Git Commands
- Git Push vs Pull
- Git Merge
- Basic Branching Workflow

---

## 8. Version Awareness

- Current Ubuntu Version
- Current RHEL Version
- ESXi Version Differences
- Platform-Specific Firmware Versions

------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

## **1. RAID Fundamentals**

### **RAID: Redundant Array of Independent Disks**

\- RAID combines multiple physical drives into a single logical storage arrangement.

### **We use RAID because:**

- It can improve storage performance, including read and write operations, depending on the RAID level.
- It provides redundancy and protection against supported drive failures in redundant RAID levels.
- It combines the storage capacity of multiple physical drives into a logical storage unit.
- RAID is not a replacement for backup because it does not protect against accidental deletion, ransomware or every type of data corruption.

## **2. Striping, Mirroring and Parity**

### **Striping:**

- Striping divides data into blocks and distributes those blocks across multiple drives.
- It improves performance through parallel I/O operations.
- Striping alone does not provide redundancy or fault tolerance.
- Block-level striping is used in RAID 0, RAID 4, RAID 5 and RAID 6, as well as in the striping components of RAID 10, RAID 01, RAID 50 and RAID 60.
- RAID 3 uses byte-level striping, while RAID 2 uses bit-level striping.

### **Mirroring:**

- Mirroring writes identical copies of data to two or more drives.
- It provides redundancy and protects against supported drive failures.
- Read performance can improve because read requests may be serviced by different mirror drives.
- It is used in RAID 1, RAID 10 and RAID 01.

### **Parity:**

- Parity is redundant information calculated from data blocks using mathematical operations.
- XOR is used to calculate single parity in RAID 3, RAID 4 and RAID 5.
- RAID 6 uses two types of parity information, called P and Q.
- Parity allows missing data to be reconstructed after supported drive failures.

## **3. RAID 0**

- RAID 0 is a non-redundant RAID level.
- It requires a minimum of 2 drives.
- It follows block-level striping, where data blocks are distributed across all drives in the RAID group.
- It does not provide redundancy or fault tolerance against drive failures.
- It improves read and write performance through parallel I/O operations.
- It utilizes the combined capacity of all drives in the RAID group.
- Its usable capacity is `N × capacity of the smallest drive`.
- If even one drive fails, the entire RAID 0 array becomes inaccessible because parts of the data are distributed across all the drives.

## **4. RAID 1**

- RAID 1 is a redundant RAID level.
- It requires a minimum of 2 drives.
- It follows the mirroring technique, where the same data is written to both drives in a two-drive mirror.
- A two-drive RAID 1 configuration can withstand one drive failure.
- Read performance can improve because read requests can be serviced by either drive in the mirror.
- Write performance generally does not improve because the same data must be written to both drives.
- For two equal-capacity drives, usable capacity is 50% of the total raw capacity.
- Its usable capacity is equal to the capacity of one drive in a standard two-drive mirror.

## **5. RAID 2**

- RAID 2 is a historical RAID level.
- It follows bit-level striping, where data is distributed bit by bit across multiple data disks.
- It uses dedicated ECC disks to store error-correction information.
- It uses Hamming-code-based ECC to detect and correct certain bit-level errors.
- It requires a minimum of 3 drives, with the exact data and ECC disk configuration depending on the data width and ECC requirements.
- Classic RAID comparisons list fault tolerance of one drive failure.
- Unlike RAID 1, it stores error-correction information instead of maintaining a complete duplicate copy of the data.
- RAID 2 is rarely used in modern storage systems because of its complexity and the ECC mechanisms already available inside modern drives.

## **6. RAID 3**

- RAID 3 is a redundant RAID level.
- Its classical configuration requires a minimum of 3 drives (2 data drives + 1 dedicated parity drive).
- It follows byte-level striping with dedicated parity, where data is distributed byte by byte across multiple data drives.
- It can tolerate one drive failure using parity information to reconstruct the missing data.
- It provides good performance for large sequential read and write operations because all drives participate in data transfers.
- Its usable capacity is `(N-1) × capacity of the smallest drive` because one drive's worth of capacity is reserved for parity.
- It performs poorly for small random I/O because all member drives must participate in each I/O operation, limiting concurrent independent requests.
- RAID 3 is rarely used in modern storage systems; RAID 5 is generally preferred.

## **7. RAID 4**

- RAID 4 is a redundant RAID level.
- It requires a minimum of 3 drives (2 data drives + 1 dedicated parity drive).
- It follows block-level striping with dedicated parity, where data blocks are distributed across data drives and parity information is stored on a separate dedicated drive.
- It can tolerate one drive failure using parity information to reconstruct the missing data.
- Its usable capacity is `(N-1) × capacity of the smallest drive` because one drive's worth of capacity is reserved for parity.
- It provides good random read performance because data blocks can be accessed independently.
- Its write performance is limited because every write operation requires a parity update on the same dedicated parity drive, creating a write bottleneck.
- RAID 4 is rarely used in modern storage systems because RAID 5 uses distributed parity and avoids the dedicated parity disk bottleneck.

## **8. RAID 5**

- RAID 5 is a redundant RAID level.
- It requires a minimum of 3 drives.
- It follows block-level striping with distributed parity, where data blocks and parity blocks are distributed across all drives in the RAID group.
- It can tolerate one drive failure using parity information to reconstruct the missing data.
- Its usable capacity is `(N-1) × capacity of the smallest drive` because one drive's worth of capacity is reserved for parity.
- It provides good read performance through parallel I/O operations.
- Write performance is generally slower than RAID 0 because parity information must be calculated and updated during write operations.
- For small random partial-stripe writes, RAID 5 commonly has a write penalty of 4 physical I/O operations (2 reads + 2 writes).
- Full-stripe writes can avoid the additional old-data and old-parity reads.
- If a second drive fails while the array is already degraded due to a first drive failure, the array cannot reconstruct all the missing data.

## **9. RAID 6**

- RAID 6 is a redundant RAID level.
- It requires a minimum of 4 drives.
- It follows block-level striping with distributed double parity, where two sets of parity information (P and Q) are distributed across all drives in the RAID group.
- It can tolerate up to two simultaneous drive failures using double-parity information to reconstruct the missing data.
- Its usable capacity is `(N-2) × capacity of the smallest drive` because two drives' worth of capacity are reserved for parity.
- It provides good read performance through parallel I/O operations.
- Write performance is generally slower than RAID 5 because two sets of parity information must be calculated and updated.
- For small random partial-stripe writes, RAID 6 commonly has a write penalty of 6 physical I/O operations (3 reads + 3 writes).
- Full-stripe writes can avoid the additional old-data and old-parity reads.
- It provides greater fault tolerance than RAID 5, making it suitable for larger-capacity storage arrays.

## **10. RAID 10 (RAID 1+0)**

- RAID 10 is a nested redundant RAID level that combines RAID 1 (Mirroring) and RAID 0 (Striping).
- It requires a minimum of 4 drives for a conventional nested configuration.
- It first creates mirrored pairs of drives using RAID 1 and then stripes data across those mirrored pairs using RAID 0.
- It can tolerate multiple drive failures, provided no two failed drives belong to the same mirrored pair.
- It provides high read and write performance because of striping and does not require parity calculations.
- Its usable capacity is `(N/2) × capacity of the smallest drive`, because 50% of the raw capacity is used for two-way mirroring.
- It provides better fault tolerance than RAID 01 for many drive-failure patterns.

## **11. RAID 01 (RAID 0+1)**

- RAID 01 is a nested redundant RAID level that combines RAID 0 (Striping) and RAID 1 (Mirroring).
- It requires a minimum of 4 drives.
- It first creates striped sets of drives using RAID 0 and then mirrors those entire striped sets using RAID 1.
- It provides redundancy through mirroring.
- A single drive failure makes its entire RAID 0 stripe set unavailable, leaving the other stripe set as the surviving copy.
- A subsequent drive failure in the surviving stripe set can cause complete array failure.
- Its usable capacity is `(N/2) × capacity of the smallest drive`, because 50% of the raw capacity is used for two-way mirroring.
- It provides lower fault tolerance than RAID 10 for many drive-failure patterns.

## **12. RAID 50 (RAID 5+0)**

- RAID 50 is a nested redundant RAID level that combines RAID 5 (Distributed Parity) and RAID 0 (Striping).
- It requires a minimum of 6 drives (two RAID 5 groups with a minimum of 3 drives each).
- It first creates multiple RAID 5 groups and then stripes data across those RAID 5 groups using RAID 0.
- It can tolerate one drive failure in each RAID 5 group using parity information to reconstruct the missing data.
- It can withstand multiple drive failures as long as no RAID 5 group loses more than one drive.
- Its usable capacity is `(N-G) × capacity of the smallest drive`, where G is the number of RAID 5 groups.
- It provides good read and write performance compared to a single RAID 5 group by distributing I/O across multiple RAID 5 groups.
- It provides better scalability and fault tolerance than a single RAID 5 group.

## **13. RAID 60 (RAID 6+0)**

- RAID 60 is a nested redundant RAID level that combines RAID 6 (Distributed Double Parity) and RAID 0 (Striping).
- It requires a minimum of 8 drives (two RAID 6 groups with a minimum of 4 drives each).
- It first creates multiple RAID 6 groups and then stripes data across those RAID 6 groups using RAID 0.
- It can tolerate up to two drive failures in each RAID 6 group using double-parity information to reconstruct the missing data.
- It can withstand multiple drive failures as long as no RAID 6 group loses more than two drives.
- Its usable capacity is `(N-2G) × capacity of the smallest drive`, where G is the number of RAID 6 groups.
- It provides good read performance and higher fault tolerance than RAID 50.
- Write performance is generally slower than RAID 50 because each RAID 6 group must calculate and update two sets of parity information.
- It is suitable for large-capacity enterprise storage systems where higher fault tolerance is required.

## **14. RAID 5 vs RAID 6**

| Feature                                   | RAID 5                               | RAID 6                      |
| ----------------------------------------- | ------------------------------------ | --------------------------- |
| Minimum drives                            | 3                                    | 4                           |
| Striping                                  | Block-level                          | Block-level                 |
| Parity                                    | Single distributed parity            | Double distributed parity   |
| Fault tolerance                           | 1 drive                              | Up to 2 drives              |
| Usable capacity                           | (N-1) × S                            | (N-2) × S                   |
| Read performance                          | Good                                 | Good                        |
| Write performance                         | Better than RAID 6 in many workloads | Generally lower than RAID 5 |
| Small random partial-stripe write penalty | 4                                    | 6                           |

- RAID 5 uses one parity calculation, whereas RAID 6 uses two sets of parity information, P and Q.
- RAID 6 provides greater fault tolerance than RAID 5.
- RAID 6 is often preferred for larger-capacity arrays where rebuilds can take longer and protection against a second drive failure is important.

## **15. RAID 10 vs RAID 01**

| Feature          | RAID 10                                                         | RAID 01                                                             |
| ---------------- | --------------------------------------------------------------- | ------------------------------------------------------------------- |
| Combination      | RAID 1+0                                                        | RAID 0+1                                                            |
| Minimum drives   | 4                                                               | 4                                                                   |
| Construction     | Stripe of mirrors                                               | Mirror of stripes                                                   |
| Fault tolerance  | Multiple failures if each mirror pair retains a surviving drive | First failure disables an entire stripe set                         |
| Usable capacity  | 50%                                                             | 50%                                                                 |
| Rebuild behavior | Rebuilds the failed member from its surviving mirror            | Rebuilds the failed stripe-set member from the surviving stripe set |

**Important:**

- RAID 10 creates mirrored pairs first and then stripes across those pairs.
- RAID 01 creates striped sets first and then mirrors those sets.
- RAID 10 generally provides better fault tolerance because failures in separate mirror pairs can be tolerated.
- In RAID 01, after one drive failure disables a stripe set, another failure in the surviving stripe set causes array failure.

## **16. RAID 10 vs RAID 01 Diagrams**

### **RAID 10 — Stripe of Mirrors**

```
                  RAID 10
                     |
                  RAID 0
                 /       \
                /         \
          RAID 1           RAID 1
         /     \           /     \
        D1     D2         D3     D4
        |      |           |      |
        A1     A1          A2     A2
        A3     A3          A4     A4
        A5     A5          A6     A6
```

- D1 and D2 are mirrored.
- D3 and D4 are mirrored.
- RAID 0 stripes data across the two mirror pairs.

### **RAID 01 — Mirror of Stripes**

```
                  RAID 01
                     |
                  RAID 1
                 /       \
                /         \
          RAID 0           RAID 0
         /     \           /     \
        D1     D2         D3     D4
        |      |           |      |
        A1     A2          A1     A2
        A3     A4          A3     A4
        A5     A6          A5     A6
```

- D1 and D2 form the first RAID 0 stripe set.
- D3 and D4 form the second RAID 0 stripe set.
- RAID 1 mirrors the two complete stripe sets.

## **17. RAID Capacity Calculation**

### **General formula**

Let:

- `N` = total number of active drives in the RAID configuration.
- `S` = capacity of the smallest drive.
- `G` = number of parity groups in RAID 50 or RAID 60.

| RAID level | Usable capacity                                 |
| ---------- | ----------------------------------------------- |
| RAID 0     | N × S                                           |
| RAID 1     | S for a standard mirror                         |
| RAID 2     | Depends on the data width and ECC configuration |
| RAID 3     | (N-1) × S                                       |
| RAID 4     | (N-1) × S                                       |
| RAID 5     | (N-1) × S                                       |
| RAID 6     | (N-2) × S                                       |
| RAID 10    | (N/2) × S                                       |
| RAID 01    | (N/2) × S                                       |
| RAID 50    | (N-G) × S                                       |
| RAID 60    | (N-2G) × S                                      |

*These formulas assume equal-sized drives or use the smallest drive's capacity. RAID 10 and RAID 01 assume two-way mirrors, and the RAID 50/60 formulas assume equal-sized parity groups. Dedicated hot spares are excluded from N.*

### **Examples**

| Configuration              | Calculation | Usable capacity |
| -------------------------- | ----------- | --------------- |
| 4 × 1 TB RAID 0            | 4 × 1       | 4 TB            |
| 2 × 1 TB RAID 1            | 1 × 1       | 1 TB            |
| 4 × 1 TB RAID 5            | (4-1) × 1   | 3 TB            |
| 4 × 1 TB RAID 6            | (4-2) × 1   | 2 TB            |
| 4 × 1 TB RAID 10           | (4/2) × 1   | 2 TB            |
| 6 × 1 TB RAID 50, 2 groups | (6-2) × 1   | 4 TB            |
| 8 × 1 TB RAID 60, 2 groups | (8-4) × 1   | 4 TB            |

## **18. XOR Parity Calculation**

- XOR stands for Exclusive OR.
- It is a bitwise logical operation used to calculate single parity in RAID 3, RAID 4 and RAID 5.
- RAID 6 uses XOR for P parity and Galois-field arithmetic for Q parity.
- RAID 50 and RAID 60 inherit the parity mechanisms of their RAID 5 and RAID 6 groups.

### **XOR truth table**

| Input A | Input B | Output |
| ------- | ------- | ------ |
| 0       | 0       | 0      |
| 0       | 1       | 1      |
| 1       | 0       | 1      |
| 1       | 1       | 0      |

### **Write calculation example — 3-drive RAID 5**

Assume two data blocks and one parity block:

```
Drive 1 Data = 1010
Drive 2 Data = 1100

Parity = D1 XOR D2

          1010
      XOR 1100
      --------
          0110

Parity = 0110
```

### **Rebuild calculation example — Drive 2 fails**

```
Drive 1 Data = 1010
Parity       = 0110

Missing Data = D1 XOR Parity

               1010
           XOR 0110
           --------
               1100

Reconstructed Drive 2 Data = 1100
```

**Important:** In RAID 6, P parity is ordinary XOR parity. Q parity uses a different calculation based on Galois-field arithmetic, allowing the array to reconstruct data after two drive failures.

## **19. RAID Controller vs HBA**

### **RAID Controller:**

- A RAID controller is a hardware adapter that manages physical drives and creates logical RAID volumes.
- It performs RAID operations such as striping, mirroring and parity calculations.
- Depending on the controller model, it may have a dedicated processor and cache memory.
- Some controllers provide protected write-back cache using a battery backup unit or supercapacitor.
- It presents configured virtual drives or logical volumes to the operating system.

### **HBA (Host Bus Adapter):**

- An HBA connects storage devices to the host system.
- In its normal pass-through mode, it exposes individual physical drives to the operating system instead of creating hardware RAID virtual drives.
- It is commonly used for JBOD configurations and software-defined storage solutions such as ZFS and Ceph.
- Some controller products support both RAID mode and HBA mode.

**Main difference:** A RAID controller manages hardware RAID, whereas an HBA generally exposes physical drives for host-level management.

## **20. Hardware RAID vs Software RAID**

### **Hardware RAID:**

- Hardware RAID is managed by a dedicated physical RAID controller.
- The controller's firmware and processor handle RAID operations independently of the host operating system.
- It may provide protected cache memory for improved write performance.
- It presents logical RAID volumes to the operating system.
- Its disadvantages include additional hardware cost and dependence on compatible controller hardware for recovery or migration.

### **Software RAID:**

- Software RAID is managed by the host operating system.
- It uses the host CPU and memory to perform RAID operations.
- In Linux, software RAID is commonly managed using `mdadm` and the kernel's MD subsystem.
- It is cost-effective and does not require a dedicated hardware RAID controller.
- It provides greater hardware flexibility, but depends on correct operating-system configuration and recovery procedures.

## **21. RAID Creation and Management**

- RAID creation involves selecting compatible physical drives and choosing the required RAID level.
- The administrator configures parameters such as the stripe size, read policy and write policy where supported.
- The RAID controller creates a virtual drive or logical volume from the selected physical drives.
- RAID can be configured through the controller's BIOS/UEFI configuration utility or vendor management tools.
- It can also be managed from the operating system using utilities such as `StorCLI` or `mdadm`.
- After creation, the administrator initializes the RAID volume and checks its health and redundancy status.
- Ongoing management includes monitoring drive health, replacing failed drives, managing hot spares, rebuilding arrays and running consistency checks.
- Online capacity expansion and RAID level migration are possible only when supported by the controller and the selected configuration.

## **22. RAID Initialization**

RAID initialization prepares a newly created virtual drive for use. The initialization method depends on the RAID controller.

### **Fast Initialization:**

- Fast initialization quickly clears selected metadata areas of the virtual drive.
- It does not necessarily overwrite the entire disk.
- The exact areas overwritten depend on the controller.
- For example, some Dell PERC controllers overwrite the first and last 8 MB.

### **Full Initialization:**

- Full initialization writes across the entire virtual drive.
- It overwrites existing data and file systems.
- It can take significantly longer than fast initialization.
- During full initialization, host access may be unavailable, depending on the controller.

### **Background Initialization (BGI):**

- BGI is an automated background process performed on newly created redundant RAID virtual drives.
- It establishes or verifies mirror or parity information across the member drives.
- It runs while the virtual drive is available for host access on supported controllers.
- It may affect performance while the operation is running.
- It does not normally run on RAID 0 virtual drives.

**Important:** Fast initialization, full initialization and BGI are different operations. Do not describe all initialization as simply writing zeros across every drive.

## **23. RAID Consistency Check**

- A consistency check is a background operation that verifies the consistency of parity or mirror information in a redundant RAID array.
- It scans the RAID stripes and compares the calculated redundancy information with the stored parity or mirror information.
- If an inconsistency is detected, the controller may correct it according to its implementation.
- It helps identify parity or mirror inconsistencies before a drive failure occurs.
- It is commonly scheduled periodically in enterprise storage environments.
- It may affect storage performance while running.

**Difference between BGI and Consistency Check:**

- BGI is generally triggered automatically when a new redundant RAID virtual drive is created.
- A consistency check is an operation that can be started or scheduled on an existing redundant RAID virtual drive.

## **24. Patrol Read**

- Patrol Read is a preventive background operation performed by a RAID controller to identify possible physical drive media errors.
- It scans configured physical drives for potential problems that could lead to drive failure.
- When an error is detected, the controller takes corrective action depending on the RAID configuration and the type of error.
- If redundancy allows recovery, the controller may use the available RAID information to reconstruct unreadable data.
- Patrol Read runs as a background task, with controller resources adjusted according to the current I/O workload.
- It helps identify drive problems before they cause data loss.

### **Patrol Read vs Consistency Check**

| Patrol Read                                       | Consistency Check                                        |
| ------------------------------------------------- | -------------------------------------------------------- |
| Checks physical drive media for potential errors. | Checks parity or mirror consistency across RAID stripes. |
| Focuses on physical drive health.                 | Focuses on RAID redundancy consistency.                  |
| Helps identify potential media failures.          | Helps identify parity or mirror inconsistencies.         |

## **25. OCE and ORLM — RAID Expansion and Migration**

### **OCE (Online Capacity Expansion):**

- OCE is the process of increasing the usable capacity of an existing RAID virtual drive.
- It may involve adding one or more physical drives to an existing RAID configuration.
- The controller redistributes or reconstructs data across the updated drive layout.
- On supported controllers, this operation can be performed while the virtual drive remains online.
- Performance may be affected while the expansion is running.

### **ORLM (Online RAID Level Migration):**

- ORLM is the process of changing an existing RAID virtual drive from one RAID level to another.
- For example, a controller may support migration from RAID 5 to RAID 6.
- It allows administrators to change the RAID protection level without recreating the entire storage configuration.
- On supported controllers, migration can be performed while the virtual drive remains online.
- Performance may be affected during migration.
- Some vendors use the shorter abbreviation RLM for RAID Level Migration.

**Important:** Not every RAID-level conversion or expansion is supported by every controller. Supported source levels, target levels and drive configurations are vendor-specific.

## **26. Hot Spare**

- A hot spare is an additional standby physical drive assigned to protect a redundant RAID array.
- It remains idle until an eligible drive failure occurs.
- When an active member drive fails, the controller can automatically assign the hot spare and initiate a rebuild.
- It reduces the delay between drive failure and the beginning of the rebuild process.
- The hot spare must have sufficient usable capacity and meet the controller's compatibility requirements, such as drive type, interface and sector format.
- A hot spare does not increase the usable capacity of the RAID virtual drive.

## **27. Local vs Global Hot Spare**

### **Local (Dedicated) Hot Spare:**

- A local hot spare is assigned to a specific RAID drive group.
- It can replace a failed drive only in the assigned drive group.
- It provides dedicated standby protection for that group.

### **Global Hot Spare:**

- A global hot spare is available to protect multiple eligible RAID drive groups managed by the same controller.
- It can be assigned to a compatible failed member drive in an eligible drive group.
- It offers greater flexibility when multiple RAID groups are managed by one controller.

| Local Hot Spare                     | Global Hot Spare                             |
| ----------------------------------- | -------------------------------------------- |
| Assigned to a specific drive group. | Available to multiple eligible drive groups. |
| Protects its assigned group.        | Can protect any compatible eligible group.   |
| Dedicated protection.               | Flexible protection.                         |

## **28. RAID Degraded State and Rebuild**

### **RAID Degraded State:**

- A RAID degraded state occurs when one or more drives fail within the fault-tolerance limit of a redundant RAID level.
- The RAID virtual drive generally remains online and accessible to the host.
- The array operates with reduced redundancy.
- Read and write performance may be affected because missing data may need to be reconstructed during I/O operations.
- The array is at increased risk of data loss if additional drive failures exceed its fault-tolerance limit.

### **RAID Rebuild:**

- RAID rebuild is the process of reconstructing missing data onto a replacement physical drive or an activated hot spare.
- The controller uses the surviving data and parity or mirror information to reconstruct the missing data.
- When the rebuild completes successfully, the RAID array returns to its optimal or fully redundant state.
- During rebuild, performance may be affected because additional I/O resources are used.
- If additional drives fail beyond the RAID level's fault-tolerance limit, the array may become unrecoverable.

## **29. RAID Copyback**

- RAID Copyback is the process of copying reconstructed data from an activated hot spare back to a replacement drive installed in the original failed drive slot.
- When a drive fails, the hot spare can take over and rebuild the missing data.
- After the failed drive is replaced, the controller can copy the data from the hot spare to the newly inserted replacement drive.
- Once copyback completes, the hot spare can return to its standby state.
- It restores the original physical drive arrangement and makes the hot spare available for future failures.
- Copyback and automatic replacement behavior depend on the RAID controller and its configuration.

## **30. mdadm Commands**

- `mdadm` is the Linux command-line utility used to create, manage, assemble and monitor software RAID arrays.
- It works with the Linux kernel's MD (Multiple Device) subsystem.

### **Check RAID status:**

```
cat /proc/mdstat
```

### **Create a RAID 5 array:**

```
sudo mdadm --create /dev/md0 --level=5 --raid-devices=3 /dev/sdX /dev/sdY /dev/sdZ
```

### **Check detailed array information:**

```
sudo mdadm --detail /dev/md0
```

### **Examine RAID metadata on a drive:**

```
sudo mdadm --examine /dev/sdX
```

### **List detected array configurations:**

```
sudo mdadm --detail --scan
```

### **Mark a drive as failed:**

```
sudo mdadm --manage /dev/md0 --fail /dev/sdX
```

### **Remove a failed drive:**

```
sudo mdadm --manage /dev/md0 --remove /dev/sdX
```

### **Add a replacement drive:**

```
sudo mdadm --manage /dev/md0 --add /dev/sdW
```

### **Assemble an existing array:**

```
sudo mdadm --assemble --scan
```

### **Stop a RAID array:**

```
sudo mdadm --stop /dev/md0
```

### **Remove RAID metadata from a drive:**

```
sudo mdadm --zero-superblock /dev/sdX
```

**Important:** The drive names above are placeholders. RAID creation and metadata removal can destroy existing data. The `--zero-superblock` command should only be used on a drive that has been safely removed from the array and is intended for reuse. Never run these commands against a system or data drive without verifying the device identity and having appropriate backups.

## **31. StorCLI Commands**

- StorCLI stands for Storage Command Line Interface.
- It is a command-line management utility used for Broadcom/LSI MegaRAID hardware RAID controllers.
- It is used to inspect controllers, physical drives, virtual drives and RAID operations.

### **Show controller information:**

```
storcli /c0 show
```

### **Show detailed controller information:**

```
storcli /c0 show all
```

### **Show all physical drives:**

```
storcli /c0/eall/sall show
```

### **Show all virtual drives:**

```
storcli /c0/vall show
```

### **Show drive group information:**

```
storcli /c0/dall show
```

### **Create a RAID 5 virtual drive:**

```
storcli /c0 add vd type=raid5 drives=E:S,E:S,E:S
```

### **Assign a global hot spare:**

```
storcli /c0/eE/sS add hotsparedrive
```

### **Assign a dedicated hot spare to drive group 0:**

```
storcli /c0/eE/sS add hotsparedrive dgs=0
```

### **Show virtual drive initialization progress:**

```
storcli /c0/v0 show init
```

### **Start virtual drive initialization:**

```
storcli /c0/v0 start init
```

### **Start full initialization:**

```
storcli /c0/v0 start init full
```

### **Start a consistency check:**

```
storcli /c0/v0 start cc
```

### **Check consistency-check progress:**

```
storcli /c0/v0 show cc
```

### **Check RAID migration progress:**

```
storcli /c0/v0 show migrate
```

### **Start a rebuild manually, when required by the controller:**

```
storcli /c0/eE/sS start rebuild
```

### **Show physical drive information:**

```
storcli /c0/eE/sS show
```

**Command notation:**

- `c0` = Controller 0.
- `eE` = Actual enclosure ID.
- `sS` = Actual physical drive slot number.
- `v0` = Virtual Drive 0.
- `dgs=0` = Dedicated to drive group 0.

The enclosure and slot IDs must be obtained from the controller inventory. Command availability and syntax can vary by StorCLI version and controller model. Some systems use `storcli64` or Dell's `perccli` instead.
