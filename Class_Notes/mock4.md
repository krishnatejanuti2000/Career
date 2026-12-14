# SAN, NAS and Enterprise Storage – Interview Preparation Notes

## 1. DAS vs SAN vs NAS

### What is DAS?

- DAS stands for **Direct Attached Storage**.
- Storage devices are directly connected to a server without using a separate storage network.
- Examples include internal HDDs, SATA SSDs and SAS drives connected to a server.
- The operating system manages the storage device through its storage controller and device driver.

### What is SAN?

- SAN stands for **Storage Area Network**.
- It is a dedicated network that connects servers to centralized storage systems.
- SAN generally provides block-level storage access.
- A storage array presents logical storage devices called LUNs to servers.
- Common SAN technologies include Fibre Channel (FC), iSCSI and FCoE.

### What is NAS?

- NAS stands for **Network Attached Storage**.
- It is a storage system connected to a network that provides file-level access.
- Multiple clients can access shared files and directories.
- Common protocols include NFS and SMB/CIFS.

### DAS vs SAN vs NAS

| Feature | DAS | SAN | NAS |
|---|---|---|---|
| Full form | Direct Attached Storage | Storage Area Network | Network Attached Storage |
| Connection | Direct connection to server | Dedicated storage network | Standard IP network |
| Storage access | Usually block-level | Block-level | File-level |
| File system | Managed by host | Managed by host | Managed by NAS system |
| Common protocols | SATA, SAS, SCSI | FC, iSCSI, FCoE | NFS, SMB/CIFS |
| Sharing | Generally limited to attached server | Can be shared between hosts with proper coordination | Designed for file sharing |
| Management | Server-based | Storage-array and SAN-based | NAS-based |
| Scalability | Limited by server connectivity | Can scale through storage arrays and SAN infrastructure | Can scale through NAS systems and clusters |
| Example | Internal server SSD | Enterprise FC SAN | Shared NFS file server |

### Advantages and Disadvantages

**DAS**

Advantages:
- Simple installation.
- Low infrastructure cost.
- No separate storage network required.
- Good performance for local workloads.

Disadvantages:
- Limited sharing.
- Expansion depends on server capacity and connectivity.
- Storage management is tied closely to the server.

**SAN**

Advantages:
- Centralized storage management.
- Block-level access for databases and enterprise applications.
- Supports multiple hosts.
- Supports redundant paths and high availability.
- Storage can be provisioned and expanded centrally.

Disadvantages:
- More expensive infrastructure.
- Requires SAN configuration and administration.
- Zoning, LUN mapping and multipathing require proper configuration.

**NAS**

Advantages:
- Easy file sharing between multiple clients.
- Centralized file management.
- Supports shared directories and permissions.
- Useful for file servers, backups and shared user data.

Disadvantages:
- Performance depends on the network and NAS system.
- File protocol overhead can affect workloads.
- Not a direct replacement for block storage in every application.

### Important Interview Point

- DAS, SAN and NAS describe storage architectures.
- Block-level and file-level describe how storage is presented to clients.
- SAN commonly presents LUNs as block devices.
- NAS presents files and directories through file-sharing protocols.

---

## 2. Block-Level vs File-Level Storage

### What is Block-Level Storage?

- Block storage divides storage into fixed-size logical blocks.
- The host accesses storage using logical block addresses (LBAs).
- The host operating system normally creates and manages the file system on the presented block device.
- SAN LUNs are a common example of block-level storage.

### How Does Block Storage Work?

1. The storage system creates a logical volume or LUN.
2. The LUN is mapped to a host.
3. The host discovers the block device.
4. The host creates a partition or uses the device directly.
5. The host creates a file system when required.
6. Applications access data through the host file system or directly through block I/O.

### What is File-Level Storage?

- File storage organizes information as files and directories.
- The storage system manages the file system.
- Clients access files through network protocols.
- NAS is a common example of file-level storage.

### How Does File Storage Work?

1. The NAS system provides a file system.
2. It exports a directory or share to clients.
3. The client connects using NFS or SMB.
4. The client accesses files and directories.
5. The NAS system manages the underlying file-system operations and physical storage.

### Block-Level vs File-Level Storage

| Feature | Block-Level | File-Level |
|---|---|---|
| Data organization | Blocks | Files and directories |
| Access method | LBA | File name and path |
| File system management | Usually host-managed | Storage-system-managed |
| Common architecture | SAN | NAS |
| Common protocols | FC, iSCSI, SAS | NFS, SMB/CIFS |
| Typical workloads | Databases, virtual machines, enterprise applications | File sharing, documents, shared folders |
| Host visibility | Block device or LUN | Network share or mounted directory |

### Important Interview Point

A SAN LUN does not normally contain a file system that is automatically shared between multiple hosts. Each host may create and manage its own file system on the LUN. Concurrent access requires a cluster-aware file system or another application-level coordination mechanism to avoid data corruption.

---

## 3. FC vs iSCSI

### What is Fibre Channel (FC)?

- FC stands for Fibre Channel.
- It is a high-speed networking technology designed for storage communication.
- It is commonly used in enterprise SAN environments.
- The Fibre Channel Protocol (FCP) carries SCSI commands over the FC fabric.

### What is iSCSI?

- iSCSI stands for Internet Small Computer Systems Interface.
- It transports SCSI commands over TCP/IP networks.
- It allows a host to access remote block storage using standard Ethernet infrastructure.
- An iSCSI initiator communicates with an iSCSI target.

### FC vs iSCSI

| Feature | Fibre Channel | iSCSI |
|---|---|---|
| Transport | Fibre Channel fabric | TCP/IP |
| Network | FC SAN | Ethernet/IP network |
| Host adapter | FC HBA | Ethernet NIC or iSCSI HBA |
| Storage protocol | FCP | iSCSI |
| Device identification | WWPN | IQN |
| Switching | FC switches | Ethernet switches |
| Command transport | SCSI over FC | SCSI over TCP/IP |
| Configuration | FC zoning and LUN masking | IP connectivity, discovery, login and LUN mapping |
| Infrastructure | Dedicated FC equipment | Ethernet infrastructure can be used |
| Common use | Enterprise SAN | IP-based SAN |

### FC I/O Path

```text
Application
    |
File System
    |
Block Layer
    |
SCSI Layer
    |
FCP
    |
FC HBA
    |
FC Switch
    |
Storage Array FC Port
    |
LUN
```

### iSCSI I/O Path

```text
Application
    |
File System
    |
Block Layer
    |
SCSI Layer
    |
iSCSI Layer
    |
TCP/IP
    |
Ethernet NIC
    |
Ethernet Switch
    |
Storage Array iSCSI Target
    |
LUN
```

### Important Interview Point

Both FC and iSCSI can carry SCSI commands and provide block-level storage access.

The main difference is the transport:

- FC uses a Fibre Channel fabric.
- iSCSI carries SCSI over TCP/IP.

Neither technology is automatically faster in every environment. Actual performance depends on adapters, network design, congestion, storage controllers, workload and configuration.

---

## 4. FC Architecture and Port Types

### Fibre Channel Architecture

A Fibre Channel SAN normally consists of:

1. Host servers.
2. Fibre Channel Host Bus Adapters (HBAs).
3. FC switches.
4. Storage array FC target ports.
5. Storage devices and LUNs.

### Basic FC SAN Architecture

```text
                 HOST SERVER
                      |
                  FC HBA
                      |
                   N_Port
                      |
                   F_Port
                 FC SWITCH A
                      |
                SAN FABRIC A
                      |
                   F_Port
              STORAGE ARRAY
                FC Target

                 HOST SERVER
                      |
                Second FC HBA
                      |
                   N_Port
                      |
                   F_Port
                 FC SWITCH B
                      |
                SAN FABRIC B
                      |
                   F_Port
              STORAGE ARRAY
                FC Target
```

The two fabrics provide independent paths. A failure in one fabric should not necessarily interrupt storage access if the other path is healthy and multipathing is configured correctly.

### Important FC Port Types

| Port Type | Full Form | Purpose |
|---|---|---|
| N_Port | Node Port | Port on an end device such as a host HBA or storage target |
| F_Port | Fabric Port | Switch port connected to an N_Port |
| E_Port | Expansion Port | Connects one FC switch to another |
| G_Port | Generic Port | Switch port that can operate as an F_Port or E_Port |
| NL_Port | Node Loop Port | End-device port used in Fibre Channel Arbitrated Loop |
| FL_Port | Fabric Loop Port | Switch port supporting loop connectivity |

### N_Port

- Found on end devices such as servers and storage arrays.
- Connects an end device to an FC fabric.
- Has a WWPN.
- Receives an FC address when it logs into the fabric.

### F_Port

- Located on an FC switch.
- Connects a switch to an end device's N_Port.
- Provides access to the switched fabric.

### E_Port

- Connects two FC switches.
- The link between the switches is called an **Inter-Switch Link (ISL)**.
- ISLs allow multiple switches to form a larger fabric.

### G_Port

- A generic switch port.
- Its final operating role is determined during link initialization.
- It can become an F_Port or E_Port depending on the connected device.

### What is a Fabric?

- An FC fabric is the switching infrastructure that connects FC devices.
- It can consist of one or multiple interconnected FC switches.
- It routes FC frames between source and destination ports.
- Fabric services help devices discover and communicate with each other.

### What is FCID?

- FCID stands for Fibre Channel Identifier.
- It is a 24-bit address assigned to an N_Port when it logs into a fabric.
- It is used for frame routing inside the fabric.
- It is different from the WWPN, which is the persistent port identity.

### What is FLOGI?

