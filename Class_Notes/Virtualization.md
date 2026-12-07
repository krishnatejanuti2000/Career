# SUBJECT 4 — VIRTUALIZATION
## Complete Interview Preparation Q&A

---

# 1. VIRTUALIZATION FUNDAMENTALS

### Q1. What is virtualization?

Virtualization is a technology that allows us to create multiple virtual computing environments on a single physical server.

Instead of running only one operating system directly on physical hardware, virtualization allows multiple Virtual Machines (VMs) to run on the same physical server through a hypervisor.

Each VM can have its own:
- Guest Operating System.
- Virtual CPU.
- Virtual Memory.
- Virtual Storage.
- Virtual Network Interface.

The physical server's resources are shared among the virtual machines.

**Example:**

One physical server running VMware ESXi can host multiple VMs, such as:
- VM1 — Windows Server.
- VM2 — RHEL Linux.
- VM3 — Ubuntu Linux.
- VM4 — Another application server.

Each VM operates as an independent virtual system.

### Q2. Why do we use virtualization?

Virtualization allows organizations to use physical server resources more efficiently.

Main reasons:

1. **Better resource utilization:** Multiple VMs can share the CPU, RAM and storage resources of one physical server.
2. **Server consolidation:** Multiple workloads can run on fewer physical servers.
3. **Cost reduction:** Reduces the number of physical servers, power requirements and maintenance effort.
4. **Isolation:** Each VM operates in its own virtual environment.
5. **Flexibility:** VMs can be created, modified, cloned and deleted as needed.
6. **Availability:** Features such as VMware HA can restart VMs on another host after a host failure.
7. **Migration:** Running VMs can be migrated between supported ESXi hosts.

### Q3. What are the advantages and disadvantages of virtualization?

**Advantages:**
- Better utilization of physical resources.
- Reduced hardware and operational costs.
- Faster VM provisioning.
- Easier workload management.
- VM isolation.
- Migration and availability features.
- Easier creation of test environments.

**Disadvantages:**
- Multiple VMs compete for physical resources.
- A physical host failure can affect multiple VMs.
- Performance can be affected by resource contention.
- Virtualization infrastructure adds complexity.
- Requires proper configuration, monitoring and management.

**Example:** If multiple VMs consume too much CPU or memory on the same ESXi host, they can experience performance degradation.

### Q4. What is the difference between a physical server and a Virtual Machine?

| Physical Server | Virtual Machine |
|---|---|
| Actual hardware system | Software-based virtual computer |
| Contains physical CPU sockets | Uses allocated virtual CPUs |
| Contains physical RAM | Uses allocated virtual memory |
| Has physical storage connectivity | Uses virtual disks |
| Has physical network interfaces | Uses virtual network interfaces |
| Runs an OS directly or a hypervisor | Runs a guest OS through a hypervisor |
| Hardware resources are physically installed | Resources are allocated from the physical host |

**Example:**

A physical server may have 32 CPU cores and 256 GB RAM.

A hypervisor can allocate virtual CPUs and memory to multiple VMs according to the available resources and configured limits.

### Q5. What is a bare-metal server? How is it related to virtualization?

A bare-metal server is a physical server where an operating system or workload runs directly on the hardware without a virtualization layer.

For example, installing RHEL directly on a physical server is a bare-metal OS installation.

There is an important distinction:

- **Bare-metal server:** A physical machine running an OS directly on its hardware.
- **Bare-metal hypervisor:** A hypervisor such as VMware ESXi installed directly on physical server hardware.

A Type 1 hypervisor does not require a general-purpose host operating system underneath it.

---

# 2. HYPERVISOR

### Q6. What is a hypervisor?

A hypervisor is a virtualization layer that allows multiple Virtual Machines to run on a physical computer.

It manages and allocates physical resources such as:
- CPU.
- Memory.
- Storage.
- Network connectivity.

It also provides the virtual hardware that guest operating systems use.

**Example:** VMware ESXi is a hypervisor that allows multiple VMs to run on one physical server.

### Q7. What are the two types of hypervisors?

There are two main types:

**1. Type 1 Hypervisor — Bare-metal**

- Runs directly on physical server hardware.
- Does not require a general-purpose host OS underneath it.
- Commonly used in data centers and enterprise environments.
- Designed for server virtualization.

Examples:
- VMware ESXi.
- Microsoft Hyper-V.
- Citrix Hypervisor / XenServer.
- KVM-based virtualization.
- Nutanix AHV.

**2. Type 2 Hypervisor — Hosted**

- Runs as an application on top of an existing host operating system.
- The host OS manages the physical hardware.
- Commonly used for desktop virtualization and development environments.

Examples include VMware Workstation and Oracle VirtualBox.

### Q8. What is the difference between Type 1 and Type 2 hypervisors?

