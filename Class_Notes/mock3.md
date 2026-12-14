# SATA, SAS and SCSI – Interview Preparation Notes

## 1. SATA vs SAS

### What is SATA?

- SATA stands for **Serial Advanced Technology Attachment**.
- It is a serial interface used to connect storage devices such as HDDs and SSDs to a host.
- SATA is based on the ATA command set.
- It is commonly used in desktops, laptops and cost-effective storage systems.

### What is SAS?

- SAS stands for **Serial Attached SCSI**.
- It is a serial storage interface designed for enterprise environments.
- SAS uses the SCSI command set for communication with SAS storage devices.
- It supports features such as dual-port connectivity, expanders, multiple paths and enterprise-level error handling.

### SATA vs SAS

| Feature | SATA | SAS |
|---|---|---|
| Full form | Serial Advanced Technology Attachment | Serial Attached SCSI |
| Command set | ATA | SCSI |
| Primary usage | Consumer and cost-effective storage | Enterprise storage |
| Common maximum interface speed | 6 Gbps for SATA III | 12 Gbps per lane for SAS-3 |
| Device connectivity | Typically point-to-point | Point-to-point links with expander support |
| Dual-port support | Generally single-port | Supports dual-port drives |
| Expanders | Port Multiplier support in compatible systems | SAS Expanders |
| Command queuing | Native Command Queuing (NCQ) | SCSI tagged command queuing |
| Multiple paths | Not normally supported by a standard SATA drive | Supported with dual-port drives and suitable infrastructure |
| Full-duplex capability | Full-duplex physical link | Full-duplex communication |
| Drive compatibility | SATA drives work with compatible SATA controllers | SAS controllers can support both SAS and SATA drives |
| Enterprise usage | Nearline, backup and cost-sensitive storage | Enterprise and mission-critical storage |

### Important Compatibility Points

- A SATA drive can be connected to a compatible SAS controller.
- SAS supports SATA devices through the **SATA Tunneled Protocol (STP)**.
- A SAS drive cannot be connected directly to a standard SATA controller because the SATA controller does not understand the SAS protocol.
- A SAS backplane can support both SAS and SATA drives when designed for that compatibility.

### SATA vs SAS Connectors

- SATA commonly uses separate data and power connectors.
- SAS commonly uses a combined drive connector arrangement for data and power.
- SAS connectors provide support for the additional connectivity requirements of SAS devices.

### When Would You Choose SATA or SAS?

**SATA:**
- Cost-effective storage.
- Backup and archival workloads.
- High-capacity nearline storage.
- Workloads where enterprise SAS features are not required.

**SAS:**
- Enterprise servers.
- Mission-critical storage.
- High-availability storage configurations.
- Systems requiring dual-port connectivity and multiple paths.

---

## 2. Detailed SATA Architecture and FIS

### SATA Architecture

SATA uses a layered architecture consisting of four layers:

1. Application Layer
2. Transport Layer
3. Link Layer
4. Physical Layer (PHY)

### SATA Architecture Layers

| Layer | Responsibility |
|---|---|
| Application Layer | Handles ATA commands and device operations |
| Transport Layer | Packages command, control and data information into FIS structures |
| Link Layer | Handles frame transmission, CRC, encoding and link-level control |
| Physical Layer | Handles electrical signalling and transmission over the SATA connection |

### 1. Application Layer

- Responsible for ATA command execution.
- Handles command and device-register operations.
- Initiates operations such as Read, Write and Identify Device.

### 2. Transport Layer

- Responsible for transferring command and control information between the host and device.
- Packages information into a structure called a **Frame Information Structure (FIS)**.
- Receives FIS structures and passes their contents to the appropriate upper-layer logic.

### 3. Link Layer

- Responsible for reliable frame transmission and reception.
- Adds frame boundaries and CRC information.
- Performs encoding and decoding.
- Handles link-level flow control using primitives.

