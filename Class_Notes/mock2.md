# NVMe – Interview Preparation Notes

## 1. NVMe Architecture and Working

### What is NVMe?

- NVMe stands for **Non-Volatile Memory Express**.
- It is a storage protocol designed for high-speed, low-latency non-volatile storage devices, especially SSDs.
- NVMe SSDs commonly communicate with the host through the PCIe interface.
- NVMe supports multiple submission and completion queues, allowing parallel command processing.

### Main Components

| Component | Purpose |
|---|---|
| Host | Server or system that uses the NVMe SSD |
| NVMe Driver | Software that manages NVMe communication |
| PCIe | High-speed connection between host and NVMe controller |
| NVMe Controller | Processes NVMe commands and manages the SSD |
| NAND Flash | Stores user data inside the SSD |
| Namespace | Logical storage area presented by the controller |

### How Does an NVMe Read/Write Operation Work?

NVMe uses a queue-based communication mechanism between the host and the controller.

1. The host NVMe driver allocates Submission Queues (SQs) and Completion Queues (CQs) in host memory.
2. The host prepares a complete NVMe command and places it in an available Submission Queue entry.
3. For commands that transfer data, the actual data is stored in a separate host memory buffer.
4. The command contains information that identifies where the data buffer is located. This is described using PRP or SGL.
5. The host updates the Submission Queue Tail Doorbell through an MMIO register to notify the controller that a command is available.
6. The NVMe controller uses PCIe DMA to fetch the complete command from the Submission Queue in host memory.
7. The controller processes the command and transfers data when required.
8. After completing the command, the controller writes a Completion Queue Entry into host memory.
9. The controller may notify the host through an interrupt, such as MSI-X. The host can also use polling.
10. The host processes the completion and updates the Completion Queue Head Doorbell.

### How Does Data Transfer Work?

**NVMe Write – Host to SSD**

1. The host prepares the data in a host memory buffer.
2. The command contains the address information for that buffer.
3. The controller uses PCIe DMA to read the data from host memory.
4. The controller processes the data and stores it in NAND flash.

**NVMe Read – SSD to Host**

1. The host submits an NVMe Read command.
2. The controller retrieves the requested data from NAND flash.
3. The controller uses PCIe DMA to write the data into the host memory buffer.
4. The controller posts a completion entry after the command completes.

### Important Distinction

- The Submission Queue contains the complete NVMe command.
- The actual data buffer is separate from the Submission Queue.
- PRP or SGL identifies the host memory location of the data.
- PRP and SGL do not contain the actual user data.
- PCIe DMA is used for command fetching and data transfers.
- Doorbell registers are used to notify the controller about queue updates.

---

## 2. NVMe Submission Queue and Completion Queue

### Submission Queue (SQ)

- A Submission Queue is a circular queue located in host memory.
- The host NVMe driver places complete NVMe commands into the queue.
- Each Submission Queue entry is 64 bytes.
- The host notifies the controller about new commands by updating the SQ Tail Doorbell.

### Completion Queue (CQ)

- A Completion Queue is also located in host memory.
- The controller places command completion information into the queue.
- Each Completion Queue entry is 16 bytes.
- The host reads completion entries and updates the CQ Head Doorbell.

### SQ and CQ Working

| Item | Responsibility |
|---|---|
| SQ Tail | Updated by the host when new commands are submitted |
| SQ Head | Indicates the controller's progress in consuming SQ entries |
| CQ Tail | Updated by the controller when completion entries are posted |
| CQ Head | Updated by the host after processing completion entries |
| Command Identifier (CID) | Identifies a submitted command |
| Phase Tag | Helps distinguish new completion entries from old entries |

### Important Points

- SQ and CQ are circular queues.
- The host writes commands into the SQ.
- The controller fetches commands from the SQ.
- The controller writes completion entries into the CQ.
- The host processes completion entries from the CQ.
- A command identifier (CID) helps the host match a completion with its original command.
- The controller may complete commands in a different order from their submission order, subject to command ordering requirements.
- In the PCIe memory-based queue model, one SQ is associated with one CQ, but multiple SQs can share a CQ.

### What Happens if the Host Does Not Process Completion Entries?

- The Completion Queue can become full.
- The controller cannot post additional completion entries into a full queue.
- The host must process completions and advance the CQ Head to make space available.