| Type 1 | Type 2 |
|---|---|
| Runs directly on physical hardware | Runs on top of a host OS |
| Bare-metal architecture | Hosted architecture |
| Common in enterprise data centers | Common in desktop and development environments |
| Directly manages hardware resources through its virtualization layer | Depends on the host OS for hardware access |
| Examples: ESXi, Hyper-V | Examples: VMware Workstation, VirtualBox |

**Interview example:**

In an enterprise data center, we generally use a Type 1 hypervisor such as VMware ESXi to run multiple server VMs.

For learning or testing virtualization on a personal computer, we may use a Type 2 hypervisor such as VirtualBox.

### Q9. What are some virtualization platforms other than VMware ESXi?

Some commonly used platforms are:

| Platform | Description |
|---|---|
| VMware ESXi | Enterprise bare-metal hypervisor |
| Microsoft Hyper-V | Microsoft's virtualization platform |
| KVM | Kernel-based Virtual Machine technology in Linux |
| Nutanix AHV | Hypervisor used in Nutanix infrastructure |
| Citrix Hypervisor / XenServer | Xen-based virtualization platform |

The main concept is similar: they provide a way to run and manage virtual machines using physical computing resources.

---

# 3. VMWARE ESXi AND VIRTUAL MACHINES

### Q10. What is VMware ESXi?

VMware ESXi is a Type 1 bare-metal hypervisor developed by VMware.

It is installed directly on physical server hardware.

Its responsibilities include:
- Managing physical CPU resources.
- Managing physical memory.
- Providing virtual hardware to VMs.
- Managing virtual machine execution.
- Providing virtual networking.
- Connecting VMs to datastores and storage.

It allows multiple VMs to run on the same physical server.

### Q11. Explain the basic ESXi architecture.

A simplified ESXi architecture contains three layers:

**1. Physical Hardware**
- CPU.
- RAM.
- Storage.
- Network adapters.
- Other server components.

**2. ESXi Hypervisor**
- Manages physical hardware resources.
- Allocates resources to VMs.
- Provides virtual hardware.
- Manages VM execution and connectivity.

**3. Virtual Machines**
- Each VM has its own virtual hardware.
- Each VM runs a guest operating system.
- Applications run inside the guest OS.

Simplified architecture:

```text
+--------------------------------+
|             VM 1               |
| Guest OS + Applications        |
| vCPU + vRAM + Virtual Disk      |
+--------------------------------+
|             VM 2               |
| Guest OS + Applications        |
| vCPU + vRAM + Virtual Disk      |
+--------------------------------+
|             VM 3               |
| Guest OS + Applications        |
| vCPU + vRAM + Virtual Disk      |
+--------------------------------+
|          ESXi Hypervisor        |
+--------------------------------+
|        Physical Hardware        |
| CPU | RAM | Storage | Network   |
+--------------------------------+
```

### Q12. What is a Virtual Machine?

A Virtual Machine is a software-based computer that runs on a physical system through a hypervisor.

It behaves like an independent computer and can run its own operating system and applications.

A VM has virtualized resources such as:
- vCPU.
- Virtual Memory.
- Virtual Disk.
- Virtual NIC.

**Example:** We can create a VM with 4 virtual CPUs, 8 GB virtual memory and a 100 GB virtual disk, then install RHEL inside it.

### Q13. How are physical resources shared among multiple VMs?

The ESXi hypervisor manages the physical resources and allocates them to different VMs.

**CPU:**
Virtual CPUs are scheduled to execute on available physical CPU cores or logical processors.

**Memory:**
VM memory is backed by physical host memory, subject to the hypervisor's memory management and resource policies.

**Storage:**
VM virtual disks are stored as files on datastores.

**Networking:**
VM virtual NICs connect to virtual switches, which provide connectivity to other VMs and external networks through physical network adapters.

Multiple VMs share the host's physical resources, so resource allocation and monitoring are important.

### Q14. Explain the components of a Virtual Machine.

**1. Guest OS**

The operating system installed inside the VM.

Examples: Windows Server, RHEL and Ubuntu.

**2. vCPU — Virtual CPU**

The virtual processor resources allocated to the VM.

The hypervisor schedules vCPU execution on physical CPU resources.

**3. Virtual Memory**

The RAM capacity configured for the VM.

The hypervisor backs this memory with host memory and manages resource usage.

**4. Virtual Storage**

Storage presented to the VM as virtual disks.

The virtual disks are stored as files on an ESXi datastore.

**5. Virtual Switch**

A software-based switch that connects VMs to each other and to external networks.

**6. Virtual NIC**

A virtual network adapter assigned to the VM.

It provides network connectivity to the guest operating system.

### Q15. How do you create a VM and install a Guest OS in VMware ESXi?

A typical workflow is:

1. Log in to the ESXi Host Client or vCenter.
2. Select the ESXi host or required cluster.
3. Select **Create/Register VM**.
4. Choose **Create a new virtual machine**.
5. Enter the VM name.
6. Select the compatible VM hardware version.
7. Select the guest operating system type and version.
8. Select the datastore where VM files will be stored.
9. Configure virtual hardware:
   - Number of vCPUs.
   - Memory.
   - Virtual disk capacity.
   - Virtual NIC and network.
10. Attach the guest OS ISO image.
11. Power on the VM.
12. Open the VM console.
13. Follow the OS installation procedure.
14. Verify that the guest OS boots successfully.

After installation, verify that the VM has the expected CPU, memory, disk and network configuration.

---

# 4. DATASTORE AND VM FILES

### Q16. What is a datastore?

A datastore is a logical storage location used by ESXi to store virtual machine files and other virtualization-related files.

A datastore can contain:
- VM configuration files.
- Virtual disk files.
- Snapshot-related files.
- VM log files.
- ISO images.
- Other VM-related files.

The datastore provides the storage space used by virtual machines.

**Example:**

An ESXi host may have a datastore named `Datastore1` with enough capacity to store multiple VM virtual disks and configuration files.

### Q17. What is VMFS?

VMFS stands for Virtual Machine File System.

It is VMware's clustered filesystem designed for storing virtual machine files on supported block storage.

It allows supported ESXi hosts to access VMFS datastores in a coordinated manner.

It is commonly used with shared block storage such as SAN LUNs.

The main purpose is to provide storage for:
- VM configuration files.
- Virtual disks.
- Snapshot files.
- Other VM-related data.

### Q18. What is the difference between local and shared datastores?

**Local Datastore:**
- Uses storage directly attached to an ESXi host.
- Accessible to that host.
- Not automatically shared with other ESXi hosts.

**Shared Datastore:**
- Uses storage accessible by multiple ESXi hosts.
- Can be provided through supported shared storage technologies.
- Important for features such as standard vMotion and VMware HA configurations.

Examples:
- VMFS datastore on shared SAN storage.
- NFS datastore presented to multiple ESXi hosts.

| Local Datastore | Shared Datastore |
|---|---|
| Directly attached to one host | Accessible by multiple hosts |
| Usually limited to that host | Supports shared access |
| Not sufficient for standard shared-storage migration between hosts | Commonly used for host migration and cluster features |

### Q19. Explain the common Virtual Machine files.

VMware VMs use different files for configuration, storage, snapshots and logging.

| File extension | Purpose |
|---|---|
| `.vmx` | VM configuration file |
| `.vmdk` | Virtual disk file |
| `.vmsd` | Snapshot metadata file |
| `.vmem` | VM memory backing file |
| `.vmsn` | Snapshot state file |
| `.log` | VM log file |

**1. .vmx**

Contains VM configuration information.

Examples:
- Virtual CPU configuration.
- Memory configuration.
- Virtual NIC settings.
- Virtual disk references.

**2. .vmdk**

Represents the VM's virtual disk.

The virtual disk may consist of a small descriptor file and one or more data extent files, depending on its format.

**3. .vmsd**

Stores snapshot metadata and information about a VM's snapshot hierarchy.

**4. .vmem**

A file used to back VM memory in certain situations, such as when the VM is powered on or when snapshot-related memory state is stored.

**5. .vmsn**

Stores the state information associated with a VM snapshot, including memory state when memory is captured.

**6. .log**

Contains VM log information useful for troubleshooting VM operations and failures.

File presence and usage depend on the VM's state and configuration.

### Q20. How do you manage a datastore in ESXi?

A basic datastore-management workflow includes:

1. Log in to ESXi Host Client or vCenter.
2. Navigate to Storage.
3. View the available datastores.
4. Check datastore capacity and free space.
5. Check datastore accessibility and health.
6. Create or mount a supported datastore when required.
7. Browse datastore files.
8. Upload or download supported files, such as ISO images.
9. Check which VMs are using the datastore.
10. Monitor datastore capacity and performance.

Before modifying or removing a datastore, verify that it does not contain active VM files or other required data.

---

# 5. VIRTUAL NETWORKING

### Q21. What is a Virtual Switch?

A Virtual Switch (vSwitch) is a software-based network switch provided by the hypervisor.

It allows VMs to communicate with:
- Other VMs.
- The physical network.
- Other supported virtual networks.

A virtual NIC in a VM connects to a virtual switch through a port group.

Physical network adapters, often called uplinks, connect the virtual switch to the external physical network.

### Q22. What are the two main types of VMware virtual switches?

**1. Standard vSwitch (vSS)**

- Configured and managed separately on an ESXi host.
- Connects VMs and supported host networking interfaces.
- Can provide connectivity to the external network through physical NIC uplinks.

**2. Distributed vSwitch (vDS)**

- Centrally managed through vCenter.
- Can provide consistent network configuration across multiple ESXi hosts.
- Helps maintain consistent networking when VMs migrate between hosts.

### Q23. What is the difference between Standard and Distributed vSwitch?