- FLOGI stands for Fabric Login.
- It is performed when an N_Port joins a fabric.
- The device logs into the fabric and receives an FCID.
- The device can then use fabric services to discover other devices.

### Important Interview Point

- N_Port belongs to an end device.
- F_Port connects an end device to a fabric switch.
- E_Port connects two fabric switches.
- WWPN identifies a port.
- FCID is used for routing within the fabric.

---

## 5. Detailed FC Layers

Fibre Channel defines five major protocol levels: FC-0, FC-1, FC-2, FC-3 and FC-4.

### FC Layer Architecture

| Layer | Name | Responsibility |
|---|---|---|
| FC-0 | Physical Interface | Defines cables, connectors, media and signalling |
| FC-1 | Transmission Protocol | Handles encoding and decoding |
| FC-2 | Framing and Signalling | Handles frames, sequences, exchanges and flow control |
| FC-3 | Common Services | Defines common services across FC ports |
| FC-4 | Protocol Mapping | Maps upper-layer protocols to Fibre Channel |

### 1. FC-0 – Physical Interface

- Defines the physical connection between FC devices.
- Defines cables, connectors and transmission media.
- Handles the physical signalling interface.
- Supports optical fibre and supported copper connections.

### 2. FC-1 – Transmission Protocol

- Handles encoding and decoding of transmitted information.
- Handles transmission-related control.
- The encoding scheme depends on the Fibre Channel generation.
- Older FC generations used 8b/10b encoding.
- Newer generations use more efficient encoding schemes such as 64b/66b.

### 3. FC-2 – Framing and Signalling

FC-2 is responsible for much of the core Fibre Channel communication.

It handles:

- Frame structure.
- Frame transmission and reception.
- Sequences and exchanges.
- Flow control.
- Link services.
- Addressing information.
- Classes of service.

**Important terms:**

- **Frame:** Basic unit of FC information transfer.
- **Sequence:** An ordered set of frames belonging to an exchange.
- **Exchange:** A complete protocol operation between communicating ports.
- **Flow control:** Prevents a sender from transmitting more data than the receiver can accept.

### Buffer-to-Buffer Credit

- Fibre Channel uses buffer-to-buffer credit-based flow control.
- A receiver advertises how many frames it can accept.
- A sender must have available credits before transmitting frames.
- When the receiver processes frames and releases buffer space, credits are returned.
- This prevents a sender from overrunning the receiver's buffers.

### 4. FC-3 – Common Services

- Defines common services intended to be shared across multiple FC ports of a node.
- It is part of the standard FC architecture.
- It has relatively limited use compared with the other FC layers.

### 5. FC-4 – Protocol Mapping

- Maps upper-layer protocols onto Fibre Channel.
- Allows different protocols to use the FC transport.
- Examples include:
  - FCP for SCSI.
  - FC-NVMe for NVMe.
  - FICON for mainframe storage communication.

### Fibre Channel Protocol Stack Example

For an FC SAN using SCSI:

```text
Application
    |
SCSI
    |
FCP (FC-4)
    |
FC-3
    |
FC-2
    |
FC-1
    |
FC-0
    |
Optical Fibre / FC Link
```

### Important Interview Point

- FC-0: Physical connection.
- FC-1: Encoding and decoding.
- FC-2: Frames, sequences, exchanges and flow control.
- FC-3: Common services.
- FC-4: Protocol mapping.

---

## 6. FCoE

### What is FCoE?

- FCoE stands for **Fibre Channel over Ethernet**.
- It carries Fibre Channel frames over Ethernet networks.
- It allows Fibre Channel and Ethernet traffic to use converged network infrastructure.
- It preserves the Fibre Channel protocol above the FCoE mapping layer.

### Why is FCoE Used?

Traditionally, a data center may use separate networks for:

- LAN traffic.
- SAN traffic.

FCoE allows Fibre Channel traffic to travel over Ethernet infrastructure, reducing the need for completely separate physical network fabrics.

### FCoE Architecture

```text
             HOST SERVER
                  |
              CNA / HBA
                  |
                FCoE
                  |
          Ethernet Switch
          with DCB support
                  |
            FCoE Network
                  |
           FCoE Forwarder
                  |
             FC Switch
                  |
             Storage Array
```

### Important FCoE Components

| Component | Purpose |
|---|---|
| CNA | Converged Network Adapter; supports Ethernet and storage connectivity |
| DCB | Data Center Bridging; provides Ethernet enhancements for converged traffic |
| PFC | Priority-based Flow Control |
| FIP | FCoE Initialization Protocol |
| FCF | Fibre Channel Forwarder |
| FCoE VLAN | VLAN used for FCoE traffic |

### What is DCB?

- DCB stands for Data Center Bridging.
- It is a collection of Ethernet enhancements used in data center networks.
- It supports handling different traffic classes over a converged Ethernet network.

### What is PFC?

- PFC stands for Priority-based Flow Control.
- It allows Ethernet flow control to be applied to selected traffic priorities.
- It helps prevent frame loss for designated traffic classes.
- This is important because traditional Fibre Channel expects reliable, lossless link-level frame delivery.

### What is FIP?

- FIP stands for FCoE Initialization Protocol.
- It is used to discover Fibre Channel Forwarders.
- It helps establish and manage virtual Fibre Channel links over Ethernet.
- It supports FCoE VLAN discovery and initialization.

### FCoE vs FC vs iSCSI

| Feature | FC | FCoE | iSCSI |
|---|---|---|---|
| Transport | Fibre Channel | Fibre Channel over Ethernet | TCP/IP |
| Network | FC fabric | Enhanced Ethernet | Ethernet/IP |
| Storage command protocol | FCP | FCP carried through FCoE | iSCSI |
| TCP/IP required | No | No | Yes |
| Ethernet used | No | Yes | Yes |
| DCB required | No | Used for FCoE network design | Not inherently required |
| Common use | FC SAN | Converged SAN/LAN infrastructure | IP SAN |

### Important Interview Point

FCoE is not the same as iSCSI.

- FCoE carries Fibre Channel frames over Ethernet.
- iSCSI carries SCSI commands over TCP/IP.
- FCoE does not encapsulate Fibre Channel inside TCP/IP.

---

## 7. WWN and WWPN

### What is WWN?

- WWN stands for **World Wide Name**.
- It is a 64-bit identifier used in Fibre Channel environments.
- It uniquely identifies a Fibre Channel entity such as a node or port.
- It is important for SAN discovery, zoning and storage access configuration.

### Types of WWN

**1. WWNN – World Wide Node Name**

- Identifies a node or device.
- A storage array controller or server node can have a WWNN.
- Multiple ports belonging to the same node can be associated with the same WWNN.

**2. WWPN – World Wide Port Name**

- Identifies an individual Fibre Channel port.
- Each FC HBA port has its own WWPN.
- Storage target ports also have WWPNs.
- WWPNs are commonly used for FC zoning and host identification.

### WWNN vs WWPN

| Feature | WWNN | WWPN |
|---|---|---|
| Full form | World Wide Node Name | World Wide Port Name |
| Identifies | Node/device | Individual port |
| Scope | Node-level | Port-level |
| Number per device | Usually one per node | One per port |
| Common usage | Identifying a node | Zoning and port-level access configuration |

### Example

A server may have:

```text
Server WWNN:
10:00:00:00:C9:2B:6B:00

HBA Port 1 WWPN:
10:00:00:00:C9:2B:6B:01

HBA Port 2 WWPN:
10:00:00:00:C9:2B:6B:02
```

These are illustrative identifiers.

### Where is WWPN Used?

- FC switch zoning.
- Host registration on storage arrays.
- LUN masking and mapping.
- SAN troubleshooting.
- Identifying host and storage target ports.

### How to Check WWPN in Linux

```bash
cat /sys/class/fc_host/host*/port_name
```

To check the WWNN:

```bash
cat /sys/class/fc_host/host*/node_name
```

To inspect FC host information:

```bash
systool -c fc_host -v
```

### Important Interview Point

- WWNN identifies the node.
- WWPN identifies an individual port.
- FCID is a fabric-assigned address used for routing.
- These three identifiers should not be confused.

---

## 8. iSCSI Discovery and Session Establishment

### Important iSCSI Components

| Component | Meaning |
|---|---|
| Initiator | Host that sends SCSI commands |
| Target | Storage system that receives SCSI commands |
| IQN | iSCSI Qualified Name; identifies an initiator or target |
| Portal | IP address and TCP port used for iSCSI communication |
| Target Portal Group | Groups target portals that provide access to a target |
| Session | Logical communication relationship between initiator and target |
| Connection | TCP connection used by an iSCSI session |

### What is IQN?

- IQN stands for iSCSI Qualified Name.
- It is a unique identifier used to identify an iSCSI initiator or target.
- It commonly follows this format:

```text
iqn.yyyy-mm.naming-authority:unique-name
```

Example:

```text
iqn.2026-01.com.example:storage.target01
```

### What is iSCSI Discovery?

- Discovery is the process of finding available iSCSI targets.
- The initiator obtains information about target names and their network portals.
- The host can then establish a session with the required target.

### Types of iSCSI Discovery

**1. Static Discovery**

- The administrator manually configures the target IQN and portal.
- The initiator already knows the target details.

**2. SendTargets Discovery**

- The initiator contacts a target portal.
- It requests the available target information.
- The target returns information about targets and their portals that the initiator is authorized to discover.

**3. iSNS Discovery**

- iSNS stands for Internet Storage Name Service.
- It provides centralized discovery and management of iSCSI devices.
- Initiators can use the iSNS server to discover registered targets.

### iSCSI Session Establishment