---

## 3. NVMe Admin Queues vs I/O Queues

NVMe uses two major queue categories.

### Admin Queues

- Used for controller management and configuration.
- Includes one Admin Submission Queue and one Admin Completion Queue per controller.
- Admin Queue ID is 0.
- Used for commands such as Identify, Get Log Page, Get Features and Create I/O Queue.

### I/O Queues

- Used for normal storage operations.
- Multiple I/O Submission and Completion Queues can be created.
- Used for commands such as Read, Write and Flush.
- Multiple queues support parallel command processing.

### Difference Between Admin and I/O Queues

| Feature | Admin Queues | I/O Queues |
|---|---|---|
| Purpose | Controller management | Storage operations |
| Queue ID | 0 | Usually 1 and above |
| Number | One pair per controller | Multiple pairs supported |
| Commands | Identify, Get Log Page, Set Features | Read, Write, Flush |
| Usage | Configuration and management | Normal data operations |

### How Are I/O Queues Created?

1. The host initializes the Admin Queue.
2. The host uses the Set Features command to request I/O queue resources.
3. The controller reports how many I/O Submission and Completion Queues it can support.
4. The host creates an I/O Completion Queue.
5. The host creates an I/O Submission Queue and associates it with a Completion Queue.
6. The driver starts submitting I/O commands through the newly created queues.

**Important:** The Completion Queue is created before its associated Submission Queue because the Submission Queue creation command identifies the Completion Queue to use.

---

## 4. NVMe Admin Commands

Admin commands are used to manage and configure the NVMe controller, queues, namespaces and firmware.

### Important Admin Commands

| Command | Purpose |
|---|---|
| Identify | Retrieves controller and namespace information |
| Get Log Page | Retrieves health, error and firmware information |
| Get Features | Reads a controller feature setting |
| Set Features | Changes a controller feature setting |
| Abort | Requests cancellation of an outstanding command |
| Asynchronous Event Request | Allows the host to receive asynchronous event notifications |
| Keep Alive | Maintains an active connection where required |
| Create I/O Submission Queue | Creates an I/O Submission Queue |
| Delete I/O Submission Queue | Deletes an I/O Submission Queue |
| Create I/O Completion Queue | Creates an I/O Completion Queue |
| Delete I/O Completion Queue | Deletes an I/O Completion Queue |
| Firmware Image Download | Transfers firmware image data to the controller |
| Firmware Commit | Selects or activates a downloaded firmware image |
| Namespace Management | Creates or deletes namespaces where supported |
| Namespace Attachment | Attaches or detaches namespaces to controllers |
| Format NVM | Formats a namespace or changes its supported LBA format |
| Sanitize | Performs a supported sanitization operation |

### Important I/O Commands

| Command | Purpose |
|---|---|
| Read | Reads data from an NVMe namespace |
| Write | Writes data to an NVMe namespace |
| Flush | Requests that cached data and metadata be committed to non-volatile media |
| Write Zeroes | Writes zeroes to a specified range |
| Dataset Management | Provides information about ranges of logical blocks; may be used for deallocation |
| Compare | Compares host-provided data with data stored in the namespace |

### Admin Commands vs I/O Commands

- Admin commands manage the controller and its resources.
- I/O commands perform normal storage operations.
- Admin commands use the Admin Submission and Completion Queues.
- I/O commands use I/O Submission and Completion Queues.

---

## 5. NVMe CLI Commands

`nvme-cli` is a Linux command-line utility used to inspect, manage and troubleshoot NVMe devices.

### Important Device Names

| Device | Meaning |
|---|---|
| `/dev/nvme0` | NVMe controller |
| `/dev/nvme0n1` | First namespace of the controller |
| `/dev/nvme0n2` | Second namespace of the controller |

### Device Discovery and Identification

**List NVMe devices**

```bash
nvme list
```

**Display NVMe subsystem information**

```
nvme list-subsys
```

**Display controller information**

```
nvme id ctrl /dev/nvme0
```

**Display namespace information**

```
nvme id ns /dev/nvme0n1
```

**List namespaces**

```
nvme id ns-list /dev/nvme0
```

### **Health and Error Information**

**Display SMART/Health Information**

```
nvme log smart /dev/nvme0
```