| Standard vSwitch | Distributed vSwitch |
|---|---|
| Configured per ESXi host | Managed centrally through vCenter |
| Each host has its own switch configuration | Provides consistent configuration across participating hosts |
| Management is host-specific | Centralized management |
| Suitable for simpler host-level networking | Useful for larger multi-host environments |

**Example:**

Suppose a cluster contains four ESXi hosts.

With standard switches, equivalent networking must be configured and maintained on each host.

With a distributed switch, the network configuration can be managed centrally across the participating hosts.

### Q24. What is a Port Group?

A Port Group is a logical collection of network ports on a virtual switch.

It defines the network configuration and policies used by connected virtual NICs or host networking interfaces.

A VM's virtual NIC connects to a port group to obtain network connectivity.

A port group can define:
- VLAN configuration.
- Network policies.
- Security settings.
- Traffic-related settings.

**Example:**

A VM attached to the `Production` port group can communicate through the network associated with that port group, subject to its VLAN and network configuration.

### Q25. How does a VM communicate with the external network?

The basic connectivity path is:

```text
Guest OS
   |
Virtual NIC (vNIC)
   |
Port Group
   |
Virtual Switch
   |
Physical NIC (Uplink)
   |
Physical Network Switch
   |
External Network
```

The VM sends network traffic through its virtual NIC.

The virtual switch forwards traffic according to its network configuration.

If the traffic needs to leave the ESXi host, it passes through a physical NIC uplink connected to the physical network.

---

# 6. VM MIGRATION

### Q26. What is VM Migration?

VM migration is the process of moving a virtual machine from one location to another in a virtualization environment.

Depending on the migration type, we may move:
- The VM's execution from one ESXi host to another.
- The VM's files from one datastore to another.
- Both the VM's execution and storage.

Migration is useful for:
- Load balancing.
- Hardware maintenance.
- Resource optimization.
- Planned maintenance.
- Reducing service disruption.

### Q27. What is the difference between Hot Migration and Cold Migration?

**Hot Migration:**
- The VM is powered on during migration.
- The VM can continue running during the operation.
- Used to reduce service interruption.
- vMotion is a common example.

**Cold Migration:**
- The VM is powered off before migration.
- The powered-off VM is moved to another host or location.
- Suitable when downtime is acceptable.

| Hot Migration | Cold Migration |
|---|---|
| VM remains powered on | VM is powered off |
| Designed to minimize service interruption | Requires VM downtime |
| Commonly uses vMotion | Moves a powered-off VM |
| Useful for maintenance and load balancing | Useful for planned relocation |

### Q28. What is vMotion? How does it work?

vMotion is VMware's technology for migrating a powered-on VM from one ESXi host to another.

The VM continues running while its execution state is transferred.

Simplified process:

1. Select the source and destination ESXi hosts.
2. Verify compatibility and resource availability.
3. Establish the required migration connectivity.
4. Transfer the VM's memory and execution state.
5. Coordinate the final switchover.
6. Resume VM execution on the destination host.

In a standard compute-only vMotion setup, the VM's files remain on shared storage accessible to both hosts.

The goal is to migrate the running VM with minimal service interruption.

### Q29. What are the requirements for vMotion?

The common requirements for standard vMotion include:

1. Source and destination ESXi hosts must be compatible.
2. The required vMotion network connectivity must be configured.
3. Shared storage must be available to both hosts for a standard shared-storage migration.
4. The VM's network connectivity must be available on the destination host.
5. Compatible virtual machine and CPU configurations are required.
6. The destination host must have sufficient CPU and memory resources.
7. The migration-related VMkernel networking must be configured correctly.

**Important:** vSphere versions and migration modes may support additional workflows, including migration combined with storage movement. Requirements depend on the chosen migration type and platform version.

### Q30. What is Storage vMotion?

Storage vMotion is VMware's technology for migrating a VM's storage files from one datastore to another while the VM remains powered on.

The VM continues running while its virtual disk and related files are moved.

**Example:**

A VM is currently using `Datastore1`.

If `Datastore1` is running out of capacity, we can migrate the VM's storage to `Datastore2` using Storage vMotion, subject to compatibility and available resources.

The VM's execution remains on its current ESXi host during a storage-only migration.

### Q31. What are the requirements for Storage vMotion?

Common requirements include:

1. Source and destination datastores must be accessible to the ESXi host.
2. The destination datastore must have enough free capacity.
3. The VM's storage configuration must be supported for the migration.
4. The ESXi host must have sufficient resources.
5. Required storage and network connectivity must be available.
6. The selected migration workflow must be supported by the ESXi/vCenter environment.

### Q32. What is the difference between vMotion and Storage vMotion?

| vMotion | Storage vMotion |
|---|---|
| Moves a powered-on VM between ESXi hosts | Moves VM files between datastores |
| Changes the compute host | Changes the VM's storage location |
| VM memory and execution state are transferred | Virtual disks and related VM files are transferred |
| Standard compute-only migration uses shared storage | Requires accessible source and destination datastores |
| Used for host maintenance and load balancing | Used for storage maintenance and capacity balancing |