1. Configure IP connectivity between the initiator and target.
2. Configure the iSCSI target and its portals on the storage system.
3. Discover available targets.
4. Obtain the target IQN and portal details.
5. Initiate a TCP connection to the target portal.
6. Perform iSCSI Login negotiation.
7. Authenticate the initiator and target when authentication is configured.
8. Negotiate operational parameters.
9. Enter the Full Feature Phase.
10. Start sending SCSI commands and transferring data.

### iSCSI Login Phase

During login:

- Initiator and target exchange Login Request and Login Response PDUs.
- Authentication may occur.
- Operational parameters are negotiated.
- A new session is created or a connection is associated with an existing session.

### Full Feature Phase

- The login process has completed successfully.
- The initiator can send SCSI commands.
- SCSI data transfer and command responses take place.

### Common iSCSI Port

- TCP port **3260** is the standard iSCSI port.
- A target can use a different configured port.

### Linux iSCSI Commands

**Discover targets using SendTargets**

```bash
iscsiadm -m discovery -t sendtargets -p <target-ip>:3260
```

**Log in to a discovered target**

```bash
iscsiadm -m node --login
```

**Display active iSCSI sessions**

```bash
iscsiadm -m session
```

**Display detailed session information**

```bash
iscsiadm -m session -P 3
```

**Log out from a target**

```bash
iscsiadm -m node --logout
```

### Important Interview Point

Discovery and login are different operations.

- Discovery identifies available iSCSI targets.
- Login establishes the operational session with a selected target.
- After successful login, the host can access the SCSI devices exposed by that target, subject to access controls.

---

## 9. LUN Fundamentals and Mapping

### What is a LUN?

- LUN stands for **Logical Unit Number**.
- It identifies a logical unit presented by a storage target.
- In common enterprise SAN usage, the term LUN is also used to refer to the logical storage device itself.
- A storage array creates logical storage resources and presents them to hosts as LUNs.

### Example

A storage array has physical SSDs and creates a logical volume of 2 TB.

The array presents this logical volume to a server as a LUN.

The operating system discovers the LUN as a block device.

### Important LUN Terms

| Term | Meaning |
|---|---|
| LUN | Logical storage unit presented to a host |
| LUN ID | Identifier used by a host to address a logical unit within a target |
| LUN Mapping | Associating a LUN with a host or initiator group |
| LUN Masking | Restricting which initiators can access a LUN |
| Initiator | Host-side storage endpoint |
| Target | Storage-side endpoint |

### What is LUN Mapping?

- LUN mapping is the process of presenting a LUN to a particular host or initiator group.
- The storage array associates the host's initiator identity with the LUN.
- The host can discover the LUN after the storage access configuration is correct.

### LUN Mapping Flow

1. Create a storage pool.
2. Create a volume or LUN.
3. Identify the host initiator ports.
4. Create or select a host object or initiator group.
5. Map the LUN to the host.
6. Assign a LUN ID where required.
7. Rescan the host.
8. Verify that the LUN is discovered.

### LUN Mapping vs LUN Masking

| LUN Mapping | LUN Masking |
|---|---|
| Presents a LUN to a host or initiator group | Controls which initiators are permitted to access a LUN |
| Defines the host-to-LUN association | Enforces access visibility and authorization |
| Configured on the storage array | Configured on the storage array |

In many enterprise storage arrays, mapping and masking are implemented together through the same host-to-LUN presentation configuration.

### Important Interview Point

A LUN can be visible to multiple hosts, but simultaneous read/write access must be coordinated through a cluster-aware file system or application. Simply mapping the same LUN to multiple independent servers does not make an ordinary file system safe for concurrent access.

---

## 10. LUN Masking

### What is LUN Masking?

- LUN masking is a storage-array access-control mechanism.
- It controls which hosts or initiators can see and access particular LUNs.
- It prevents unauthorized hosts from accessing storage that is not assigned to them.

### Why is LUN Masking Required?

Consider a storage array connected to five servers.

The array contains multiple LUNs:

- LUN 1 for Database Server.
- LUN 2 for Application Server.
- LUN 3 for Backup Server.

Without correct access control, a host could potentially discover LUNs that belong to other systems.

LUN masking ensures that each host receives only the LUNs assigned to it.

### How Does LUN Masking Work?

1. The storage administrator identifies the host initiators.
2. The initiators are registered on the storage array.
3. A host object or initiator group is created.
4. Required LUNs are mapped to that host object.
5. The array permits access through the configured initiators.
6. Other unauthorized initiators cannot access those LUNs.

### Example

| Host | Initiator Identity | Assigned LUNs |
|---|---|---|
| Host A | WWPN-A1, WWPN-A2 | LUN 1, LUN 2 |
| Host B | WWPN-B1, WWPN-B2 | LUN 3 |
| Host C | IQN-C | LUN 4 |

### LUN Masking vs Zoning

| Feature | LUN Masking | SAN Zoning |
|---|---|---|
| Configured on | Storage array | FC switches |
| Purpose | Controls LUN access | Controls fabric connectivity |
| Scope | Host/initiator-to-LUN access | Port-to-port fabric communication |
| Technology | WWPN, IQN or host group | FC zone membership |
| Prevents | Unauthorized LUN visibility/access | Unwanted communication between FC devices |

### Important Interview Point

Zoning and LUN masking are complementary.

- Zoning controls which FC initiators and targets can communicate through the fabric.
- LUN masking controls which mapped storage resources an initiator can access.

---

## 11. Host Groups

### What is a Host Group?

- A host group is a logical collection of host initiators.
- It simplifies storage provisioning and access management.
- Instead of configuring each initiator independently for every LUN, administrators can assign initiators to a group and map storage to that group.

### What Information Is Stored in a Host Group?

Depending on the storage array, a host group may contain:

- Host names.
- FC WWPNs.
- iSCSI IQNs.
- Host operating-system type.
- Initiator-port information.
- Cluster or host relationship information.

### Example

A server has two FC HBA ports:

```text
Host: Database_Server

HBA Port 1: WWPN-A1
HBA Port 2: WWPN-A2
```

Both WWPNs are added to the same host object.

A 2 TB LUN is then mapped to that host.

Both HBA paths can access the same logical storage device through properly configured multipathing.

### Host Group Benefits

- Simplifies LUN provisioning.
- Reduces repeated configuration.
- Supports clustered host configurations.
- Improves storage access organization.
- Helps avoid mapping a LUN to the wrong initiator.

### Host Group vs Initiator Group

- A host group commonly represents one or more hosts in a storage array.
- An initiator group commonly represents the initiator identities permitted to access specific LUNs.
- Vendors use different names and object models.
- Always understand the exact meaning in the storage platform being configured.

### Important Interview Point

A host group is an administrative grouping. It does not automatically provide file-system cluster coordination. The operating system and application must still be configured correctly for shared storage access.

---

## 12. SAN Zoning

### What is SAN Zoning?

- Zoning is a Fibre Channel fabric access-control mechanism.
- It defines which FC devices are allowed to communicate with each other.
- It is configured on FC switches.
- Devices belonging to the same zone can communicate through the fabric, subject to other access controls.

### Why is Zoning Required?

Consider:

- 10 host servers.
- 2 FC switches.
- 2 storage arrays.

Not every host needs access to every storage target port.

Zoning limits unnecessary communication and helps control the available storage paths.

### How Does Zoning Work?

1. Identify the host HBA WWPNs.
2. Identify the storage target WWPNs.
3. Create zones on the FC switches.
4. Add the appropriate initiator and target members.
5. Add the zones to a zone configuration.
6. Enable the configuration.
7. Verify fabric login and device visibility.

### Single-Initiator Zoning

- A zone contains one host initiator WWPN and one or more required storage target WWPNs.
- It reduces unnecessary interactions between host initiators.
- It is a common SAN design recommendation.

### Example

```text
Zone 1:
Host_A_HBA1_WWPN
Storage_Controller_A_Port1_WWPN

Zone 2:
Host_A_HBA2_WWPN
Storage_Controller_B_Port1_WWPN
```

### Redundant SAN Fabrics

Enterprise SAN environments commonly use two independent fabrics:

- Fabric A.
- Fabric B.

The host has separate HBA paths through each fabric.

The storage array also has target ports connected to both fabrics.

This protects against failures involving an HBA, cable, switch or target port.

### Important Interview Point

Zoning is configured on the FC fabric switches. LUN masking is configured on the storage array. Both are required for a properly controlled FC SAN.

---

## 13. Soft vs Hard Zoning

### What is Soft Zoning?

- Soft zoning is based on fabric name-server visibility.
- Devices outside a zone are not advertised to an initiator through the name-server discovery process.
- It limits discovery of devices but does not necessarily enforce access control on every frame.

### What is Hard Zoning?

- Hard zoning is enforced by switch hardware.
- The switch checks frame forwarding against zoning restrictions.
- Frames that violate the zoning policy are blocked.

### Soft Zoning vs Hard Zoning

| Feature | Soft Zoning | Hard Zoning |
|---|---|---|
| Enforcement | Name-server/control-plane based | Hardware forwarding enforcement |
| Main behavior | Limits device visibility | Enforces frame-level access restrictions |
| Security | Weaker when used alone | Stronger enforcement |
| Frame inspection | Not necessarily enforced per frame | Applied during frame forwarding |
| Purpose | Restricts discovery | Restricts communication |

### Important Clarification

Do not confuse zoning membership with zoning enforcement.

**Zoning membership can be based on:**

- WWPN.
- Switch port.
- Other vendor-supported identifiers.

**Zoning enforcement can be:**

- Soft.
- Hard.
- A combination depending on switch implementation.

WWPN-based zoning does not automatically mean soft zoning. A switch can enforce WWPN-based zones in hardware.

### Important Interview Point