**Display Error Information Log**

```
nvme log error /dev/nvme0
```

**Display Firmware Slot Information**

```
nvme log fw /dev/nvme0
```

### **Feature Management**

**Read a controller feature**

```
nvme get-feature /dev/nvme0 --feature-id=0x02
```

**Set a controller feature**

```
nvme set-feature /dev/nvme0 --feature-id=0x02 --value=0
```

The feature ID and value must be selected according to the feature being configured.

### **Namespace Management**

**Create a namespace**

```
nvme ns create /dev/nvme0 --nsze=<size> --ncap=<capacity> --block-size=4096
```

**Attach a namespace**

```
nvme ns attach /dev/nvme0 --namespace-id=<nsid> --controllers=<controller-list>
```

**Detach a namespace**

```
nvme ns detach /dev/nvme0 --namespace-id=<nsid> --controllers=<controller-list>
```

**Delete a namespace**

```
nvme ns delete /dev/nvme0 --namespace-id=<nsid>
```

### **Firmware Management**

**Download firmware image**

```
nvme fw download /dev/nvme0 --fw=<firmware-file>
```

**Commit firmware image**

```
nvme fw commit /dev/nvme0 --slot=<slot-number> --action=<action>
```

Firmware activation behavior depends on the selected action and controller support.

**Important:** Exact command options can vary between `nvme-cli` versions. Check the installed version and its help output before executing management commands.

```
nvme version
nvme --help
```

## **6. NVMe Namespace Management**

### **What Is an NVMe Namespace?**

- A namespace is a logical storage area exposed by an NVMe controller.
- The operating system identifies a namespace using a Namespace ID (NSID).
- A namespace is presented to the host as a block storage device.
- A single NVMe controller can support multiple namespaces.

### **Important Namespace Fields**

| Field      | Meaning                                            |
| ---------- | -------------------------------------------------- |
| NSID       | Namespace Identifier                               |
| NSZE       | Namespace Size                                     |
| NCAP       | Namespace Capacity                                 |
| NUSE       | Namespace Utilization                              |
| LBA        | Logical Block Address                              |
| LBA Format | Defines the logical block size and metadata format |

### **NSZE, NCAP and NUSE**

- **NSZE:** Total size of the namespace in logical blocks.
- **NCAP:** Usable capacity of the namespace in logical blocks.
- **NUSE:** Number of logical blocks currently in use, where applicable.

For a thin-provisioned namespace, NCAP may be smaller than NSZE.

### **Namespace Operations**

- Create a namespace.
- Delete a namespace.
- Attach a namespace to a controller.
- Detach a namespace from a controller.
- Identify a namespace.
- Format a namespace using a supported LBA format.

### **Why Is Namespace Management Important?**

- One physical NVMe SSD can expose multiple logical namespaces.
- Different applications or workloads can use separate namespaces.
- Namespace attachment controls which controllers can access a namespace.
- Namespace configuration is important in multi-controller and shared-storage environments.

### **Namespace vs Physical SSD**

| Namespace                                       | Physical SSD                                       |
| ----------------------------------------------- | -------------------------------------------------- |
| Logical storage area                            | Actual storage device                              |
| Has an NSID                                     | Has a controller identity                          |
| Presented to the host as a block device         | Contains the controller and NAND flash             |
| Multiple namespaces may exist on one controller | One physical device can expose multiple namespaces |

## **7. NVMe Firmware Version and Firmware Update**

### **What Is NVMe Firmware?**

- Firmware is software that runs inside the NVMe controller.
- It manages SSD operations such as command processing, NAND management, error handling and internal controller functionality.
- Firmware updates can fix defects, improve reliability or add functionality.

### **Why Is Firmware Validation Important?**

- To verify that a new firmware image is accepted.
- To check firmware activation behavior.
- To verify that the device reports the expected firmware revision.
- To check whether the SSD remains accessible after the update.
- To validate data integrity and performance after the update.
- To verify recovery behavior if the update or activation fails.

### **Firmware Update Process**

1. Identify the current firmware revision.
2. Check the firmware image and its compatibility with the SSD.
3. Download the firmware image to the controller.
4. Commit the firmware image to a supported firmware slot.
5. Activate the firmware according to the selected action.
6. Perform a controller or system reset if required.
7. Identify the controller again.
8. Verify the new firmware revision.
9. Run functional, performance and data-integrity tests.