### 4. Physical Layer

- Responsible for transmitting and receiving serial data.
- Handles electrical signalling.
- Performs link initialization and speed negotiation.
- Uses differential signal pairs for communication.

### What is FIS?

- FIS stands for **Frame Information Structure**.
- It is the basic protocol structure used to transfer commands, status, control information and data over SATA.
- The Transport Layer constructs FIS structures.
- The Link Layer handles their transmission.

### Important SATA FIS Types

| FIS Type | Type Value | Purpose |
|---|---|---|
| Register Host to Device | 27h | Host sends ATA command and register information to the device |
| Register Device to Host | 34h | Device sends status and register information to the host |
| DMA Activate Device to Host | 39h | Device requests the host to begin a DMA data transfer |
| DMA Setup | 41h | Establishes DMA transfer information |
| Data FIS | 46h | Carries actual data between host and device |
| BIST Activate | 58h | Used for built-in self-test operations |
| PIO Setup Device to Host | 5Fh | Provides information for a PIO data transfer |
| Set Device Bits | A1h | Communicates device status and related information |

### Important FIS Types Explained

**1. Register Host to Device FIS**

- Sent from host to device.
- Carries ATA command and register information.
- Used to initiate commands such as Read, Write and Identify Device.

**2. Register Device to Host FIS**

- Sent from device to host.
- Carries device status and register information.
- Helps the host understand the result or state of an operation.

**3. Data FIS**

- Carries actual data between host and device.
- Used during data-transfer operations.

**4. DMA Setup FIS**

- Provides information needed to establish a DMA transfer.
- Helps coordinate the data-transfer operation.

**5. PIO Setup FIS**

- Used to establish information required for a PIO data transfer.
- Sent from device to host.

**6. Set Device Bits FIS**

- Used by the device to communicate status information.
- Can also indicate interrupt-related information.

### Example: SATA Read Operation

1. The host prepares an ATA Read command.
2. The host sends a Register Host to Device FIS.
3. The device processes the command.
4. The device transfers the requested data using Data FIS structures.
5. The device reports completion or status through an appropriate status FIS.
6. The host processes the result.

### Example: SATA Write Operation

1. The host prepares an ATA Write command.
2. The host sends a Register Host to Device FIS.
3. The device prepares to receive data.
4. Data is transferred from host to device using Data FIS structures.
5. The device processes the received data.
6. The device reports the command status to the host.

---

## 3. SATA Protocol Layers

SATA communication depends on interaction between its four protocol layers.

### Application Layer

- Handles ATA command execution.
- Uses ATA command and control registers.
- Examples: READ DMA, WRITE DMA, IDENTIFY DEVICE and FLUSH CACHE.

### Transport Layer

- Converts command, control and data information into FIS structures.
- Identifies the appropriate FIS type.
- Passes received FIS information to the Application Layer.

### Link Layer

- Transmits and receives FIS frames.
- Adds frame boundaries.
- Performs CRC generation and checking.
- Handles primitives and link-level flow control.
- Uses 8b/10b encoding in SATA generations up to SATA III.

### Physical Layer

- Handles the electrical connection.
- Transmits and receives serial signals.
- Uses differential signalling.
- Performs out-of-band signalling and link initialization.

### SATA Link Initialization

When a SATA host and device are connected:

1. The PHY detects the connection.
2. The host and device perform out-of-band signalling.
3. They establish communication.
4. The link speed is negotiated.
5. The link enters an operational state.
6. The host can begin sending SATA commands.

### Important SATA OOB Signals

| Signal | Purpose |
|---|---|
| COMRESET | Host initiates a reset or link initialization sequence |
| COMINIT | Device indicates its presence and starts link initialization |
| COMWAKE | Used during the out-of-band communication sequence to establish the link |

### Important SATA Link Primitives