**Combined migration:**

A migration can also move a running VM to another ESXi host and another datastore as part of the same workflow, when supported.

---

# 7. vCENTER AND CLUSTERS

### Q33. What is vCenter?

VMware vCenter Server is a centralized management platform used to manage multiple ESXi hosts and their virtual machines.

It provides centralized management for:
- ESXi hosts.
- Virtual machines.
- Clusters.
- Datastores.
- Virtual networking.
- HA.
- DRS.
- Other supported vSphere features.

Instead of managing every ESXi host independently, administrators can use vCenter to manage the virtualization environment centrally.

**Important distinction:**
- ESXi = hypervisor that runs VMs.
- vCenter = management platform for ESXi hosts and their resources.

### Q34. Can multiple ESXi hosts be managed through vCenter?

Yes.

Multiple ESXi hosts can be added to vCenter and managed centrally.

An administrator can:
- Monitor host health.
- Manage VMs.
- View datastores.
- Configure clusters.
- Configure HA and DRS.
- Perform VM migrations.
- Manage supported virtual networking.

This makes it easier to operate a multi-host virtualization environment.

### Q35. What is a Cluster in VMware?

A cluster is a logical group of ESXi hosts managed together through vCenter.

The hosts contribute their available resources to the cluster.

Cluster-level features can include:
- VMware HA.
- VMware DRS.
- Fault Tolerance support.
- Centralized resource management.

**Example:**

A cluster may contain three ESXi hosts.

VMs can run on these hosts, and supported cluster features can help restart or migrate VMs when required.

### Q36. Why do we create clusters?

Clusters help organizations manage multiple ESXi hosts as a common resource pool.

Main reasons:

1. **High Availability:** Restart VMs on surviving hosts after a supported host failure.
2. **Load balancing:** Distribute workloads across hosts.
3. **Resource management:** Manage CPU and memory resources collectively.
4. **Maintenance:** Move workloads away from a host before planned maintenance.
5. **Centralized management:** Manage multiple hosts using vCenter.

The exact cluster capabilities depend on the configured licenses, product version and hardware compatibility.

---

# 8. HIGH AVAILABILITY (HA)

### Q37. What is VMware HA?

VMware HA stands for High Availability.

It is a cluster feature that helps minimize VM downtime when an ESXi host fails.

When a host failure is detected, HA can restart the affected VMs on other healthy ESXi hosts in the cluster, assuming the required resources and storage are available.

**Important:** HA restarts VMs. It does not keep the VM continuously executing without interruption during the host failure.

### Q38. How does VMware HA work?

A simplified HA workflow is:

1. Multiple ESXi hosts are configured in a cluster.
2. HA is enabled at the cluster level.
3. HA agents are installed and configured on the hosts.
4. The agents monitor host availability using heartbeat mechanisms.
5. If a host failure is detected, HA determines which VMs were affected.
6. HA selects another available ESXi host.
7. The affected VMs are restarted on the surviving host.
8. Their guest operating systems and applications start again.

The objective is to restore service with less manual intervention.

### Q39. What are HA Agents and FDM?

FDM stands for Fault Domain Manager.

It is the VMware HA agent technology used on ESXi hosts.

FDM agents participate in cluster monitoring and failure handling.

Their responsibilities include:
- Monitoring host availability.
- Exchanging heartbeat information.
- Detecting host failures or communication problems.
- Coordinating VM restart decisions.
- Participating in HA cluster operations.

### Q40. What is the heartbeat mechanism in VMware HA?

Heartbeat is a monitoring mechanism used by HA agents to check whether ESXi hosts are communicating and available.

Hosts exchange heartbeat information over the configured management network.

If a host stops responding, HA investigates whether the host has failed or whether there is a network communication issue.

Datastore heartbeating can also help distinguish certain host failure and network-partition situations.

**Example:**

If an ESXi host becomes unreachable and stops sending heartbeats, HA can determine whether the affected VMs should be restarted on surviving hosts.

### Q41. What happens to VMs when an ESXi host fails in an HA-enabled cluster?

Suppose a cluster contains:

- ESXi Host 1.
- ESXi Host 2.
- ESXi Host 3.

VM1 and VM2 are running on Host 1.

If Host 1 fails:

1. HA detects the failure.
2. HA identifies the affected VMs.
3. It selects suitable surviving hosts.
4. VM1 and VM2 are restarted on available hosts.
5. Their guest operating systems boot.
6. Applications become available again after startup.

There is downtime during detection and restart.

HA does not provide the same uninterrupted execution behavior as Fault Tolerance.

### Q42. What are the requirements for VMware HA?

Common requirements include:

1. At least two compatible ESXi hosts in the cluster.
2. HA enabled at cluster level.
3. vCenter used for cluster configuration.
4. HA agents functioning correctly.
5. Sufficient CPU and memory capacity on surviving hosts.
6. Required networking and storage connectivity.
7. Appropriate VM restart and resource policies.

For shared-storage HA designs, the affected VMs' files must be accessible to the surviving hosts.

### Q43. How do you enable VMware HA on a cluster?

A typical workflow:

1. Log in to vCenter.
2. Select the required data center.
3. Create or select an ESXi cluster.
4. Add the required ESXi hosts.
5. Open cluster configuration.
6. Navigate to the Availability section.
7. Enable vSphere HA.
8. Review admission-control settings.
9. Configure appropriate failure and VM restart policies.
10. Verify that HA agents are configured successfully on the hosts.

The exact menus depend on the vCenter version.

---

# 9. FAULT TOLERANCE (FT) AND DRS

### Q44. What is VMware Fault Tolerance (FT)?

Fault Tolerance is a VMware availability feature that provides continuous protection for supported VMs against an eligible host failure.

It maintains a primary VM and a secondary VM on different ESXi hosts.

The secondary VM is kept synchronized with the primary.

If the primary host fails, the secondary VM can take over execution with little or no interruption to supported workloads.

FT is intended for workloads that require stronger availability than a normal HA restart.

### Q45. How does VMware Fault Tolerance work?

A simplified workflow:

1. The primary VM runs on one ESXi host.
2. A secondary VM runs on another ESXi host.
3. The secondary VM is kept synchronized with the primary VM.
4. The system maintains the required state and execution consistency.
5. If the primary host fails, the secondary VM takes over.
6. A new secondary VM can be created to restore redundancy.

The goal is to protect the VM from an eligible host failure without requiring a normal VM restart.

### Q46. What are Primary and Secondary VMs in Fault Tolerance?

**Primary VM:**
- The active VM.
- Executes the guest workload.
- Handles normal VM operations.

**Secondary VM:**
- Runs on another ESXi host.
- Maintains synchronized execution state.
- Can take over if the primary VM or its host fails.

After a failover, the secondary becomes the active VM.

### Q47. What is the difference between HA and FT?

| VMware HA | VMware FT |
|---|---|
| Restarts affected VMs on surviving hosts | Maintains a synchronized secondary VM |
| VM downtime occurs during restart | Designed to provide continuous availability for supported workloads |
| Provides recovery after host failure | Provides stronger protection against eligible host failure |
| Does not continuously replicate VM execution state in the FT manner | Maintains primary and secondary VM execution state |
| More commonly used for general cluster availability | Used for workloads requiring higher availability |

**Remember:**

HA = Restart the VM after host failure.

FT = Maintain a synchronized secondary VM so it can take over.

### Q48. What are the requirements for Fault Tolerance?

Common requirements include:

1. Compatible ESXi hosts and CPU configurations.
2. Shared storage accessible to the participating hosts.
3. Sufficient CPU and memory resources.
4. Correct VMkernel networking for FT traffic.
5. Supported VM configuration and hardware version.
6. Required network connectivity between the participating hosts.
7. Platform and licensing support for the required FT configuration.

FT eligibility and limits depend on the vSphere version, hardware and VM configuration.

### Q49. What is VMware DRS?

DRS stands for Distributed Resource Scheduler.

It is a VMware cluster feature that helps balance VM workloads across multiple ESXi hosts.

It monitors resource utilization and can recommend or automatically perform VM migrations using vMotion.

The purpose is to improve resource distribution and utilization across the cluster.

### Q50. How does DRS work?

A simplified workflow:

1. Multiple ESXi hosts are configured in a cluster.
2. DRS is enabled at the cluster level.
3. DRS monitors resource usage across the hosts.
4. It evaluates whether the workload is balanced.
5. If a host is overloaded or resources are unevenly distributed, DRS identifies possible migration opportunities.
6. It can provide migration recommendations or automatically migrate VMs, depending on its configured automation level.
7. The cluster becomes more balanced.

**Example:**

Suppose Host 1 is heavily loaded while Host 2 has sufficient spare resources.

DRS may recommend or automatically migrate a VM from Host 1 to Host 2 using vMotion.

### Q51. What is automatic VM migration in DRS?

When DRS is configured for automatic migration, it can use vMotion to move VMs between ESXi hosts according to cluster resource conditions and policies.

The objective is to distribute workloads more effectively.

For example:
- Host 1 has high CPU utilization.
- Host 2 has available CPU capacity.
- DRS evaluates the conditions.
- DRS may migrate a suitable VM from Host 1 to Host 2.

This helps reduce resource imbalance.

### Q52. What are the requirements for DRS?

Common requirements include:

1. A properly configured ESXi cluster.
2. vCenter management.
3. Compatible ESXi hosts.
4. Shared storage or a migration workflow that supports the required movement.
5. vMotion networking configured correctly.
6. Sufficient CPU and memory resources.
7. Compatible VM networks and destination host connectivity.
8. DRS enabled at the cluster level.