### **Firmware Download vs Firmware Commit**

| Operation         | Purpose                                                                  |
| ----------------- | ------------------------------------------------------------------------ |
| Firmware Download | Transfers firmware image data to the controller                          |
| Firmware Commit   | Selects the firmware slot and requests the specified activation behavior |

### **Firmware Commit Actions**

| Action | Meaning                                                           |
| ------ | ----------------------------------------------------------------- |
| 0      | Replace the image in the selected slot without activating it      |
| 1      | Replace the image and request activation at the next reset        |
| 2      | Activate an existing image in the selected slot at the next reset |
| 3      | Replace the image and request immediate activation, if supported  |

The controller determines which actions are supported. A reset may still be required depending on the controller and activation result.

### **Firmware Validation Test Scenarios**

- Valid firmware image download.
- Invalid firmware image download.
- Firmware compatibility check.
- Firmware slot verification.
- Firmware activation.
- Controller reset after firmware update.
- Device detection after activation.
- Firmware revision verification.
- Read/write testing after update.
- Data-integrity verification after update.
- Failure handling during firmware download or activation.

## **8. NVMe over Fabrics (NVMe-oF)**

### **What Is NVMe over Fabrics?**

- NVMe over Fabrics extends the NVMe protocol to communicate with remote storage devices over a network fabric.
- It allows a host to access NVMe storage located on another system.
- It is used in modern data centers and high-performance storage environments.

### **Main Components**

| Component      | Purpose                                                   |
| -------------- | --------------------------------------------------------- |
| Host           | System that accesses remote storage                       |
| NVMe Target    | System that provides NVMe storage                         |
| NVMe Subsystem | Logical storage subsystem exposed by the target           |
| NQN            | NVMe Qualified Name; identifies an NVMe host or subsystem |
| Transport      | Carries NVMe commands and data between host and target    |

### **Common NVMe-oF Transports**

| Transport | Description                             |
| --------- | --------------------------------------- |
| NVMe/RDMA | Uses RDMA for low-latency data transfer |
| NVMe/TCP  | Uses TCP/IP networks                    |
| NVMe/FC   | Uses Fibre Channel                      |

### **NVMe over PCIe vs NVMe over Fabrics**

| NVMe over PCIe                  | NVMe over Fabrics                                   |
| ------------------------------- | --------------------------------------------------- |
| Used for local NVMe devices     | Used for remote NVMe storage                        |
| Communicates over PCIe          | Communicates over a supported fabric                |
| Uses PCIe memory-based queues   | Uses transport-specific message-based communication |
| Controller is locally connected | Controller is accessed through a fabric             |

### **What Is an NVMe Capsule?**

- An NVMe capsule carries NVMe command or response information over an NVMe-oF transport.
- A Command Capsule carries a command from the host to the target.
- A Response Capsule carries completion information from the target to the host.
- Data may be transferred separately using the selected transport.

### **NVMe/TCP Data Transfer**

NVMe/TCP uses TCP connections and transport-specific Protocol Data Units (PDUs).

Important PDU types include:

- Capsule Command.
- Capsule Response.
- Host-to-Controller Data.
- Controller-to-Host Data.
- Ready to Transfer (R2T).

### **Important NVMe-oF Terms**

- **Host NQN:** Identifies the host.
- **Subsystem NQN:** Identifies the NVMe subsystem.
- **Discovery Controller:** Helps a host discover available NVMe-oF subsystems.
- **Target:** Provides the remote NVMe storage.
- **Transport:** Defines how commands and data travel between host and target.

### **Common NVMe-oF Commands**

**Discover available subsystems**

```
nvme discover --transport=tcp --traddr=<target-ip> --trsvcid=8009
```

**Connect to an NVMe-oF target**

```
nvme connect --transport=tcp --traddr=<target-ip> --trsvcid=4420 --nqn=<subsystem-nqn>
```

**Disconnect from a controller**

```
nvme disconnect --device=<nvme-controller-device>
```

The example ports are commonly used defaults. Actual ports depend on target configuration.

## **9. RDMA (Remote Direct Memory Access)**

### **What Is RDMA?**