| Primitive | Purpose |
|---|---|
| ALIGN | Used for alignment and timing-related operations |
| SOF | Indicates the beginning of a frame |
| EOF | Indicates the end of a frame |
| HOLD | Requests the receiving side to pause transmission |
| HOLDA | Acknowledges a HOLD request |
| R_OK | Indicates successful frame reception |
| R_ERR | Indicates a frame reception error |
| X_RDY | Indicates readiness to transmit a frame |
| R_RDY | Indicates readiness to receive a frame |

### Important Interview Point

- FIS belongs to the SATA Transport Layer.
- Primitives are used by the SATA Link Layer for link-level control.
- The PHY handles the actual electrical transmission and reception.

---

## 4. SAS Architecture Layers and Primitives

### SAS Architecture

SAS is a layered architecture that defines communication between SAS initiators, targets and expanders.

The main layers are:

1. Application Layer
2. Transport Layer
3. Port Layer
4. Link Layer
5. PHY Layer
6. Physical Layer

### SAS Architecture Layers

| Layer | Responsibility |
|---|---|
| Application Layer | Generates and processes commands |
| Transport Layer | Handles SSP, STP and SMP protocols |
| Port Layer | Groups PHYs into SAS ports |
| Link Layer | Establishes connections and manages frame-level communication |
| PHY Layer | Handles PHY initialization, speed negotiation and link functions |
| Physical Layer | Defines electrical signalling, cables and connectors |

### 1. Application Layer

- Handles storage operations and management requests.
- For SAS SCSI devices, it works with SCSI commands.
- For SATA devices connected through SAS, ATA commands are carried using STP.

### 2. Transport Layer

SAS supports three important transport protocols.

| Protocol | Full Form | Purpose |
|---|---|---|
| SSP | Serial SCSI Protocol | Carries SCSI commands and data |
| STP | SATA Tunneled Protocol | Carries SATA communication through SAS |
| SMP | Serial Management Protocol | Manages SAS expanders and topology |

**SSP:**
- Used for communication with SAS SCSI devices.
- Carries SCSI commands, data and responses.

**STP:**
- Allows SATA devices to operate through a SAS infrastructure.
- Carries SATA FIS communication through SAS connections.

**SMP:**
- Used for SAS topology management.
- Supports discovery and configuration of SAS expanders.

### 3. Port Layer

- Groups one or more PHYs into a SAS port.
- Helps manage communication through narrow and wide ports.
- Uses SAS port information to establish communication paths.

### 4. Link Layer

- Manages SAS connections.
- Handles frame transmission and reception.
- Manages link-level flow control.
- Uses primitives to establish, maintain and close connections.

### 5. PHY Layer

- Manages physical communication between two connected PHYs.
- Handles initialization and speed negotiation.
- Manages link-level physical conditions.

### 6. Physical Layer

- Defines electrical specifications.
- Defines signal transmission and reception.
- Defines cables, connectors and physical link requirements.

### Important SAS Primitives

A primitive is a predefined control signal used by SAS to manage communication.

| Primitive | Purpose |
|---|---|
| IDENTIFY | Identifies the connected SAS device and its capabilities |
| OPEN | Requests establishment of a SAS connection |
| OPEN_REJECT | Rejects a connection request |
| CLOSE | Requests closure of a connection |
| DONE | Indicates completion of a connection-related operation |
| BREAK | Aborts an existing connection |
| HARD_RESET | Resets a PHY |
| ALIGN | Supports alignment and deskew operations |
| NOTIFY | Communicates notification information |
| RRDY | Indicates receiver readiness for frame transfer |

### Example: SAS Connection Establishment

1. The SAS PHYs initialize their links.
2. The connected devices exchange IDENTIFY information.
3. The initiator sends an OPEN request.
4. The expander or destination processes the request.
5. If the connection is accepted, communication is established.
6. Frames are exchanged.
7. The connection is closed when the operation is completed.

### Important Interview Point