DRS and HA are separate features. A cluster can use both when the environment supports them.

---

# 10. SNAPSHOTS, CLONES AND TEMPLATES

### Q53. What is a VM Snapshot?

A snapshot captures the state of a VM at a particular point in time.

It allows us to return the VM to an earlier captured state.

Depending on the snapshot settings, the captured state can include:
- Virtual disk state.
- VM configuration/state information.
- Memory state, when memory capture is selected.

When a snapshot is created, the VM's subsequent disk changes are tracked through snapshot-related disk files.

**Example:**

Before installing a new OS patch or application, we can take a snapshot.

If the update causes a problem, we can revert to the earlier snapshot state.

### Q54. How do you create a snapshot in VMware?

A typical workflow:

1. Log in to vCenter or the ESXi Host Client.
2. Select the required VM.
3. Right-click the VM.
4. Open the Snapshots menu.
5. Select Take Snapshot.
6. Enter a snapshot name and description.
7. Choose whether to capture the VM's memory state, if appropriate.
8. Confirm the operation.

The snapshot information and related files are stored on the datastore.

### Q55. What are the operations that can be performed on a snapshot?

The three common operations are:

**1. Take Snapshot**

Captures the VM's state at a particular point in time.

**2. Revert Snapshot**

Returns the VM to the previously captured snapshot state.

Changes made after the selected snapshot may be discarded from the active state.

**3. Delete Snapshot**

Removes the selected snapshot and consolidates its changes into the parent virtual disk as required.

Deleting a snapshot does not mean deleting the VM.

### Q56. What is the difference between a Snapshot and a Backup?

| Snapshot | Backup |
|---|---|
| Captures a point-in-time VM state | Creates a separate recovery copy |
| Commonly stored on the same datastore | Can be stored on separate storage or backup infrastructure |
| Useful for short-term rollback | Designed for data protection and recovery |
| Depends on the VM's snapshot chain | Can provide independent recovery capability |
| Not a replacement for backup | Used for recovery after failures and data loss |

**Important interview point:**

A snapshot is not a backup.

If the datastore fails or its data is lost, snapshots stored on that datastore may also be lost.

Snapshots should not be treated as long-term backups.

### Q57. What is a VM Clone?

A clone is a copy of an existing Virtual Machine.

It creates another VM with its own virtual hardware configuration and virtual disk data according to the selected clone type.

Clones are useful for:
- Creating test environments.
- Duplicating VM configurations.
- Preparing multiple similar VMs.
- Application testing.
- Creating separate development environments.

**Example:**

If we have a configured RHEL VM, we can clone it to create another VM for testing without installing RHEL from the beginning.

### Q58. What is the difference between Hot Clone and Cold Clone?

**Cold Clone:**
- The source VM is powered off.
- The clone operation is performed on a powered-off VM.
- Commonly used when the VM can be shut down.

**Hot Clone:**
- The source VM is powered on.
- The clone operation is performed while the VM is running.
- It requires a supported cloning method and consistent source state.

| Cold Clone | Hot Clone |
|---|---|
| Source VM is powered off | Source VM is powered on |
| VM downtime is required | Designed to avoid shutting down the source VM |
| Simpler source-state consistency | Requires supported online cloning behavior |

### Q59. What is the difference between a Snapshot and a Clone?

| Snapshot | Clone |
|---|---|
| Captures a VM state at a point in time | Creates another VM |
| Used for rollback | Used to create a separate VM |
| Belongs to the source VM's snapshot chain | Represents a separate VM object |
| Usually used for short-term protection before changes | Used for testing, development and duplication |
| Reverting returns the source VM to an earlier state | The clone can be operated independently according to its clone type |

**Example:**

Before patching a VM, create a snapshot so you can revert it.

To create a separate testing VM with the same starting configuration, create a clone.

### Q60. What is a VM Template?

A VM Template is a prepared base image of a virtual machine.

It contains a configured VM that can be used to deploy multiple new VMs.

It is commonly called a golden image.

A template can contain:
- Guest OS.
- Standard configuration.
- Required software.
- Common settings.

Templates help maintain consistency and reduce repetitive VM creation work.

A template is generally not used as a normal running VM. We deploy new VMs from it.

### Q61. What is the difference between a Clone and a Template?

| Clone | Template |
|---|---|
| Creates a separate VM copy | Creates a reusable base image |
| The clone can be powered on and used as a VM | Normally used as a source for deploying new VMs |
| Useful for duplicating an existing VM | Useful for standardized repeated deployment |
| Created for a particular workload or environment | Used as a common starting point for multiple VMs |

**Example:**

A company prepares a RHEL template with standard configurations.

Whenever a new RHEL VM is required, the administrator deploys a VM from that template.

