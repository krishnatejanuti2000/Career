# SSD & Flash — Complete Interview Preparation Notes

## 1. HDD vs SSD

### HDD (Hard Disk Drive):
- HDD is a non-volatile storage device that stores data magnetically on rotating platters.
- It contains mechanical components such as platters, a spindle motor, an actuator arm and read/write heads.
- Data access involves mechanical movement, including seek time and rotational latency.
- It generally provides lower cost per GB and is commonly used for large-capacity storage.
- It is more sensitive to physical shock and vibration because it contains moving parts.

### SSD (Solid State Drive):
- SSD is a non-volatile storage device that primarily uses NAND flash memory to store data.
- It has no mechanical moving parts.
- It provides lower access latency and higher random I/O performance compared with HDDs.
- It consumes less power in many applications and is more resistant to physical shock and vibration.
- Its NAND flash cells have limited program/erase cycles, so SSDs require wear-management techniques.

### HDD vs SSD

| Feature | HDD | SSD |
|---|---|---|
| Storage technology | Magnetic platters | NAND flash |
| Moving parts | Yes | No |
| Access latency | Higher | Lower |
| Random I/O performance | Lower | Higher |
| Sequential performance | Depends on drive | Generally higher |
| Power consumption | Generally higher | Generally lower |
| Shock resistance | Lower | Higher |
| Cost per GB | Generally lower | Generally higher |
| Endurance | Mechanical wear and reliability limits | Limited NAND program/erase endurance |

---

## 2. SSD Architecture and SSD Controller

### SSD Architecture:
- An SSD consists of a controller, NAND flash memory packages, firmware and supporting components.
- It connects to the host system through an interface such as SATA, SAS or PCIe/NVMe.
- NAND flash stores the actual user data and internal metadata.
- The controller manages communication between the host and NAND flash.
- Multiple NAND channels allow parallel access to flash packages and improve performance.
- Depending on the design, an SSD may contain DRAM or SRAM for buffering and metadata management.
- Enterprise SSDs may also contain power-loss protection capacitors.

### SSD Controller:
- The SSD controller is the main processing component responsible for managing SSD operations.
- It processes host read and write requests.
- It manages the Flash Translation Layer (FTL).
- It performs NAND error correction using ECC.
- It manages garbage collection and wear leveling.
- It handles bad block management and NAND resource allocation.
- It manages internal data movement, performance and power-related operations.
- It monitors drive health and reports telemetry information.

### Simplified SSD Architecture

```text
             Host System
                  |
             Host Interface
             SATA / SAS /
               PCIe-NVMe
                  |
             SSD Controller
                  |
       +----------+----------+
       |          |          |
      FTL        ECC       DRAM/SRAM
       |
    NAND Channels
       |
   +---+---+---+
   |       |       |
 NAND    NAND    NAND
Package Package Package
   |       |       |
  Dies    Dies    Dies
```

- Not every SSD has a dedicated DRAM cache.
- Some SSDs use DRAM-less architectures and may use Host Memory Buffer (HMB) when supported.

---

## 3. NAND Cells, Pages, Blocks and Dies

- NAND flash is a non-volatile memory technology used in most SSDs.
- A NAND cell stores data using electrical charge or charge-trap states.
- Multiple cells are grouped into pages.
- Multiple pages are grouped into blocks.
- Multiple blocks are grouped into planes.
- A die contains one or more planes.
- A NAND package can contain one or more dies.
- Multiple NAND packages are connected to the SSD controller through NAND channels.

### NAND Hierarchy

```text
          SSD Controller
                 |
          NAND Channels
                 |
          NAND Packages
                 |
                Dies
                 |
               Planes
                 |
               Blocks
                 |
               Pages
                 |
                Cells
```

### Important NAND Operations:
- **Read:** Data is normally read at page granularity.
- **Program (Write):** Data is normally programmed at page granularity.
- **Erase:** NAND flash is erased at block granularity.
- NAND follows the erase-before-write principle.
- A previously programmed page cannot simply be overwritten in place; its containing block must eventually be erased before that physical location can be reused.

### NAND Cell Types:

| NAND type | Bits per cell |
|---|---:|
| SLC | 1 bit |
| MLC | 2 bits |
| TLC | 3 bits |
| QLC | 4 bits |

- SLC provides high endurance and generally lower latency but lower storage density.
- MLC stores more data per cell than SLC.
- TLC provides higher storage density and is widely used in SSDs.
- QLC provides higher storage density but generally has lower endurance than TLC.

**Remember:** Page = Read/Program unit; Block = Erase unit. Actual page and block sizes vary by NAND generation and manufacturer.

---

## 4. FTL (Flash Translation Layer)