- SSP carries SCSI communication.
- STP carries SATA communication.
- SMP manages SAS topology.
- Primitives control SAS link and connection operations.

---

## 5. SAS Expanders

### What is a SAS Expander?

- A SAS expander is a switching device used to connect multiple SAS devices to a SAS domain.
- It allows one or more SAS initiators to communicate with many SAS targets.
- It increases the number of storage devices that can be connected to a SAS controller.
- It provides routing between SAS PHYs.

### Why Are SAS Expanders Required?

Consider a server with one SAS HBA and many SAS drives.

Connecting every drive directly to the HBA may require too many controller ports.

A SAS expander allows multiple drives to share the SAS infrastructure.

### SAS Connectivity Without an Expander

- The HBA connects directly to the SAS drives.
- The number of directly connected drives is limited by the available PHYs and ports.

### SAS Connectivity With an Expander

- The HBA connects to the expander.
- Multiple drives connect to the expander.
- The expander routes communication between the initiator and the required target.

### Types of SAS Expanders

**1. Edge Expander**

- Connects SAS initiators and end devices.
- Provides access to drives and other SAS devices.
- Commonly used in SAS backplanes and storage enclosures.

**2. Fanout Expander**

- Connects multiple SAS expanders.
- Helps build larger SAS topologies.
- Increases the scalability of the SAS domain.

### Functions of SAS Expanders

- Connect multiple SAS devices.
- Route SAS connections.
- Support SAS topology discovery.
- Support management through SMP.
- Provide connectivity between initiators and targets.
- Support SAS and compatible SATA devices through STP.

### SAS Expander Communication

- SSP is used to communicate with SCSI devices.
- STP is used to communicate with SATA devices.
- SMP is used to discover and manage expanders.

### Important Interview Point

A SAS expander works like a network switch for SAS storage connections, but it is designed specifically for SAS communication and routing.

---

## 6. SAS PHYs and Ports

### What is a SAS PHY?

- PHY stands for Physical Layer interface.
- A PHY is the physical communication component that connects one SAS device to another.
- It contains the transceiver responsible for transmitting and receiving signals.
- A physical link connects two PHYs.

### Physical Link

A SAS physical link uses:

- Two differential signal pairs.
- One pair for transmission in one direction.
- One pair for transmission in the opposite direction.

Therefore, SAS supports simultaneous transmission and reception.

### What is a SAS Port?

- A SAS port is a logical grouping of one or more PHYs.
- PHYs belonging to the same port share the same SAS address.
- A port provides a logical communication interface to another SAS port.

### Types of SAS Ports

**1. Narrow Port**

- Contains only one PHY.
- Provides one physical link.

**2. Wide Port**

- Contains multiple PHYs grouped together.
- Provides multiple physical links.
- Can increase available bandwidth.
- Supports multiple links between connected SAS ports.

### Narrow Port vs Wide Port

| Feature | Narrow Port | Wide Port |
|---|---|---|
| Number of PHYs | One | Two or more |
| Physical links | One | Multiple |
| Bandwidth | Lower | Higher combined bandwidth |
| Scalability | Limited | Better |
| Example | x1 | x2, x4, x8 |

### Example

Suppose a SAS controller has four PHYs.

They may be configured as:

- One x4 wide port.
- Two x2 wide ports.
- Four x1 narrow ports.

The actual configuration depends on the controller and topology.

### What is a SAS Path?

- A SAS path is a logical communication route between an initiator port and a target port.
- The path may contain one or more expanders.
- A SAS connection is established over the available path to perform communication.

### Important Interview Point

- PHY represents the physical communication interface.
- Port represents a logical grouping of one or more PHYs.
- Narrow port contains one PHY.
- Wide port contains multiple PHYs.

---

## 7. SAS WWN

### What is WWN?

- WWN stands for **World Wide Name**.
- It is a globally unique identifier used in storage environments.
- SAS uses a 64-bit SAS address, commonly referred to as a SAS WWN.
- It helps identify SAS ports and devices in a SAS topology.