- RDMA stands for Remote Direct Memory Access.
- It allows one system to access memory on another system with low-latency data transfer.
- Data can be transferred with reduced CPU involvement compared with conventional network data-copying paths.
- RDMA is used by NVMe/RDMA to provide efficient remote NVMe storage access.

### **RDMA Components**

| Component                  | Purpose                                   |
| -------------------------- | ----------------------------------------- |
| RNIC                       | Network adapter that supports RDMA        |
| Queue Pair (QP)            | Contains Send and Receive Queues          |
| Completion Queue (RDMA CQ) | Reports completion of RDMA operations     |
| Memory Region (MR)         | Defines memory registered for RDMA access |
| Send Queue                 | Holds outgoing work requests              |
| Receive Queue              | Holds buffers for incoming operations     |

### **Common RDMA Operations**

| Operation  | Purpose                                   |
| ---------- | ----------------------------------------- |
| RDMA SEND  | Sends data to a remote system             |
| RDMA READ  | Reads data from a remote system's memory  |
| RDMA WRITE | Writes data into a remote system's memory |

### **RDMA Technologies**

- InfiniBand
- RoCE (RDMA over Converged Ethernet)
- iWARP

### **How NVMe/RDMA Works**

1. The host establishes an RDMA connection with the NVMe target.
2. The host and target use RDMA Queue Pairs for communication.
3. The host sends an NVMe command to the target using RDMA SEND.
4. The target processes the command.
5. If data transfer is required, RDMA operations transfer the data between host and target memory.
6. The target sends the NVMe command response to the host.
7. The host processes the response and completes the I/O.

### **NVMe/RDMA Data Direction**

| NVMe Operation | Data Direction        | RDMA Operation                             |
| -------------- | --------------------- | ------------------------------------------ |
| NVMe Write     | Host memory to target | Target performs RDMA READ from host memory |
| NVMe Read      | Target to host memory | Target performs RDMA WRITE to host memory  |

**Important:** RDMA READ and RDMA WRITE are named from the perspective of the system initiating the RDMA operation. In NVMe/RDMA, the target initiates these data transfers.

### **RDMA CQ vs NVMe CQ**

These are two different completion mechanisms.

| RDMA Completion Queue                    | NVMe Completion Queue               |
| ---------------------------------------- | ----------------------------------- |
| Part of the RDMA layer                   | Part of the NVMe protocol           |
| Reports completion of RDMA work requests | Reports completion of NVMe commands |
| Used by the RDMA provider and transport  | Used by the NVMe host driver        |
| Tracks RDMA operations                   | Tracks NVMe command completion      |

### **Important NVMe/RDMA Point**

In NVMe/RDMA, each I/O Submission Queue and its associated Completion Queue map to an RDMA Queue Pair. The RDMA Completion Queue and NVMe Completion Queue are still different concepts.

# **Quick Revision**

| Topic             | Important Point                                                |
| ----------------- | -------------------------------------------------------------- |
| NVMe              | High-performance storage protocol commonly used over PCIe      |
| SQ                | Host places complete NVMe commands here                        |
| CQ                | Controller posts command completions here                      |
| SQE               | 64-byte Submission Queue Entry                                 |
| CQE               | 16-byte Completion Queue Entry                                 |
| CID               | Identifies a command                                           |
| Doorbell          | Notifies the controller or host about queue updates            |
| DMA               | Transfers commands and data between controller and host memory |
| PRP               | Identifies the host memory pages used for data transfer        |
| SGL               | Describes host memory data segments used for data transfer     |
| Admin Queue       | Used for controller management                                 |
| I/O Queue         | Used for normal storage operations                             |
| Identify          | Retrieves controller or namespace information                  |
| Get Log Page      | Retrieves health, error and other log information              |
| Namespace         | Logical storage area exposed by an NVMe controller             |
| NSID              | Namespace Identifier                                           |
| Firmware Download | Transfers firmware image data to the controller                |
| Firmware Commit   | Selects or activates a firmware image                          |
| NVMe-oF           | Provides remote NVMe storage access over a fabric              |
| NQN               | Identifies an NVMe host or subsystem                           |
| RDMA              | Enables low-latency remote memory data transfer                |
| RDMA CQ           | Reports completion of RDMA operations                          |
| NVMe CQ           | Reports completion of NVMe commands                            |