- FTL stands for Flash Translation Layer.
- It is a firmware layer inside the SSD that translates host logical block addresses (LBAs) into physical NAND flash addresses.
- The host system sees the SSD as a block storage device and does not directly manage physical NAND locations.
- FTL manages logical-to-physical address mapping.
- It performs out-of-place writes because NAND cannot overwrite programmed pages directly.
- When new data is written to an LBA, the SSD writes it to a new physical page and marks the previous page as invalid.
- It updates its mapping information to point to the new physical location.
- It coordinates garbage collection, wear leveling and bad block management.
- It also manages internal metadata required for SSD operation.

### Simplified FTL Write Operation

```text
Host Write Request
        |
        v
    Logical LBA
        |
        v
        FTL
        |
        v
Find Free Physical Page
        |
        v
Write New Data
        |
        v
Invalidate Old Page
        |
        v
Update LBA-to-PBA Mapping
```

**Important:** FTL hides the physical complexity of NAND flash from the host operating system.

---

## 5. Wear Leveling

- Wear leveling is an SSD management technique used to distribute program/erase (P/E) cycles across NAND flash blocks.
- NAND blocks have limited erase endurance.
- Without wear leveling, frequently updated blocks could wear out earlier than other blocks.
- Wear leveling distributes erase operations across available blocks to improve the overall lifespan of the SSD.
- It is managed by the SSD controller's FTL.

### Types of Wear Leveling

**Dynamic Wear Leveling:**
- Distributes incoming write operations across available blocks.
- It selects blocks based on their erase counts and availability.
- It primarily manages the wear caused by new writes.

**Static Wear Leveling:**
- Moves cold data (data that does not change frequently) from blocks with low erase counts to other blocks with higher erase counts.
- It frees the low-wear blocks so they can be erased and reused for new writes.
- It helps distribute wear across blocks that otherwise would remain relatively unused.

**Important:** Wear leveling reduces uneven NAND wear; it does not eliminate NAND wear.

---

## 6. Garbage Collection

- Garbage Collection (GC) is an internal SSD process that reclaims NAND flash blocks containing invalid pages.
- NAND flash cannot overwrite programmed pages directly.
- When data is updated or deleted, the old physical page becomes invalid.
- Garbage collection identifies blocks containing both valid and invalid pages.
- It copies valid pages into another available block.
- It erases the original block so that it can be reused for future writes.
- It creates free blocks for upcoming write operations.
- Garbage collection may run in the background or during foreground I/O.
- It can temporarily affect write performance and latency because it generates additional internal I/O operations.

### Garbage Collection Process

```text
       NAND Block
            |
     +------+------+
     |             |
 Valid Pages   Invalid Pages
     |
     v
Copy Valid Pages
     |
     v
New NAND Block
     |
     v
Erase Original Block
     |
     v
Free Block Available
```

**Important:** Garbage collection helps maintain available free blocks, but moving valid pages creates additional internal writes.

---

## 7. Write Amplification (WAF)

- Write Amplification occurs when the SSD writes more data internally to NAND flash than the amount of data written by the host.
- It happens because of internal operations such as garbage collection, wear leveling and metadata updates.
- Moving valid pages during garbage collection creates additional NAND writes.
- Higher write amplification increases NAND wear and can reduce SSD endurance.
- It can also affect write performance.

### Write Amplification Formula

\[
WAF = \frac{\text{NAND Bytes Written}}{\text{Host Bytes Written}}
\]

### Example:

- Host writes 100 GB of data.
- SSD internally writes 150 GB to NAND flash.
- Therefore:

\[
WAF = \frac{150}{100} = 1.5
\]

- A WAF of 1 means the NAND writes equal the host writes.
- A WAF of 1.5 means the SSD writes 1.5 times the host-written data to NAND.
- Lower WAF generally improves endurance and write efficiency.

**Important:** WAF depends on workload characteristics, free space, garbage collection and SSD firmware behavior.

---

## 8. Over-Provisioning (OP)

- Over-Provisioning is the additional NAND flash capacity reserved by the SSD manufacturer or made available through user configuration but not exposed as normal host-usable capacity.
- It provides additional free blocks for internal SSD management.
- It helps garbage collection by providing free blocks for data movement.
- It supports wear leveling and bad block replacement.
- It can reduce write amplification.
- It can improve sustained write performance and endurance.
- Its disadvantage is that some physical NAND capacity is not available for normal host storage.

### Example:

```text
Physical NAND Capacity = 1 TB

+------------------------------+
|                              |
|       Host-Usable Space      |
|            900 GB            |
|                              |
+------------------------------+
|       Reserved OP Space      |
|            100 GB            |
+------------------------------+
```

- Physical NAND capacity = 1 TB.
- Host-usable capacity = 900 GB.
- Reserved capacity = 100 GB.

### Types:
- **Factory Over-Provisioning:** Capacity reserved by the manufacturer.
- **User Over-Provisioning:** Additional capacity reserved by the user, where supported, by reducing the amount of space made available for host data.