### Why is SAS WWN Important?

- Identifies SAS ports.
- Helps discover storage devices.
- Helps distinguish one SAS device from another.
- Used during SAS topology discovery.
- Useful for troubleshooting connectivity and identifying devices.

### SAS Address and PHY Relationship

- Each SAS port has a SAS address.
- All PHYs belonging to the same wide port share that port's SAS address.
- A dual-port SAS drive normally has two separate port addresses.
- These addresses allow the system to identify and communicate with the two ports independently.

### Example SAS Address

```text
5000C500AABBCCDD
```

This is an illustrative 64-bit SAS address.

### **SAS WWN vs SCSI LUN**

| SAS WWN / SAS Address                           | SCSI LUN                                       |
| ----------------------------------------------- | ---------------------------------------------- |
| Identifies a SAS port/device in the SAS domain  | Identifies a logical unit within a SCSI target |
| Used for SAS topology and device identification | Used to address a logical unit                 |
| 64-bit SAS address                              | Logical Unit Number                            |

### **Important Interview Point**

Do not confuse a SAS WWN with a LUN. The SAS address identifies the SAS port, while the LUN identifies a logical unit exposed by a SCSI target.

## **8. SCSI Architecture**

### **What is SCSI?**

- SCSI stands for **Small Computer System Interface**.
- It defines a command architecture used to communicate with storage and other I/O devices.
- It provides commands such as Read, Write, Inquiry and Request Sense.
- SCSI commands can be transported over different interfaces such as SAS, Fibre Channel and iSCSI.

### **Important Concept**

**SCSI is not the same as SAS.**

- SCSI defines the command architecture.
- SAS provides the serial interface and transport protocols.
- SAS uses SSP to carry SCSI commands between initiators and targets.

### **Main SCSI Components**

| Component         | Purpose                                            |
| ----------------- | -------------------------------------------------- |
| Initiator         | Sends SCSI commands                                |
| Target            | Receives and processes commands                    |
| Target Port       | Provides a communication endpoint on the target    |
| Logical Unit (LU) | Logical entity that performs a requested operation |
| LUN               | Identifies a logical unit within a target          |
| SCSI Transport    | Carries SCSI communication over an interface       |

### **1. Initiator**

- The initiator is normally the host system.
- It generates and sends SCSI commands.
- It requests operations from storage devices.

Example: A server's SAS HBA acts as the initiator.

### **2. Target**

- The target is the storage device or storage system receiving SCSI commands.
- It processes the commands and returns status information.
- A target can expose multiple logical units.

Example: An enterprise SAS SSD or storage array.

### **3. Logical Unit (LU)**

- A logical unit is an addressable storage entity within a target.
- It processes SCSI commands directed to it.
- A target can expose multiple logical units.

### **4. LUN**

- LUN stands for Logical Unit Number.
- It identifies a logical unit within a SCSI target.
- A host uses the LUN to address the required logical unit.

### **5. SCSI Transport**

- Provides the mechanism to carry SCSI commands between initiator and target.
- Examples include:
  - SSP over SAS.
  - FCP over Fibre Channel.
  - iSCSI over TCP/IP.

### **SCSI Command Flow**

1. The host initiator generates a SCSI command.
2. The command is placed in a Command Descriptor Block (CDB).
3. The command is transported to the target.
4. The target identifies the destination logical unit.
5. The target processes the command.
6. Data is transferred when required.
7. The target returns a SCSI status.
8. The initiator processes the result.

### **Important SCSI Status Values**

| Status               | Meaning                                                            |
| -------------------- | ------------------------------------------------------------------ |
| GOOD                 | Command completed successfully                                     |
| CHECK CONDITION      | Command encountered a condition that requires further information  |
| BUSY                 | Target or logical unit is temporarily unable to accept the command |
| RESERVATION CONFLICT | Command conflicts with an existing reservation                     |
| TASK SET FULL        | Target cannot accept additional commands in the task set           |