Hard zoning provides hardware-enforced communication restrictions. Soft zoning primarily limits device visibility through fabric services.

---

## 14. Multipathing Fundamentals

### What is Multipathing?

- Multipathing provides multiple independent I/O paths between a host and a storage device.
- It improves availability and can improve performance.
- It allows the host to continue accessing storage if one path fails.

### Why is Multipathing Required?

Consider a server connected to a storage array through:

- Two HBAs.
- Two FC switches.
- Two storage target ports.
- Separate cables and paths.

If one path fails, the host can use another available path.

### Basic Multipathing Architecture

```text
                 HOST
                  |
          -----------------
          |               |
        HBA 1           HBA 2
          |               |
       Switch A         Switch B
          |               |
      Target Port A   Target Port B
          |               |
          -----------------
                  |
              Same LUN
```

### What Does Multipath Software Do?

- Discovers multiple paths to the same LUN.
- Identifies paths belonging to the same storage device.
- Combines them into one logical multipath device.
- Monitors path health.
- Selects paths for I/O.
- Performs failover when a path becomes unavailable.
- May distribute I/O across eligible paths.

### Linux Device Mapper Multipath

On Linux, Device Mapper Multipath (DM Multipath) provides multipathing.

### Important Linux Commands

**Install the multipath package on supported RHEL systems**

```bash
dnf install device-mapper-multipath
```

**Enable multipath configuration**

```bash
mpathconf --enable
```

**Start the multipath daemon**

```bash
systemctl enable --now multipathd
```

**List multipath devices and paths**

```bash
multipath -ll
```

**List block devices**

```bash
lsblk
```

**Show SCSI devices**

```bash
lsscsi
```

**Check multipath daemon status**

```bash
systemctl status multipathd
```

### What is ALUA?

- ALUA stands for **Asymmetric Logical Unit Access**.
- It allows a storage array to report different access states for paths to a LUN.
- Some paths may be preferred or optimized.
- Other paths may remain available but provide non-optimized access.

### Common ALUA States

| State | Meaning |
|---|---|
| Active/Optimized (AO) | Path is active and preferred for I/O |
| Active/Non-Optimized (ANO) | Path is active but not preferred |
| Standby | Path is not currently available for normal I/O |
| Unavailable | Path cannot currently provide access |
| Transitioning | Path is changing access state |

The exact states and their use depend on the storage array and protocol implementation.

### Important Interview Point

Multiple paths do not necessarily mean the operating system should show multiple independent disks. Multipath software combines paths to the same LUN into one logical device.

Without correct multipathing, the host can incorrectly treat different paths to the same LUN as separate devices.

---

## 15. Path Failover and Failback

### What is Path Failover?

- Failover occurs when an active storage path becomes unavailable.
- Multipath software detects the failure.
- I/O is redirected through another eligible path.
- The goal is to maintain storage access with minimal disruption.

### Possible Path Failure Scenarios

- HBA failure.
- FC cable failure.
- FC switch failure.
- Storage target-port failure.
- Controller failure.
- iSCSI network-interface failure.
- Network connectivity loss.

### Path Failover Process

1. Host submits I/O through an active path.
2. The path experiences a failure.
3. The multipath layer detects the failure through path-checking mechanisms.
4. The affected path is marked failed or unavailable.
5. An alternate eligible path is selected.
6. I/O continues through the alternate path.
7. The failed path remains monitored for recovery.

### What is Path Failback?

- Failback occurs when a previously failed path becomes available again.
- The multipath layer detects that the path has recovered.
- The path may be restored to service.
- Depending on policy and array access states, I/O may return to the preferred path.

### Failover vs Failback

| Feature | Failover | Failback |
|---|---|---|
| Meaning | Moves I/O away from a failed path | Restores use of a recovered path |
| Trigger | Path failure | Path recovery |
| Goal | Maintain storage access | Restore preferred path configuration |
| Direction | Failed path to alternate path | Alternate path to recovered path |

### Failback Policies

Depending on the multipath implementation, failback may be:

- Immediate.
- Manual.
- Delayed.
- Based on the storage path priority or access state.

### What Should a Storage QA Engineer Validate?

- Disconnect one FC cable.
- Verify that I/O continues through another path.
- Disconnect one switch path.
- Verify multipath path-state changes.
- Restore the failed connection.
- Verify that the path returns to the expected state.
- Check whether failback occurs according to policy.
- Verify data integrity throughout the test.
- Check for unexpected I/O errors or excessive latency.

### Important Interview Point

A successful failover does not necessarily mean the application experiences zero latency. Outstanding I/O may be retried, queued or delayed during path recovery.

---

## 16. Storage Array Architecture

### What is a Storage Array?

- A storage array is a centralized storage system that provides block-level or file-level storage to hosts.
- It combines storage media, controllers, cache, connectivity and management software.
- Enterprise storage arrays are designed for availability, scalability, performance and data protection.

### Main Components of an Enterprise Storage Array

| Component | Purpose |
|---|---|
| Storage Controllers | Process host I/O and manage storage |
| Front-End Ports | Connect hosts to the storage array |
| Back-End Ports | Connect controllers to drive enclosures or storage media |
| Cache | Temporarily stores data and metadata |
| Cache Protection | Protects cached data during power failure |
| Drive Enclosures | House physical HDDs and SSDs |
| RAID Groups / Protection Groups | Provide data protection and disk organization |
| Storage Pools | Combine physical capacity into manageable logical resources |
| Management Processor | Provides monitoring and management functionality |
| Power Supplies | Provide redundant electrical power |
| Cooling System | Maintains operating temperatures |

### Typical Storage Array Architecture

```text
                 HOST SERVERS
                      |
              FC / iSCSI / SAS
                      |
              FRONT-END PORTS
                      |
             -------------------
             |                 |
        CONTROLLER A       CONTROLLER B
             |                 |
             ---------+---------
                      |
                Cache / Metadata
                      |
              BACK-END CONNECTIONS
                      |
               DRIVE ENCLOSURES
                      |
              HDDs / SAS SSDs /
                  NVMe SSDs
```

The exact architecture differs between storage vendors and product families.

### Storage Controllers

- Process read and write requests.
- Manage LUNs, volumes and storage pools.
- Coordinate RAID or other data protection.
- Manage cache.
- Communicate with host servers.
- Coordinate storage operations between controllers.

### Front-End Ports

- Connect the array to host systems.
- Common technologies include FC, iSCSI and NVMe-oF.
- Carry host read/write commands and data.

### Back-End Ports

- Connect controllers to drive enclosures or internal storage devices.
- Carry storage operations between controllers and physical media.

### Cache

- Temporarily stores data to improve I/O performance.
- Read cache may retain frequently accessed data.
- Write cache may acknowledge or stage writes according to the array's protection policy.

### Cache Protection

Enterprise arrays protect important cached write data using mechanisms such as:

- Mirrored cache between controllers.
- Battery-backed cache.
- Non-volatile memory.
- Flash-backed cache.

The purpose is to preserve acknowledged data during power or controller failures.

### Storage Array Read Operation

1. Host sends a read request.
2. Storage controller receives the request through a front-end port.
3. Controller checks whether the required data is in cache.
4. If available, data may be served from cache.
5. Otherwise, the controller retrieves data from the backend storage.
6. Data is returned to the host.

### Storage Array Write Operation

1. Host sends a write request.
2. Controller receives the request.
3. Data enters the controller's protected write path.
4. The array follows its configured write-cache and durability policy.
5. The write is committed to the backend storage according to that policy.
6. The controller reports completion to the host when the required completion conditions are met.

### Important Interview Point

A storage controller is responsible for more than just forwarding I/O. It manages host connectivity, cache, storage pools, data protection, metadata and backend drive operations.

---

## 17. Active-Active vs Active-Passive

These terms describe how storage controllers or paths handle I/O. Their exact meaning depends on the storage architecture.

### Active-Active Architecture

- Both controllers can actively process I/O.
- Both controllers may own different LUNs or storage resources.
- Some architectures allow both controllers to provide optimized access to the same logical storage.
- Workloads can be distributed across controllers.

### Active-Passive Architecture

- One controller or path is active for a given storage resource.
- Another controller or path is available for failover.
- The passive controller may not normally serve I/O for that resource.
- When the active controller fails, the standby controller takes over.

### Active-Active vs Active-Passive

| Feature | Active-Active | Active-Passive |
|---|---|---|
| Active controllers | Both can process I/O | One is active for the protected resource |
| Standby controller | Not necessarily standby | Alternate controller available |
| Load distribution | Can distribute workloads | Normally uses the active controller |
| Failover | Moves or redirects workloads as required | Transfers ownership or service to standby controller |
| Resource usage | Can use both controllers actively | Standby capacity may be underused |
| Complexity | Depends on controller coordination | Depends on ownership and failover design |

### Important ALUA Relationship

In some active-active arrays, multiple paths are active but not equally optimized.

For example:

- Active/Optimized path through the preferred controller.
- Active/Non-Optimized path through the alternate controller.

Both paths can be available, but the preferred path offers the normal optimized access route.

### Important Interview Point

Do not assume every active-active array has all paths equally optimized. Always check the array's access model and ALUA or equivalent path-state reporting.

---

## 18. Storage Pool Management

### What is a Storage Pool?

- A storage pool is a logical collection of physical storage capacity.
- It is created from available drives or drive groups.
- The storage array uses the pool to create volumes and LUNs.
- Storage pools simplify capacity management and provisioning.

### Why Are Storage Pools Required?

Without storage pools, administrators may need to manage every physical disk and allocation separately.

A pool provides a common resource from which logical storage can be created.

### Storage Pool Architecture