**Important:** Over-Provisioning improves internal SSD management by providing additional working space, but it reduces host-usable capacity.

---

## 9. TRIM and UNMAP

- TRIM and UNMAP are commands used to inform an SSD that certain logical blocks no longer contain valid data.
- When files are deleted, the operating system can notify the SSD about the corresponding logical block addresses.
- The SSD marks the corresponding data as no longer required by the host.
- This helps garbage collection avoid unnecessarily copying invalid data.
- It can reduce internal write operations and help maintain SSD performance.
- TRIM and UNMAP do not necessarily erase NAND data immediately.

### Command Terminology:

| Interface | Command |
|---|---|
| SATA | TRIM (Data Set Management) |
| SAS/SCSI | UNMAP |
| NVMe | Dataset Management with Deallocate |

### Linux Command:

```bash
sudo fstrim -av
```

- `fstrim` sends discard information for unused filesystem blocks on supported storage devices.
- `-a` applies it to all supported mounted filesystems.
- `-v` displays the amount of discarded space.

### Important:
- The operating system, filesystem, driver, controller and SSD must support the required discard operation.
- TRIM/UNMAP does not guarantee secure data erasure.
- It does not mean that the SSD immediately erases the corresponding physical NAND blocks.

---

## 10. ECC (Error Correcting Code)

- ECC stands for Error Correcting Code.
- It is a technique used to detect and correct data errors.
- NAND flash cells can develop bit errors due to program/erase wear, data retention loss, read disturb and other electrical effects.
- SSD controllers use ECC to detect and correct errors when reading data from NAND flash.
- If errors are within the correction capability of the ECC scheme, the controller can recover the original data.
- If errors exceed the correction capability, an uncorrectable read error may occur.

### Common ECC Techniques:
- **Hamming Code:** Historically used for simple error detection and correction.
- **BCH (Bose-Chaudhuri-Hocquenghem):** Supports correction of multiple bit errors.
- **LDPC (Low-Density Parity-Check):** A powerful error-correction technique used in modern NAND SSDs.

### Why ECC is important:
- Improves NAND data reliability.
- Corrects bit errors during read operations.
- Helps maintain data integrity as NAND cells wear out.
- Supports the reliable operation of high-density NAND such as TLC and QLC.

**Important:** ECC protects against certain bit errors; it does not provide RAID-level drive redundancy or replace backups.

---

## 11. SMART (Self-Monitoring, Analysis and Reporting Technology)

- SMART stands for Self-Monitoring, Analysis and Reporting Technology.
- It is a technology used by storage devices to monitor and report their health and operating conditions.
- It provides information that helps administrators identify potential drive problems.
- SSD health information may include temperature, power-on hours, power cycles, media errors, data written and remaining endurance.
- SATA SSDs expose health information through ATA SMART.
- SAS SSDs report health information through SCSI mechanisms such as LOG SENSE and Informational Exceptions.
- NVMe SSDs provide a standardized SMART/Health Information Log Page.

### Important NVMe SMART Attributes:

| Attribute | Purpose |
|---|---|
| Critical Warning | Reports critical health conditions |
| Temperature | Reports drive temperature |
| Available Spare | Reports remaining spare capacity |
| Percentage Used | Estimates the endurance consumed |
| Data Units Read | Reports host data read |
| Data Units Written | Reports host data written |
| Power Cycles | Reports number of power cycles |
| Power On Hours | Reports total operating hours |
| Unsafe Shutdowns | Reports unexpected shutdowns |
| Media and Data Integrity Errors | Reports media and data integrity errors |
| Error Information Log Entries | Reports logged error entries |

### Important Percentage Used:
- Percentage Used indicates the estimated portion of the SSD's endurance that has been consumed.
- A value of 100 indicates that the estimated endurance has been consumed, but it does not necessarily mean that the SSD has failed.
- The value can exceed 100.

### Linux Commands:

**Using NVMe CLI:**

```bash
sudo nvme smart-log /dev/nvme0
```

**Using smartctl:**

```bash
sudo smartctl -a /dev/nvme0
```

**Important:**
- SMART information helps monitor SSD health and identify warning conditions.
- SMART attributes and additional vendor-specific health indicators may vary by drive.
- A healthy SMART report does not guarantee that a drive will never fail.

---

## 12. SSD Endurance

- SSD endurance refers to the amount of data an SSD is rated to write over its specified operating life.
- NAND flash endurance is measured in program/erase (P/E) cycles.
- Repeated programming and erasing gradually wears out NAND flash blocks.
- SSD endurance depends on NAND technology, drive capacity, workload, write amplification, over-provisioning and firmware management.
- Wear leveling and garbage collection help manage NAND wear and improve the useful life of the SSD.
- Enterprise SSDs are designed and rated for different workload requirements, such as read-intensive, mixed-use and write-intensive workloads.
- SSD endurance is commonly expressed using TBW and DWPD.