### **What is Sense Data?**

- Sense data provides additional information about a command failure or condition.
- It is commonly retrieved using the REQUEST SENSE command after a CHECK CONDITION status.
- It contains information such as Sense Key, Additional Sense Code (ASC) and Additional Sense Code Qualifier (ASCQ).

### **Common Sense Keys**

| Sense Key       | Meaning                                                |
| --------------- | ------------------------------------------------------ |
| NO SENSE        | No specific error condition                            |
| NOT READY       | Device is not ready to perform the requested operation |
| MEDIUM ERROR    | Error related to the storage medium                    |
| HARDWARE ERROR  | Hardware-related failure                               |
| ILLEGAL REQUEST | Invalid or unsupported command or parameter            |
| UNIT ATTENTION  | Device state or operating condition has changed        |
| DATA PROTECT    | Operation is blocked by a protection condition         |

### **Important Interview Point**

In Storage QA, understanding SCSI status and sense data is important because they help identify whether a failure is due to device readiness, invalid commands, media errors or hardware problems.

## **9. SCSI CDB and Commands**

### **What is a CDB?**

- CDB stands for **Command Descriptor Block**.
- It contains the command information sent by the SCSI initiator to the target.
- It specifies the operation that the target must perform.
- The first byte of a CDB contains the operation code (Opcode).

### **Common CDB Sizes**

| CDB Type    | Size     |
| ----------- | -------- |
| 6-byte CDB  | 6 bytes  |
| 10-byte CDB | 10 bytes |
| 12-byte CDB | 12 bytes |
| 16-byte CDB | 16 bytes |
| 32-byte CDB | 32 bytes |

Modern enterprise storage commonly uses 10-byte and 16-byte Read/Write commands.

### **Important CDB Fields**

A CDB may contain fields such as:

- Operation Code (Opcode).
- Command-specific flags.
- Logical Block Address (LBA).
- Transfer Length.
- Control information.

The exact fields depend on the command type.

### **Example: READ(10) CDB**

- Opcode: `28h`
- Used to read data from the storage device.
- Contains the starting LBA and transfer length.
- The target reads the requested logical blocks and transfers the data to the initiator.

### **Example: WRITE(10) CDB**

- Opcode: `2Ah`
- Used to write data to the storage device.
- Contains the starting LBA and transfer length.
- The initiator transfers data to the target.

### **READ(10) vs READ(16)**

| Feature   | READ(10)       | READ(16)                                        |
| --------- | -------------- | ----------------------------------------------- |
| CDB Size  | 10 bytes       | 16 bytes                                        |
| Opcode    | 28h            | 88h                                             |
| LBA Field | 32-bit         | 64-bit                                          |
| Usage     | Read operation | Read operation with larger LBA addressing range |

### **Important SCSI Commands**

| Command                | Opcode | Purpose                                                              |
| ---------------------- | ------ | -------------------------------------------------------------------- |
| TEST UNIT READY        | 00h    | Checks whether the logical unit is ready                             |
| REQUEST SENSE          | 03h    | Retrieves sense information                                          |
| INQUIRY                | 12h    | Retrieves device identification and supported capability information |
| READ CAPACITY (10)     | 25h    | Retrieves capacity information                                       |
| READ (10)              | 28h    | Reads data from the device                                           |
| WRITE (10)             | 2Ah    | Writes data to the device                                            |
| SYNCHRONIZE CACHE (10) | 35h    | Requests that cached data be synchronized with the storage medium    |
| MODE SENSE (6)         | 1Ah    | Retrieves device mode parameters                                     |
| START STOP UNIT        | 1Bh    | Controls device start/stop operations                                |
| REPORT LUNS            | A0h    | Reports logical units supported by a target                          |
| READ (16)              | 88h    | Reads data using a 64-bit LBA                                        |
| WRITE (16)             | 8Ah    | Writes data using a 64-bit LBA                                       |