```text
             PHYSICAL STORAGE
                    |
             -----------------
             |               |
           SSDs             HDDs
             |               |
          RAID / DATA PROTECTION
                    |
               STORAGE POOL
                    |
          ---------------------
          |         |         |
        LUN 1     LUN 2     LUN 3
          |         |         |
        Host A    Host B    Host C
```

### Important Storage Pool Operations

- Create a storage pool.
- Add drives or drive groups.
- Create logical volumes.
- Allocate capacity.
- Expand pool capacity.
- Monitor used and free capacity.
- Monitor drive health.
- Monitor protection and rebuild status.
- Configure alerts and thresholds.
- Remove or replace drives according to supported procedures.

### Storage Pool Capacity

Important capacity terms:

| Term | Meaning |
|---|---|
| Raw Capacity | Total physical drive capacity before protection and overhead |
| Usable Capacity | Capacity available after protection and system overhead |
| Allocated Capacity | Capacity assigned to logical resources |
| Used Capacity | Physical capacity actually consumed |
| Free Capacity | Remaining available capacity |
| Over-provisioned Capacity | Logical capacity presented beyond the currently available physical allocation |

### What Should Storage QA Validate?

- Pool creation.
- Pool expansion.
- Drive failure.
- Drive replacement.
- Rebuild operation.
- Pool capacity reporting.
- Allocation and deallocation.
- Thin-provisioning behavior.
- Pool-full behavior.
- Performance under high pool utilization.
- Data availability during maintenance operations.

### Important Interview Point

A storage pool is a logical capacity-management construct. The underlying RAID, redundancy and media organization depend on the storage platform.

---

## 19. Snapshots

### What is a Snapshot?

- A snapshot is a point-in-time representation of data.
- It allows the storage system to preserve a view of data at a particular moment.
- Snapshots are commonly used for recovery, testing and data protection.
- They are usually space-efficient because unchanged data blocks can be shared with the active data.

### Why Are Snapshots Used?

- Recover files or data after accidental deletion.
- Restore data after an unwanted change.
- Provide recovery points before maintenance.
- Support backup and replication workflows.
- Create test or development copies in supported systems.

### How Do Snapshots Work?

The implementation depends on the storage array.

Common approaches include:

**1. Copy-on-Write**

- A snapshot records the original block information.
- When a block is modified, the original data is preserved for the snapshot.
- The active data can then be updated.

**2. Redirect-on-Write**

- Existing snapshot-referenced blocks remain unchanged.
- New writes are directed to new physical blocks.
- Metadata is updated to point to the correct blocks.

Modern arrays may use other metadata and pointer-based implementations.

### Snapshot Example

At 10:00 AM:

```text
Block A = Original Data
Block B = Original Data
Block C = Original Data
```

A snapshot is created.

At 10:30 AM, the host modifies Block B.

The snapshot continues to represent the earlier point in time, while the active storage reflects the new value of Block B.

### Snapshot vs Backup

| Snapshot | Backup |
|---|---|
| Point-in-time storage view | Separate protected copy of data |
| Often stored on the same array or storage system | Commonly stored on separate media or systems |
| Useful for quick recovery | Useful for broader data protection and disaster recovery |
| Depends on the underlying storage system | Can survive failure of the original storage system when properly isolated |

### Snapshot Limitations

- Snapshots can consume additional physical capacity as data changes.
- Too many retained snapshots may increase capacity consumption.
- Snapshots on the same array may be lost if the array suffers a catastrophic failure.
- Application consistency may require coordination with the application or host.

### Crash-Consistent vs Application-Consistent Snapshot

**Crash-consistent:**
- Captures the storage state at a point in time.
- Similar to what could remain after an unexpected system shutdown.
- Application recovery may be required.

**Application-consistent:**
- Application data is quiesced or coordinated before snapshot creation.
- Helps preserve application-level consistency.
- Useful for databases and enterprise applications.

### Important Interview Point

A snapshot is not automatically a backup. It is a point-in-time recovery mechanism, and its protection depends on where and how it is stored.

---

## 20. Synchronous vs Asynchronous Replication

### What is Storage Replication?

- Replication creates and maintains a copy of data on another storage system or location.
- It is commonly used for disaster recovery and business continuity.
- Replication can operate synchronously or asynchronously.

### Synchronous Replication

- Data is replicated to the remote system before the host write is acknowledged as complete.
- The local and remote copies are kept synchronized according to the replication design.
- It can provide a zero-data-loss recovery point when the replication relationship and failure conditions support that guarantee.

### Synchronous Replication Flow

1. Host sends a write to the primary storage system.
2. Primary system processes the write.
3. Data or protected write information is transmitted to the remote system.
4. Remote system confirms the required write condition.
5. Primary system acknowledges the write to the host.

### Asynchronous Replication

- The primary system acknowledges the host write without waiting for the remote copy to complete that write.
- Changes are transferred to the remote system later.
- The remote copy may lag behind the primary copy.

### Asynchronous Replication Flow

1. Host sends a write to the primary storage system.
2. Primary system processes the write.
3. Primary system acknowledges the write to the host.
4. Changed data or replication logs are queued or tracked.
5. Data is transferred to the remote system later.
6. Remote copy is updated.

### Synchronous vs Asynchronous

| Feature | Synchronous | Asynchronous |
|---|---|---|
| Remote write completion | Required before host acknowledgement under the replication contract | Not required before host acknowledgement |
| Data consistency | Maintains synchronized copies according to the design | Remote copy can lag |
| Data-loss exposure | Can provide zero RPO | Non-zero RPO is possible |
| Latency | More sensitive to network distance and remote response time | Usually lower impact on foreground write latency |
| Network requirements | Low latency and reliable connectivity | Can tolerate greater latency |
| Common use | Critical workloads requiring very low data-loss exposure | Disaster recovery over longer distances |

### Important DR Terms

**RPO – Recovery Point Objective**

- Maximum acceptable amount of data loss measured in time.
- Example: An RPO of 5 minutes means the business can tolerate losing up to approximately 5 minutes of data changes.

**RTO – Recovery Time Objective**

- Target time to restore service after a failure.
- Example: An RTO of 30 minutes means the service should be restored within that target period.

### Important Interview Point

- Synchronous replication can provide zero RPO under supported conditions.
- Asynchronous replication can have a non-zero RPO because the remote copy may lag.
- RPO and RTO are different: RPO concerns data loss, while RTO concerns recovery time.

---

## 21. Remote Copy

### What is Remote Copy?

- Remote Copy is a term used by storage vendors for copying or replicating storage data between storage systems.
- It is commonly used for disaster recovery and business continuity.
- Depending on the platform, Remote Copy may support synchronous or asynchronous replication.

### Basic Remote Copy Architecture

```text
             PRODUCTION SITE
                   |
              HOST SERVER
                   |
             PRIMARY ARRAY
                   |
             REPLICATION LINK
                   |
              REMOTE ARRAY
                   |
             DISASTER RECOVERY
                   |
              RECOVERY HOST
```

### How Remote Copy Works

1. Create the source volume or LUN.
2. Create a destination volume or LUN on the remote array.
3. Configure the replication relationship.
4. Perform the initial synchronization.
5. Replicate subsequent changes according to the selected mode.
6. Monitor replication health and lag.
7. If the primary site fails, perform the supported recovery or failover procedure.
8. Restore or reverse the replication relationship when the primary site is ready.

### Initial Synchronization vs Incremental Replication

**Initial Synchronization:**
- Copies the baseline data to the remote system.
- Establishes the initial matching copy.

**Incremental Replication:**
- Transfers changes made after the previous replication point.
- Avoids transferring the entire data set for every update.

### Remote Copy Operations

- Create replication relationship.
- Start initial synchronization.
- Monitor replication status.
- Pause or resume replication.
- Fail over to the remote copy.
- Promote the remote copy where supported.
- Resynchronize data.
- Reverse replication direction when required.

### Remote Copy vs Backup

| Remote Copy | Backup |
|---|---|
| Maintains a replicated copy of data | Maintains recovery copies over time |
| Commonly used for DR | Commonly used for recovery and retention |
| Can be synchronous or asynchronous | Usually based on backup schedules and policies |
| May replicate accidental changes or deletions | Can retain earlier versions depending on retention policy |

### Important Interview Point

Remote Copy is not one universal protocol. The exact behavior, replication mode, consistency support and failover process depend on the storage vendor.

---

## 22. Thin vs Thick Provisioning

### What is Provisioning?

Provisioning is the process of allocating logical storage capacity to hosts or applications.

### Thick Provisioning

- Physical storage capacity is reserved when the volume or LUN is created.
- The allocated capacity is committed in advance.
- It provides predictable allocation behavior.
- Unused allocated capacity may remain unavailable to other resources.

### Thin Provisioning

- Logical capacity is presented to the host without reserving all physical capacity immediately.
- Physical storage is consumed as data is written.
- It improves storage utilization.
- It allows logical capacity to exceed the currently allocated physical capacity.

### Thin vs Thick Provisioning

| Feature | Thick Provisioning | Thin Provisioning |
|---|---|---|
| Physical capacity | Reserved at creation | Allocated as needed |
| Initial physical consumption | Generally higher | Generally lower |
| Capacity efficiency | Lower when allocated space is unused | Better utilization |
| Over-provisioning | Generally avoided | Can be supported |
| Capacity monitoring | Still required | Especially important |
| Risk of pool exhaustion | Lower when reservation guarantees are enforced | Higher if overcommitment is not monitored |

### Example

A storage array has 10 TB of free physical capacity.

Three LUNs are created, each with a logical size of 5 TB.