### NAND Endurance:
- SLC generally provides higher endurance than MLC, TLC and QLC.
- Higher bits per cell generally increase storage density but make reliable programming more challenging.
- Actual P/E endurance depends on NAND generation, manufacturing process and product design.

**Important:** Reaching an endurance rating does not necessarily mean an SSD immediately stops working. It means the drive has reached its specified endurance limit under the manufacturer's rating conditions.

---

## 13. TBW and DWPD

### TBW (Terabytes Written):
- TBW stands for Terabytes Written.
- It represents the total amount of host data that an SSD is rated to accept over its specified endurance or warranty period.
- It is used to measure the write endurance of an SSD.
- Higher TBW generally indicates a higher rated write endurance.

### DWPD (Drive Writes Per Day):
- DWPD represents how many times the SSD's entire user capacity can be written per day over a specified warranty period.
- It is commonly used to describe enterprise SSD endurance.
- Higher DWPD indicates a higher rated daily write workload.

### DWPD Formula:

\[
DWPD = \frac{TBW}{Capacity \times 365 \times Warranty\ Years}
\]

Use consistent units for TBW and capacity.

### Example:

Assume:

- SSD capacity = 7.68 TB.
- Rated TBW = 14,016 TB.
- Warranty period = 5 years.

\[
DWPD = \frac{14016}{7.68 \times 365 \times 5}
\]

\[
DWPD = 1
\]

This means the SSD is rated for approximately one full drive-capacity write per day over five years.

### TBW vs DWPD

| TBW | DWPD |
|---|---|
| Total rated data written | Rated daily full-drive writes |
| Expressed in TB | Expressed as writes per day |
| Represents total write endurance | Normalizes endurance by capacity and warranty period |
| Commonly used for client and enterprise SSDs | Particularly useful for enterprise SSD workload comparison |

**Important:** TBW and DWPD are endurance ratings, not guarantees of the exact failure date. Warranty conditions and specified workloads matter.

---

## 14. PLP and SPOR

### PLP (Power Loss Protection):

- PLP stands for Power Loss Protection.
- It is a mechanism designed to protect SSD data during unexpected power loss.
- During normal SSD operation, some data and metadata may temporarily reside in volatile DRAM or SRAM.
- If power is suddenly lost, volatile memory cannot retain its contents.
- Enterprise SSDs with hardware PLP commonly use onboard capacitors to provide temporary power.
- When the controller detects a power failure, it uses the stored energy to flush protected data and important metadata from volatile memory to NAND flash.
- This helps prevent acknowledged data loss and FTL metadata corruption.
- PLP improves data integrity and recoverability after unexpected power loss.

### Simplified PLP Operation:

```text
       Normal SSD Operation
                |
                v
       Power Failure Detected
                |
                v
       Capacitors Provide
         Hold-Up Power
                |
                v
       Flush Protected Data
          and Metadata
                |
                v
       Save Data to NAND
                |
                v
       Controlled Shutdown
```

**Important:** The protection scope depends on the SSD design. Enterprise SSDs with full power-loss protection are designed to protect acknowledged in-flight data and critical metadata.

### SPOR (Sudden Power Off and Recovery):

- SPOR stands for Sudden Power Off and Recovery.
- It describes the SSD's sudden power-off handling and subsequent recovery behavior.
- When the SSD is powered on again, its controller firmware performs the necessary recovery operations.
- During recovery, the controller may load saved mapping information or rebuild FTL metadata when required.
- It ensures that the SSD can return to a consistent operating state.
- The SSD becomes ready for normal host I/O after the recovery sequence is complete.

### Simplified SPOR Operation:

```text
       Sudden Power Off
                |
                v
        SSD Power Removed
                |
                v
         Power Restored
                |
                v
       Controller Initialization
                |
                v
       FTL Metadata Recovery
                |
                v
        Mapping Validation
                |
                v
          SSD Ready
```

### PLP vs SPOR

| PLP | SPOR |
|---|---|
| Protects data during sudden power loss. | Handles recovery after sudden power loss. |
| Primarily acts during the power failure event. | Primarily acts when power is restored. |
| Uses hardware and firmware mechanisms, often including capacitors. | Uses controller firmware and persistent recovery metadata. |
| Helps preserve protected data and metadata. | Helps restore a consistent SSD operating state. |

**Important interview point:**

- PLP is the protection mechanism that helps preserve protected in-flight data and metadata during unexpected power loss.
- SPOR (Sudden Power Off and Recovery) describes the SSD's sudden power-off handling and subsequent recovery behavior.
- During recovery, the controller may load saved mapping information or rebuild FTL metadata before accepting normal I/O.
- SPOR terminology and implementation are vendor-specific, not a universal NVMe command.

---