### Q62. How do you create a Template and deploy a VM from it?

A typical workflow:

**Creating a Template:**

1. Prepare a VM with the required guest OS.
2. Install and configure the required software.
3. Complete the standard configuration.
4. Shut down the VM if required by the conversion workflow.
5. Log in to vCenter.
6. Select the VM.
7. Choose the option to convert it to a template.
8. Confirm the conversion.

**Deploying a VM from a Template:**

1. Log in to vCenter.
2. Navigate to the required template.
3. Select Deploy VM from Template.
4. Enter the new VM name.
5. Select the destination compute resource.
6. Select the datastore.
7. Configure the network and any deployment options.
8. Complete the deployment.
9. Power on the newly deployed VM.
10. Verify that the guest OS boots correctly.

---

# PRACTICAL VIRTUALIZATION SCENARIOS

### Q63. A VM is running slowly. How would you investigate?

I would check the VM and the underlying ESXi host.

**1. VM resource configuration**
- Check allocated vCPU.
- Check configured memory.
- Check virtual disk configuration.

**2. ESXi host resource usage**
- Check CPU utilization.
- Check memory utilization.
- Check whether multiple VMs are competing for resources.

**3. Datastore**
- Check available datastore capacity.
- Check storage performance and latency.
- Check whether the datastore is accessible.

**4. Network**
- Check the VM's virtual NIC.
- Check the connected port group.
- Check network connectivity.

**5. Logs**
- Review VM logs and relevant host logs.

After identifying the bottleneck, I would isolate it and verify whether performance improves after the corrective action.

### Q64. A VM is not getting network connectivity. What would you check?

I would follow the network connectivity path.

1. Verify the guest OS network configuration.
2. Check whether the VM's virtual NIC is connected.
3. Verify the VM is attached to the correct port group.
4. Check virtual switch configuration.
5. Check VLAN configuration.
6. Verify physical NIC uplink status.
7. Check the physical network switch and connectivity.
8. Test communication again.

The issue could be in the guest OS, virtual networking or physical network.

### Q65. A VM cannot access its virtual disk. How would you troubleshoot it?

I would check the storage path systematically.

1. Verify that the VM is powered on and check its virtual disk configuration.
2. Confirm that the VM's datastore is accessible.
3. Check whether the virtual disk file is available.
4. Check datastore capacity.
5. Review ESXi and VM logs.
6. Check the underlying physical storage or storage connectivity when required.
7. Identify whether the failure is at the guest, VM, ESXi or physical-storage layer.
8. Verify disk access after the corrective action.

### Q66. An ESXi host fails while several VMs are running. What happens?

The result depends on the cluster configuration.

**Without HA:**
- The VMs on the failed host stop running.
- Manual recovery may be required.

**With HA:**
- HA detects the host failure.
- It identifies the affected VMs.
- It attempts to restart them on healthy hosts in the cluster.
- Some downtime occurs while the VMs restart.

**With FT for an eligible VM:**
- The secondary VM can take over if the primary host fails.
- The objective is to avoid the normal VM restart interruption.

### Q67. A datastore is running out of space. What virtualization feature can help?

Storage vMotion can help by moving VM files from one datastore to another datastore with sufficient free capacity while the VM remains powered on.

Before performing it, I would:
1. Check source and destination datastore capacity.
2. Verify datastore accessibility.
3. Confirm migration compatibility.
4. Perform the migration.
5. Verify the VM remains operational.
6. Check that the VM files are now located on the intended datastore.

---

# QUICK REVISION — IMPORTANT DIFFERENCES

| Topic | Key distinction |
|---|---|
| Physical Server vs VM | Physical hardware vs software-based virtual computer |
| Type 1 vs Type 2 | Bare-metal hypervisor vs hosted hypervisor |
| ESXi vs vCenter | Hypervisor vs centralized management platform |
| Host vs Guest | Physical ESXi server vs OS running inside a VM |
| VMFS vs Datastore | Filesystem used by VMware vs logical storage location |
| Local vs Shared Datastore | Host-attached storage vs storage accessible by multiple hosts |
| .vmx vs .vmdk | VM configuration vs virtual disk |
| Standard vs Distributed vSwitch | Per-host configuration vs centrally managed switch |
| Hot vs Cold Migration | Powered-on vs powered-off VM migration |
| vMotion vs Storage vMotion | Host/execution migration vs datastore/storage migration |
| vCenter vs Cluster | Central management platform vs group of ESXi hosts |
| HA vs FT | VM restart after failure vs synchronized secondary VM |
| HA vs DRS | Availability/restart feature vs resource-balancing feature |
| Snapshot vs Backup | Point-in-time rollback state vs recovery copy |
| Snapshot vs Clone | State of a VM vs separate VM copy |
| Clone vs Template | Copy of a VM vs reusable golden image |

---

# HOW TO ANSWER VIRTUALIZATION QUESTIONS IN AN INTERVIEW