**With thick provisioning:**
- The array must reserve the required physical capacity according to its allocation policy.
- It may not be possible to create all three LUNs if the reservation requirement cannot be satisfied.

**With thin provisioning:**
- The array may present all three 5 TB LUNs.
- Initially, physical consumption can be much lower than 15 TB.
- Physical capacity increases as data is written.

### Risks of Thin Provisioning

- The array can run out of physical capacity.
- New writes may fail if the pool becomes full.
- Multiple thin-provisioned volumes can compete for the same physical capacity.
- Capacity alerts and monitoring are essential.

### Important Interview Point

Thin provisioning does not create physical capacity. It delays physical allocation and improves utilization, but the storage team must monitor actual pool consumption.

---

## 23. Deduplication

### What is Deduplication?

- Deduplication is a storage efficiency technique that eliminates duplicate data.
- When identical data blocks are detected, the array can store one physical copy and use references to it.
- It reduces the physical storage required for repeated data.

### Example

Suppose three virtual machines contain identical operating-system blocks.

Without deduplication:

```text
VM1 -> Block A
VM2 -> Block A
VM3 -> Block A
```

Three physical copies may be stored.

With deduplication:

```text
VM1 ----\
VM2 -----+----> One shared physical block
VM3 ----/
```

Only one physical copy of the duplicate block needs to be stored, with metadata maintaining the references.

### Types of Deduplication

**1. Inline Deduplication**

- Checks for duplicate data during the write process.
- Duplicate blocks can be eliminated before being written to the storage media.
- Can reduce physical writes.
- Requires processing resources during the write path.

**2. Post-Process Deduplication**

- Data is written first.
- The storage system later scans for duplicate blocks.
- Duplicate data is consolidated.
- Requires background processing and available working capacity.

### Deduplication Benefits

- Reduces physical capacity consumption.
- Improves storage efficiency.
- Useful for virtual-machine environments with repeated operating-system data.
- Can reduce the amount of data physically written.

### Deduplication Limitations

- Effectiveness depends on data similarity.
- Encrypted or already compressed data usually offers fewer deduplication opportunities.
- Metadata and reference management require resources.
- Processing may affect CPU usage and latency.

### What Should Storage QA Validate?

- Duplicate-block detection.
- Capacity savings.
- Data integrity after deduplication.
- Read/write behavior.
- Performance impact.
- Deduplication after overwrite.
- Space reclamation after data deletion.
- Behavior during deduplication failure or interruption.

### Important Interview Point

Deduplication removes repeated data blocks. It is different from compression, which reduces the size of individual data blocks or data streams.

---

## 24. Compression

### What is Storage Compression?

- Compression reduces the amount of physical space required to store data.
- It uses algorithms to represent the same information using fewer bits.
- Enterprise storage systems may perform compression inline or after data is written.

### How Does Compression Work?

1. Host sends data to the storage array.
2. The array evaluates the data for compression.
3. A compression algorithm transforms the data into a smaller representation when possible.
4. Compressed data is stored on the physical media.
5. During reads, the data is decompressed before it is returned to the host, depending on the implementation.

### Types of Compression

**1. Inline Compression**

- Data is compressed before being written to the backend media.
- Can reduce physical writes.
- Compression processing occurs in the active write path.

**2. Post-Process Compression**

- Data is initially stored.
- Compression is performed later as a background operation.
- Can reduce foreground processing but requires background resources.

### Compression Benefits

- Reduces physical storage consumption.
- Improves storage efficiency.
- Can reduce backend write traffic.
- May improve effective capacity.

### Compression Limitations

- Compression requires processing resources.
- Already compressed files may not shrink much.
- Encrypted data is generally difficult to compress.
- Some workloads may experience additional latency or CPU usage.

### Deduplication vs Compression

| Feature | Deduplication | Compression |
|---|---|---|
| Main purpose | Eliminates duplicate data | Reduces data representation size |
| Operation | Detects repeated blocks | Encodes data more efficiently |
| Best opportunity | Repeated data | Compressible data |
| Example | Identical VM blocks | Text files and repetitive data |
| Combined use | Can be combined with compression | Can be combined with deduplication |

### Important Interview Point

Deduplication and compression are separate techniques. Enterprise arrays may use both to improve storage efficiency.

---

## 25. Storage Scalability

### What is Storage Scalability?

- Storage scalability is the ability of a storage system to increase capacity and performance as workload requirements grow.
- It includes adding capacity, improving throughput and supporting additional hosts.

### Types of Storage Scalability

**1. Scale-Up**

- Increases the resources of an existing storage system.
- Examples:
  - Adding more drives.
  - Expanding storage pools.
  - Increasing controller resources where supported.
  - Adding supported expansion shelves.

**2. Scale-Out**

- Adds additional storage nodes or systems.
- Capacity and performance can grow across multiple nodes.
- Common in clustered and distributed storage architectures.

### Scale-Up vs Scale-Out

| Feature | Scale-Up | Scale-Out |
|---|---|---|
| Expansion method | Add resources to an existing system | Add nodes or storage systems |
| Architecture | Existing system grows | Cluster or distributed system grows |
| Management | Often simpler initially | Requires coordination across nodes |
| Capacity growth | Depends on system limits | Can grow across multiple nodes |
| Performance growth | Depends on upgraded resources | Can add aggregate resources |

### Important Scalability Factors

- Maximum drive count.
- Maximum storage pool size.
- Maximum LUN or volume count.
- Maximum host and initiator count.
- Front-end port bandwidth.
- Back-end bandwidth.
- Controller CPU and memory.
- Cache capacity.
- Network bandwidth.
- Maximum supported IOPS and throughput.

### What Should Storage QA Validate?

- Pool expansion.
- Addition of new drives.
- LUN capacity expansion.
- Host connectivity after expansion.
- Performance before and after expansion.
- Rebuild behavior during expansion.
- Maximum supported configuration limits.
- Capacity reporting and monitoring.
- Behavior when the system reaches configured limits.

### Important Interview Point

Storage scalability is not just about adding disk capacity. The controllers, cache, network, back-end connectivity and software limits must also support the increased workload.

---

## 26. Detailed Iometer and FIO Configuration

# Part A – Iometer

### What is Iometer?

- Iometer is an I/O workload generator and storage benchmarking tool.
- It is used to test storage performance under different workload patterns.
- It can generate sequential and random I/O.
- It supports configurable block sizes, read/write percentages and outstanding I/O counts.
- It is used to measure performance metrics such as IOPS, throughput and response time.

### Main Iometer Components

| Component | Purpose |
|---|---|
| Iometer GUI / Manager | Configures tests and controls workload execution |
| Dynamo Worker | Executes the I/O workload on the selected system |
| Worker | Represents an I/O workload execution unit |
| Disk Target | Defines the storage device or test file being accessed |
| Access Specification | Defines the I/O pattern |
| Results | Displays collected performance measurements |

### Important Iometer Configuration Areas

**1. Disk Targets**

- Select the storage device or test file.
- Configure the target's test region.
- Configure the maximum disk size and starting sector where applicable.
- Configure the outstanding I/O count.
- Select the required disk target for the worker.

**2. Access Specifications**

An Access Specification defines the workload pattern.

Important settings include:

| Setting | Purpose |
|---|---|
| Transfer Request Size | Defines the I/O block size |
| Read/Write Distribution | Defines the percentage of reads and writes |
| Random/Sequential Distribution | Defines the access pattern |
| Burstiness | Controls how I/O requests are distributed over time |
| Alignment | Controls the alignment of I/O operations |

**3. Test Setup**

- Configure test duration.
- Configure ramp-up time where supported.
- Select the required worker and disk targets.
- Start the workload.
- Save the results.

### Important Iometer Workload Types

| Workload | Configuration Concept | Purpose |
|---|---|---|
| Random Read | Random, 100% Read | Measures random-read IOPS and latency |
| Random Write | Random, 100% Write | Measures random-write performance |
| Sequential Read | Sequential, 100% Read | Measures sequential read throughput |
| Sequential Write | Sequential, 100% Write | Measures sequential write throughput |
| Mixed Workload | Configured read/write percentages | Represents mixed application workloads |

### Example Iometer Test Profiles

**Profile 1 – Random Read**

| Parameter | Value |
|---|---|
| Transfer Request Size | 4 KB |
| Read/Write | 100% Read |
| Random/Sequential | 100% Random |
| Outstanding I/Os | 32 |
| Runtime | 300 seconds |

Purpose:
- Measure random-read performance.
- Observe IOPS and latency.

**Profile 2 – Random Mixed Workload**

| Parameter | Value |
|---|---|
| Transfer Request Size | 4 KB |
| Read/Write | 70% Read / 30% Write |
| Random/Sequential | 100% Random |
| Outstanding I/Os | 32 |
| Runtime | 300 seconds |

Purpose:
- Measure mixed random workload behavior.
- Observe the effect of writes on latency and IOPS.

**Profile 3 – Sequential Read**

| Parameter | Value |
|---|---|
| Transfer Request Size | 128 KB |
| Read/Write | 100% Read |
| Random/Sequential | 100% Sequential |
| Outstanding I/Os | 16 |
| Runtime | 300 seconds |

Purpose:
- Measure sequential read throughput.

These are example profiles, not universal performance targets. The correct values depend on the application workload and storage device.

### Iometer Performance Metrics

| Metric | Meaning |
|---|---|
| IOPS | Number of I/O operations completed per second |
| MB/s | Data transferred per second |
| Response Time | Time taken to complete an I/O |
| Read IOPS | Completed read operations per second |
| Write IOPS | Completed write operations per second |
| Read Throughput | Read data transferred per second |
| Write Throughput | Write data transferred per second |

### Important Iometer Safety Point