### **Important Commands Explained**

**1. INQUIRY**

- Retrieves device information.
- Provides vendor identification, product identification and revision information.
- Useful when checking whether the operating system can identify a storage device.

**2. TEST UNIT READY**

- Checks whether the logical unit is ready.
- Does not perform a normal user-data read or write.
- Can return CHECK CONDITION when the device is not ready.

**3. REQUEST SENSE**

- Retrieves additional information about a previous command condition.
- Helps identify the reason behind CHECK CONDITION.

**4. READ CAPACITY**

- Retrieves the storage capacity information.
- Reports the last logical block address and logical block size.

**5. READ**

- Reads logical blocks from the storage device.
- The CDB specifies the starting LBA and transfer length.

**6. WRITE**

- Writes logical blocks to the storage device.
- The CDB specifies the starting LBA and transfer length.

**7. SYNCHRONIZE CACHE**

- Requests the target to synchronize cached data with the storage medium.
- Important for verifying data persistence and cache behavior.

**8. REPORT LUNS**

- Retrieves the list of logical units available through a target.
- Useful in systems where a target exposes multiple LUNs.

### **Important Interview Point**

A SCSI CDB defines the requested operation. The target executes it and returns a status. When additional error information is required, sense data helps identify the reason.

# **Quick Revision**

| Topic                  | Important Point                                                     |
| ---------------------- | ------------------------------------------------------------------- |
| SATA                   | Uses ATA commands                                                   |
| SAS                    | Uses SCSI commands through SSP                                      |
| SATA III               | 6 Gbps interface speed                                              |
| SAS-3                  | 12 Gbps per lane                                                    |
| SATA FIS               | Frame Information Structure                                         |
| SATA Application Layer | Handles ATA command execution                                       |
| SATA Transport Layer   | Creates and processes FIS structures                                |
| SATA Link Layer        | Handles frames, CRC and link control                                |
| SATA PHY               | Handles electrical transmission and reception                       |
| Register H2D FIS       | Host sends command information                                      |
| Register D2H FIS       | Device returns register/status information                          |
| Data FIS               | Carries actual data                                                 |
| SSP                    | Carries SCSI commands over SAS                                      |
| STP                    | Carries SATA communication through SAS                              |
| SMP                    | Manages SAS expanders and topology                                  |
| SAS Expander           | Connects and routes communication between multiple SAS devices      |
| PHY                    | Physical communication interface                                    |
| Narrow Port            | One PHY                                                             |
| Wide Port              | Multiple PHYs                                                       |
| SAS WWN                | 64-bit SAS address                                                  |
| SCSI Initiator         | Sends SCSI commands                                                 |
| SCSI Target            | Receives and processes SCSI commands                                |
| LUN                    | Identifies a logical unit                                           |
| CDB                    | Contains the SCSI command                                           |
| Opcode                 | Identifies the requested command                                    |
| Sense Data             | Provides additional information about command conditions and errors |

# **Storage QA / Validation Interview Focus**

- Understand SATA and SAS compatibility.
- Understand the four SATA protocol layers.
- Know the purpose of important SATA FIS types.
- Understand how SATA Read and Write operations use FIS structures.
- Understand the difference between SATA FIS and SATA link primitives.
- Know the three SAS protocols: SSP, STP and SMP.
- Understand SAS expanders and how they connect multiple drives.
- Know the difference between PHY, narrow port and wide port.
- Understand how SAS WWNs identify ports.
- Clearly distinguish SCSI command architecture from SAS connectivity.
- Understand initiator, target, logical unit and LUN.
- Know common SCSI commands and their purpose.
- Understand CDB, Opcode, LBA and transfer length.
- Understand SCSI status, Sense Key, ASC and ASCQ.