Iometer can write test data to the selected target. Always select a dedicated test file or disposable test device.

Do not select:

- The operating-system disk.
- A production LUN.
- A device containing important data.
- A shared disk being used by another test.

The test region and starting sector must be understood before running the workload.

---

# Part B – FIO

### What is FIO?

- FIO stands for Flexible I/O Tester.
- It is a configurable workload generator used to test storage performance.
- It supports random and sequential workloads.
- It supports read, write and mixed I/O.
- It can test filesystems and block devices.
- It reports IOPS, bandwidth and latency statistics.

### Important FIO Parameters

| Parameter | Purpose |
|---|---|
| `name` | Name of the workload |
| `filename` | File or device used for testing |
| `directory` | Directory used for test files |
| `size` | Amount of data used by the job |
| `rw` | Read/write access pattern |
| `bs` | Block size |
| `ioengine` | I/O method used by FIO |
| `iodepth` | Number of I/O operations to keep in flight per job |
| `numjobs` | Number of job instances |
| `direct` | Controls direct I/O |
| `runtime` | Test duration |
| `time_based` | Runs for a specified duration |
| `ramp_time` | Warm-up period before measurement |
| `group_reporting` | Combines reporting from multiple jobs |
| `rwmixread` | Read percentage in a mixed workload |

### Important FIO Workload Types

| FIO Option | Purpose |
|---|---|
| `read` | Sequential read |
| `write` | Sequential write |
| `randread` | Random read |
| `randwrite` | Random write |
| `randrw` | Random mixed read/write |
| `rw` | Sequential mixed read/write |
| `trim` | Sends discard/TRIM operations when supported |

### Important I/O Engines

| Engine | Purpose |
|---|---|
| `sync` | Synchronous I/O |
| `psync` | POSIX synchronous I/O |
| `libaio` | Linux native asynchronous I/O interface |
| `io_uring` | Linux asynchronous I/O interface |

The available engines depend on the FIO build and operating system.

### Understanding `iodepth`

- `iodepth` defines the number of I/O operations FIO attempts to keep outstanding for each job.
- Higher queue depth can increase storage parallelism.
- Increasing queue depth can also increase latency.
- The actual achieved depth may be lower than the configured depth.
- Synchronous I/O engines generally cannot maintain a queue depth greater than one in the same way as asynchronous engines.

### Understanding `numjobs`

- `numjobs` creates multiple instances of a job.
- It increases workload concurrency.
- Combined with `iodepth`, it can increase the total number of outstanding I/O operations.
- The aggregate concurrency is approximately `numjobs × iodepth` when every job achieves its configured depth.

### Understanding `direct=1`

- `direct=1` requests direct I/O.
- It bypasses the normal operating-system page cache for the test data path where supported.
- It helps reduce the influence of host page caching in storage benchmarks.
- It does not bypass every cache in the system. Storage-controller and drive caches may still affect results.

### Example 1 – Random Read Test

Create a dedicated test file on a test filesystem.

```bash
fio --name=randread \
--filename=/mnt/test/fio-testfile \
--size=10G \
--rw=randread \
--bs=4k \
--ioengine=libaio \
--iodepth=32 \
--numjobs=1 \
--direct=1 \
--time_based \
--runtime=300 \
--ramp_time=30 \
--group_reporting
```

Purpose:
- Generates 4 KB random reads.
- Uses an asynchronous I/O engine.
- Attempts to maintain 32 outstanding I/Os.
- Runs for 300 seconds after a 30-second ramp-up.

### Example 2 – Random Write Test

```bash
fio --name=randwrite \
--filename=/mnt/test/fio-testfile \
--size=10G \
--rw=randwrite \
--bs=4k \
--ioengine=libaio \
--iodepth=32 \
--numjobs=1 \
--direct=1 \
--time_based \
--runtime=300 \
--ramp_time=30 \
--group_reporting
```

Purpose:
- Generates 4 KB random writes.
- Measures random-write IOPS and latency.

### Example 3 – Mixed Random Read/Write Test

```bash
fio --name=randrw \
--filename=/mnt/test/fio-testfile \
--size=10G \
--rw=randrw \
--rwmixread=70 \
--rwmixwrite=30 \
--bs=4k \
--ioengine=libaio \
--iodepth=32 \
--numjobs=1 \
--direct=1 \
--time_based \
--runtime=300 \
--ramp_time=30 \
--group_reporting
```

Purpose:
- Generates a mixed random workload.
- Uses 70% reads and 30% writes.
- Helps evaluate storage behavior under a mixed workload.

### Example 4 – Sequential Read Throughput Test

```bash
fio --name=seqread \
--filename=/mnt/test/fio-testfile \
--size=10G \
--rw=read \
--bs=128k \
--ioengine=libaio \
--iodepth=16 \
--numjobs=1 \
--direct=1 \
--time_based \
--runtime=300 \
--ramp_time=30 \
--group_reporting
```

Purpose:
- Generates sequential reads.
- Uses 128 KB I/O.
- Measures sequential read throughput.

### Example FIO Job File

Instead of specifying every parameter on the command line, FIO can use a job file.

```ini
[global]
ioengine=libaio
direct=1
time_based=1
runtime=300
ramp_time=30
group_reporting=1
filename=/mnt/test/fio-testfile
size=10G

[randread_4k]
rw=randread
bs=4k
iodepth=32
numjobs=1

[seqread_128k]
stonewall
rw=read
bs=128k
iodepth=16
numjobs=1
```

Run the job file:

```bash
fio storage-test.fio
```

### FIO Results

Important output fields include:

| Metric | Meaning |
|---|---|
| IOPS | I/O operations completed per second |
| BW | Bandwidth |
| slat | Submission latency |
| clat | Completion latency |
| lat | Total I/O latency |
| avg | Average value |
| p50 | 50th percentile |
| p95 | 95th percentile |
| p99 | 99th percentile |
| p99.9 | 99.9th percentile |

### Iometer vs FIO

| Feature | Iometer | FIO |
|---|---|---|
| Interface | GUI-based manager with workers | Command-line and job-file based |
| Workload configuration | Access Specifications | Job parameters |
| Automation | Possible through configuration and execution workflows | Strong scripting and automation support |
| I/O patterns | Random, sequential and mixed | Random, sequential and mixed |
| Block sizes | Configurable | Configurable |
| Queue depth | Configurable outstanding I/Os | Configurable `iodepth` |
| Reporting | GUI results and output | Detailed text and machine-readable output options |
| Common use | Interactive storage benchmarking | Scriptable storage benchmarking and validation |

### Important Safety Rules for Iometer and FIO

- Run tests only on a dedicated test device or test file.
- A write test on a raw block device can overwrite existing data.
- A test file must have enough allocated space for the intended workload.
- Avoid benchmarking a mounted production filesystem or production LUN without authorization.
- Do not run write-intensive tests on the internal NVMe drive containing the operating system.
- Record the block size, read/write ratio, queue depth, duration and test region.
- Check the actual achieved I/O depth instead of assuming the configured depth was reached.

---

## 27. Advanced Storage Performance Analysis

### What is Storage Performance Analysis?

- Storage performance analysis is the process of measuring and investigating how a storage system performs under specific workloads.
- It helps identify bottlenecks in the host, network, storage controller, cache or backend drives.
- It is important for performance validation, troubleshooting and capacity planning.

### Important Storage Performance Metrics

**1. IOPS**

- IOPS stands for Input/Output Operations Per Second.
- It measures the number of completed I/O operations per second.
- It is commonly used to evaluate random I/O performance.

**2. Throughput**

- Throughput measures the amount of data transferred per second.
- It is commonly reported in MB/s or GB/s.
- It is important for large sequential workloads.

**3. Latency**

- Latency is the time taken to complete an I/O operation.
- It is commonly measured in microseconds or milliseconds.
- Lower latency is generally desirable.

**4. Queue Depth**

- Queue depth represents the number of outstanding I/O operations.
- Higher queue depth allows more I/O operations to be processed concurrently.
- Excessively high queue depth may increase latency.

**5. Block Size**

- Block size defines the amount of data transferred in one I/O operation.
- Small block sizes are common in random I/O workloads.
- Large block sizes are common in sequential throughput workloads.

### IOPS vs Throughput vs Latency

| Metric | What It Measures | Common Use |
|---|---|---|
| IOPS | Number of operations per second | Random I/O performance |
| Throughput | Data transferred per second | Sequential and large-block performance |
| Latency | Time taken per operation | Responsiveness |
| Queue Depth | Outstanding I/O count | Concurrency and workload pressure |

### Important Formula

Throughput is related to IOPS and block size:

\[
\text{Throughput (Bytes/s)} =
\text{IOPS} \times \text{Block Size (Bytes)}
\]

Example:

If a device performs 10,000 IOPS with a 4 KB block size:

\[
10,000 \times 4,096 =
40,960,000 \text{ Bytes/s}
\]

This is approximately 39.1 MiB/s.

### Understanding Latency Percentiles

Average latency alone does not describe the full performance behavior.

| Metric | Meaning |
|---|---|
| p50 | 50% of I/Os completed at or below this latency |
| p95 | 95% of I/Os completed at or below this latency |
| p99 | 99% of I/Os completed at or below this latency |
| p99.9 | 99.9% of I/Os completed at or below this latency |

Example:

```text
Average Latency = 2 ms
p50             = 1 ms
p95             = 4 ms
p99             = 12 ms
p99.9           = 25 ms
```

This means most I/Os complete quickly, but a small percentage experience much higher latency.

### Important Storage Workload Types

| Workload | Pattern | Typical Objective |
|---|---|---|
| Random Read | Small random reads | Measure random-read IOPS |
| Random Write | Small random writes | Measure random-write IOPS |
| Sequential Read | Large sequential reads | Measure read throughput |
| Sequential Write | Large sequential writes | Measure write throughput |
| Mixed Random | Random reads and writes | Represent mixed application workloads |
| Mixed Sequential | Sequential reads and writes | Evaluate sequential mixed workloads |

### Understanding Queue Depth and Performance

At low queue depth:

- Fewer I/Os are outstanding.
- Latency may remain low.
- The storage system may not be fully utilized.

As queue depth increases:

- More I/Os can be processed concurrently.
- IOPS and throughput may increase.
- Latency may also increase.

At saturation:

- Increasing queue depth may provide little additional throughput.
- Latency can increase significantly.
- The bottleneck may be in the host, transport, controller or backend.

### Storage Performance Bottleneck Areas

**1. Host-Side Bottlenecks**

- CPU saturation.
- High host I/O queueing.
- Driver limitations.
- File-system overhead.
- Incorrect multipath configuration.

**2. Network-Side Bottlenecks**

- FC link congestion.
- Ethernet congestion.
- Packet drops.
- Link errors.
- Incorrect link speed.
- Insufficient network bandwidth.

**3. Storage Controller Bottlenecks**

- High controller CPU utilization.
- Cache pressure.
- Front-end port saturation.
- Controller imbalance.
- Internal processing delays.

**4. Backend Storage Bottlenecks**

- Drive latency.
- RAID-group contention.
- Rebuild activity.
- Backend bandwidth limitations.
- Storage pool utilization.
- Garbage collection or other SSD internal activity.

### Common Linux Performance Commands

**1. iostat**

```bash
iostat -x 1
```

Used to monitor:

- Device utilization.
- Read/write throughput.
- IOPS.
- Average request size.
- Average queue size.
- Device latency-related metrics.

**2. Multipath Status**

```bash
multipath -ll
```

Used to verify:

- Multipath device status.
- Available paths.
- Path state.
- Path grouping.

**3. Block Device Information**

```bash
lsblk
```

Used to identify:

- Disks.
- Partitions.
- Multipath devices.
- Mount points.

**4. SCSI Device Listing**

```bash
lsscsi
```

Used to inspect discovered SCSI devices and their addresses.

**5. iSCSI Session Status**

```bash
iscsiadm -m session -P 3
```

Used to inspect active iSCSI sessions and connection information.

### A Practical Storage Performance Validation Process

1. Identify the storage device or LUN.
2. Confirm the host can access the correct device.
3. Verify multipath configuration where applicable.
4. Record the storage configuration.
5. Select a workload that represents the test objective.
6. Choose block size.
7. Select random or sequential access.
8. Select read/write percentage.
9. Configure queue depth and job count.
10. Set test duration and warm-up period.
11. Run the workload.
12. Collect IOPS, throughput and latency.
13. Check host CPU and memory utilization.
14. Check network and path health.
15. Check storage-controller and backend metrics.
16. Repeat the test under the same conditions.
17. Compare the results against the baseline or expected performance.
18. Investigate any unexpected performance degradation.

### Example Performance Test Matrix

| Test | Block Size | Workload | Read/Write | Main Metric |
|---|---|---|---|---|
| Test 1 | 4 KB | Random | 100% Read | Read IOPS |
| Test 2 | 4 KB | Random | 100% Write | Write IOPS |
| Test 3 | 4 KB | Random | 70/30 | Mixed IOPS and latency |
| Test 4 | 128 KB | Sequential | 100% Read | Read throughput |
| Test 5 | 128 KB | Sequential | 100% Write | Write throughput |
| Test 6 | 1 MB | Sequential | 100% Read | Maximum sequential throughput |
| Test 7 | 4 KB | Random | 100% Read, varying queue depth | Latency vs queue depth |

These are example test profiles. Actual test parameters should be selected based on the device, application and performance requirement.

### What Should Be Recorded During Performance Testing?

- Storage array model.
- Controller configuration.
- Drive type and count.
- RAID or data-protection configuration.
- Storage pool configuration.
- LUN size.
- Host operating system.
- HBA/NIC model and driver.
- FC or Ethernet link speed.
- Multipath policy.
- Block size.
- Read/write percentage.
- Random/sequential ratio.
- Queue depth.
- Number of jobs or workers.
- Test duration.
- IOPS.
- Throughput.
- Average latency.
- p95 and p99 latency.
- CPU utilization.
- Controller utilization.
- Path utilization and errors.

### Important Performance Analysis Concepts

**1. High IOPS but Low Throughput**

Possible reason:
- Small block-size operations.
- High number of small random I/Os.

**2. High Throughput but Lower IOPS**

Possible reason:
- Large block-size operations.
- Sequential workload.

**3. High Average Latency**

Possible reason:
- Storage saturation.
- High queue depth.
- Controller contention.
- Backend drive bottleneck.
- Network congestion.

**4. High p99 Latency but Normal Average Latency**

Possible reason:
- Occasional long-running I/Os.
- Background rebuild or maintenance operations.
- Path switching.
- Cache or backend contention.

**5. Low Performance Despite High Queue Depth**

Possible reason:
- Bottleneck elsewhere in the I/O path.
- Insufficient number of active paths.
- CPU limitation.
- Controller or backend saturation.
- I/O engine not achieving the configured queue depth.

### Important Interview Point

Never judge storage performance using IOPS alone.

Always analyze:

- IOPS.
- Throughput.
- Average latency.
- p95 and p99 latency.
- Queue depth.
- Host and storage-system utilization.
- Network and multipath health.

A performance result is meaningful only when the workload configuration and test environment are recorded and repeatable.

---

# Quick Revision

| Topic | Important Point |
|---|---|
| DAS | Directly connected storage |
| SAN | Network providing block-level storage access |
| NAS | Network providing file-level storage access |
| Block Storage | Access through logical blocks and LBAs |
| File Storage | Access through files and directories |
| FC | Fibre Channel storage networking |
| iSCSI | SCSI over TCP/IP |
| FCP | SCSI protocol mapping over Fibre Channel |
| FCoE | Fibre Channel frames over Ethernet |
| CNA | Converged Network Adapter |
| DCB | Data Center Bridging |
| PFC | Priority-based Flow Control |
| FIP | FCoE Initialization Protocol |
| N_Port | End-device FC port |
| F_Port | Switch port connected to an N_Port |
| E_Port | Switch port connecting to another switch |
| FCID | 24-bit FC fabric address |
| FLOGI | Fabric Login |
| FC-0 | Physical interface |
| FC-1 | Encoding and decoding |
| FC-2 | Frames, sequences, exchanges and flow control |
| FC-3 | Common services |
| FC-4 | Upper-layer protocol mapping |
| WWNN | Identifies a node |
| WWPN | Identifies an FC port |
| IQN | iSCSI Qualified Name |
| iSCSI Discovery | Finds available iSCSI targets |
| iSCSI Login | Establishes the operational session |
| LUN | Logical storage unit presented to a host |
| LUN Mapping | Associates a LUN with a host |
| LUN Masking | Restricts which initiators can access a LUN |
| Host Group | Collection of host initiators |
| Zoning | Controls communication within an FC fabric |
| Soft Zoning | Name-server-based visibility restriction |
| Hard Zoning | Hardware-enforced frame restriction |
| Multipathing | Multiple paths to the same storage device |
| ALUA | Reports asymmetric path access states |
| Failover | Moves I/O away from a failed path |
| Failback | Restores a recovered path |
| Active-Active | Both controllers can actively process I/O |
| Active-Passive | One controller is active for a resource and another is available for takeover |
| Storage Pool | Logical collection of physical storage capacity |
| Snapshot | Point-in-time representation of data |
| Synchronous Replication | Remote write completion required before host acknowledgement under the replication contract |
| Asynchronous Replication | Remote copy can lag behind the primary |
| RPO | Maximum tolerable data-loss interval |
| RTO | Target service-recovery time |
| Remote Copy | Vendor-specific storage replication capability |
| Thick Provisioning | Physical capacity reserved in advance |
| Thin Provisioning | Physical capacity allocated as needed |
| Deduplication | Eliminates duplicate data blocks |
| Compression | Reduces data representation size |
| Scale-Up | Adds resources to an existing system |
| Scale-Out | Adds nodes or systems |
| Iometer | Storage workload generator and benchmarking tool |
| FIO | Flexible I/O Tester |
| IOPS | I/O operations per second |
| Throughput | Data transferred per second |
| Latency | Time taken to complete an I/O |
| Queue Depth | Number of outstanding I/O requests |

# Storage QA / Validation Interview Focus

- Be able to explain the complete host-to-storage I/O path for FC and iSCSI.
- Clearly distinguish block-level SAN access from file-level NAS access.
- Know the FC port types and FC-0 through FC-4 layers.
- Understand FLOGI, FCID, WWNN and WWPN.
- Understand how an iSCSI initiator discovers a target and establishes a session.
- Know the difference between zoning and LUN masking.
- Understand how host groups and LUN mapping provide storage access.
- Explain multipathing, ALUA, failover and failback.
- Understand the storage controller, front-end, backend, cache and storage-pool architecture.
- Explain active-active and active-passive behavior without assuming all paths are equally optimized.
- Understand snapshot, replication and Remote Copy operations.
- Explain the difference between synchronous and asynchronous replication.
- Understand thin provisioning, thick provisioning, deduplication and compression.
- Know how to configure basic random and sequential workloads using Iometer and FIO.
- Be able to interpret IOPS, throughput, average latency and latency percentiles.
- During performance validation, investigate the entire I/O path rather than assuming the storage drive is the bottleneck.

