# VIRTUALIZATION PREPARATION

---

# PRIORITY 1 — ESSENTIAL

---

## Q1. What is Virtualization? Explain its purpose, benefits and limitations.

**Answer:**

Virtualization is a technology that allows multiple Virtual Machines (VMs) to run on a single physical server using a hypervisor.

Each VM receives virtualized resources such as:

- vCPU.
- Virtual memory.
- Virtual disk.
- Virtual NIC.
- Guest Operating System.

**Purpose and benefits:**

- Improves physical hardware utilization.
- Allows multiple workloads to run on one physical server.
- Keeps workloads in separate virtual environments.
- Makes it easier to create and manage separate server environments.

**Supplementary clarification — limitations:** The uploaded notes do not enumerate limitations. Common practical limitations include resource contention when several VMs compete for CPU, memory or storage; dependence on the physical host; and additional management and licensing requirements. Virtualization does not remove the need for physical hardware redundancy or backups.

---

## Q2. What is a Hypervisor? Explain Type 1 and Type 2 Hypervisors and their differences.

**Answer:**

A hypervisor is the virtualization layer that creates and manages Virtual Machines. It provides virtualized resources to VMs and manages their use of the physical server resources.

**Type 1 Hypervisor — Bare-Metal:**

- Runs directly on physical server hardware.
- Commonly used in enterprise server environments.
- Example: VMware ESXi.

**Type 2 Hypervisor — Hosted:**

- Runs as an application on top of a host operating system.
- Commonly used for desktop virtualization and development.
- Examples: VMware Workstation and Oracle VirtualBox.

| Type 1 | Type 2 |
|---|---|
| Runs directly on physical hardware | Runs on top of a host OS |
| Bare-metal hypervisor | Hosted hypervisor |
| Common in enterprise data centers | Common in desktop environments |
| Directly manages virtualization resources | Depends on the host OS for hardware access |
| Example: ESXi | Example: VMware Workstation |

---

## Q3. What is VMware ESXi? Explain its Bare-Metal Architecture.

**Answer:**

VMware ESXi is a Type 1 bare-metal hypervisor installed directly on physical server hardware. It manages physical resources and provides virtual hardware to Virtual Machines.

**Important architecture components:**

1. **VMkernel:** The core virtualization kernel. It manages CPU scheduling, memory, storage, networking and VM execution.
2. **Virtual Machines:** Run Guest Operating Systems and receive virtual CPU, memory, storage and network devices.
3. **VMX Process:** Supports individual VM execution and manages VM-specific operations and interactions with virtual devices.
4. **Management agents:** `hostd` manages ESXi host and VM operations; `vpxa` supports communication between ESXi and vCenter.
5. **Virtual networking:** Uses virtual switches and VMkernel network interfaces to connect VMs and host services to networks.
6. **Storage stack:** Provides access to datastores and VM virtual disks, including local and shared storage.

**Simplified architecture:**

```text
+----------------------------------+
| VM 1             | VM 2          |
| Guest OS         | Guest OS      |
+----------------------------------+
|           VMX / VM Services      |
+----------------------------------+
|              VMkernel            |
| CPU | Memory | Storage | Network |
+----------------------------------+
|         Physical Hardware        |
+----------------------------------+
```

---

## Q4. What is a Virtual Machine? Explain its important components, including vCPU, vRAM, vNIC, VMDK and Guest OS.

**Answer:**

A Virtual Machine is a software-based computer that runs on a hypervisor. Multiple VMs share the physical server resources through the hypervisor.

**Important components:**

- **vCPU:** Virtual processor resources allocated to the VM. The hypervisor schedules their execution on physical CPU resources.
- **vRAM:** The virtual memory allocated to the VM from the host's physical memory resources.
- **vNIC:** Virtual network adapter used by the VM to communicate through a virtual switch and configured port group.
- **VMDK:** VMware virtual disk file structure that represents the VM's virtual disk and its data.
- **Guest OS:** The operating system installed and running inside the VM.

A VM also uses virtual hardware such as virtual storage controllers and other virtual devices presented by the hypervisor.

---

## Q5. What is a Datastore? What is VMFS?

**Answer:**

A **datastore** is a logical storage location used by ESXi to store VM-related files. It can contain:

- VM configuration files.
- Virtual disks.
- Snapshot files.
- VM logs.
- ISO images.

Datastores can be backed by local disks, SAN block storage, NFS storage and other supported storage formats.

**VMFS** stands for Virtual Machine File System. It is VMware's clustered filesystem used to store virtual machine files on supported block storage. It allows multiple compatible ESXi hosts to access a shared datastore in a coordinated manner. It is commonly used with Fibre Channel and iSCSI block storage.

---

## Q6. What is a Virtual Switch? Explain Standard vSwitch and Distributed vSwitch.

**Answer:**

A Virtual Switch (vSwitch) is a software-based network switch provided by the hypervisor. It connects VMs to each other and, when required, to the external physical network.

A VM connects through its virtual NIC to a port group on the virtual switch. A physical NIC uplink connects the virtual switch to the physical network.

**Network path:**

```text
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

**Standard vSwitch (vSS):**

- Configured independently on each ESXi host.
- Each host maintains its own virtual-switch configuration.
- Suitable for simpler environments.

**Distributed vSwitch (vDS):**

- Managed centrally through vCenter.
- Provides consistent networking across participating ESXi hosts.
- Helps maintain consistent configuration during VM migration.

| Standard vSwitch | Distributed vSwitch |
|---|---|
| Configured per host | Centrally managed |
| Host-specific configuration | Shared configuration across participating hosts |
| Managed at ESXi level | Managed through vCenter |

---

## Q7. What are the steps to create a VM and install a Guest OS in VMware ESXi?

**Answer:**

1. Log in to the ESXi Host Client or vCenter.
2. Select **Create/Register VM**.
3. Enter the VM name.
4. Select the compatible Guest OS type and version.
5. Select a datastore.
6. Configure the required vCPU.
7. Configure memory (vRAM).
8. Create a virtual disk.
9. Configure the virtual NIC and port group.
10. Attach the Guest OS ISO image.
11. Power on the VM.
12. Open the VM console.
13. Install the operating system by following the installer.
14. Verify that the Guest OS boots successfully.

---

## Q8. What is a VM Snapshot? How is it different from a Backup?

**Answer:**

A VM Snapshot captures the state of a virtual machine at a particular point in time. Depending on the selected settings, it can capture virtual disk state, VM state information and memory state.

For example, before installing a software update, I can take a snapshot. If the update causes a problem, I can revert to the earlier state.

A snapshot uses snapshot-related virtual disk files to track subsequent changes.

| Snapshot | Backup |
|---|---|
| Captures a VM's point-in-time state | Creates a recovery copy using a backup solution |
| Commonly stored on the VM's datastore | Can be stored on separate storage or backup infrastructure |
| Useful for short-term rollback | Designed for data protection and disaster recovery |
| Depends on the underlying VM disk chain | Provides a separate recovery copy, depending on the backup design |

**Important:** A snapshot is not a substitute for a backup. If the underlying datastore or base virtual disk is lost, the snapshot alone is not sufficient for recovery. Long-lived snapshots can also affect performance and storage management.

---

## Q9. What is a VM Clone? What is a VM Template? Explain their differences and deployment.

**Answer:**

**VM Clone:** A clone is a copy of an existing VM. It creates another VM with its own virtual hardware configuration and virtual disk data according to the selected clone operation. It is useful for development, testing and creating duplicate environments.

**VM Template:** A template is a prepared reusable base image used to deploy multiple similar VMs. It can contain a Guest OS, standard configuration, common software and required settings. Templates help maintain consistency and reduce repetitive installation work.

| Clone | Template |
|---|---|
| Creates a separate VM copy | Provides a reusable base image |
| Can be powered on and operated as a VM | Used to deploy multiple VMs |
| Useful for a separate duplicate workload | Helps standardize repeated VM deployments |

**Deploy a VM from a Template:**

1. Log in to vCenter.
2. Locate the required VM template.
3. Select **Deploy VM from Template**.
4. Enter the new VM name.
5. Select the destination host or cluster.
6. Select a datastore.
7. Configure network and deployment settings.
8. Complete deployment.
9. Power on the new VM.
10. Verify the Guest OS and networking.

---

## Q10. What are vMotion and Storage vMotion? Explain their differences, hot/cold migration and important prerequisites.

**Answer:**

**vMotion** migrates a powered-on VM from one ESXi host to another with minimal interruption. It transfers the VM's memory and execution state, coordinates the final switchover and resumes execution on the destination host.

**Storage vMotion** migrates VM storage files from one datastore to another while the VM remains powered on. In a storage-only migration, the VM's compute execution remains on the same host.

| vMotion | Storage vMotion |
|---|---|
| Migrates VM execution between ESXi hosts | Migrates VM storage files between datastores |
| Transfers memory and execution state | Transfers virtual disks and related storage files |
| Commonly used for host maintenance | Commonly used for storage maintenance or capacity balancing |
| Traditional compute-only migration requires shared storage accessible to both hosts | Source and destination datastores must be accessible for the selected migration workflow |

**Hot and cold migration — supplementary clarification:** The uploaded notes describe vMotion and Storage vMotion as operations on a powered-on VM; this is commonly called a hot or live migration. Cold migration refers to moving a powered-off VM. The supplied notes do not provide a separate cold-migration procedure.

**Prerequisites and checks supported by the notes:**

- Check CPU and VM compatibility between source and destination hosts.
- Verify that the destination host has sufficient resources.
- Verify VM network availability and configure the required vMotion networking.
- For traditional compute-only vMotion, ensure the shared storage is accessible to both hosts.
- For Storage vMotion, verify access to the source and destination datastores.
- Confirm that the selected migration workflow is supported by the vSphere environment.

Some supported vSphere workflows allow compute and storage to be migrated together (shared-nothing migration).

---

# PRIORITY 2 — IMPORTANT

---

## Q1. What is vCenter? Why is it used?

**Answer:**

vCenter Server is VMware's centralized management platform for vSphere environments.

It is used to manage:

- ESXi hosts.
- Virtual machines.
- Clusters.
- Datastores.
- Virtual networking.
- High Availability (HA).
- Distributed Resource Scheduler (DRS).
- Other supported vSphere functions.

**Difference:** ESXi is the hypervisor that runs VMs. vCenter centrally manages multiple ESXi hosts and their virtual infrastructure.

---

## Q2. What is a VMware Cluster? Explain its purpose, requirements and basic configuration.

**Answer:**

A VMware Cluster is a logical group of ESXi hosts managed through vCenter. It enables centralized resource and availability management.

**Basic configuration workflow:**

1. Install and configure compatible ESXi hosts.
2. Configure management networking.
3. Configure vMotion networking.
4. Prepare shared storage where required.
5. Install or deploy vCenter Server.
6. Create a data center in vCenter.
7. Create a cluster.
8. Add the ESXi hosts to the cluster.
9. Configure networking consistently across hosts.
10. Configure shared storage access.
11. Enable HA if required.
12. Enable DRS if required.
13. Configure admission control and resource policies.
14. Verify cluster health.

---

## Q3. What is VMware HA? Explain its working during an ESXi host failure.

**Answer:**

HA stands for High Availability. VMware HA helps restart affected VMs on surviving ESXi hosts after an eligible host failure.

It uses Fault Domain Manager (FDM) agents on ESXi hosts. The agents use management-network and datastore heartbeat mechanisms to monitor host availability.

**Working:**

1. HA monitors the availability of ESXi hosts.
2. When a host failure is detected, HA determines which host is unavailable.
3. It identifies the affected VMs.
4. It selects healthy hosts with available resources.
5. It restarts the affected VMs on available hosts.

**Important:** HA restarts the VM. It does not provide the uninterrupted execution behavior of Fault Tolerance.

---

## Q4. What is VMware Fault Tolerance (FT)? Explain its working.

**Answer:**

Fault Tolerance provides continuous protection for supported VMs against eligible host failures. It maintains a Primary VM and a Secondary VM on different ESXi hosts.

**Working:**

1. The Primary VM runs the workload on the source host.
2. The Secondary VM runs on another host.
3. The VM execution state is synchronized between them.
4. If the primary host fails, the secondary can take over, aiming to avoid the normal VM restart interruption.
5. A new secondary is created to restore redundancy.

FT requirements depend on the vSphere release, VM configuration, CPU compatibility, storage and networking.

---

## Q5. What is VMware DRS? How does it manage resources across ESXi hosts?

**Answer:**

DRS stands for Distributed Resource Scheduler. It manages resource distribution across ESXi hosts in a cluster.

It monitors:

- CPU resource availability.
- Memory resource availability.
- VM demand.
- Cluster resource conditions.

DRS can recommend or automatically perform VM migrations using vMotion, depending on the configured automation level. It aims to ensure VMs have the required resources; it does not necessarily force identical utilization on every host.

---

## Q6. What is the difference between HA, FT and DRS?

**Answer:**

| Feature | Main purpose | What it does |
|---|---|---|
| HA | Availability after host failure | Restarts affected VMs on surviving ESXi hosts |
| FT | Continuous protection for supported VMs | Maintains synchronized Primary and Secondary VM execution |
| DRS | Resource distribution | Balances and allocates resources across ESXi hosts, using recommendations or vMotion as configured |

---

## Q7. What are the steps to install VMware ESXi?

**Answer:**

1. Verify server hardware compatibility.
2. Obtain the appropriate ESXi installation image.
3. Create bootable USB media or use BMC Virtual Media.
4. Attach the installation media to the server.
5. Power on the server and select the installation boot device.
6. Start the ESXi installer.
7. Accept the license agreement.
8. Select the target installation device carefully.
9. Select the keyboard layout.
10. Set the root password.
11. Confirm and start the installation.
12. Reboot after installation completes.
13. Configure the management network.
14. Verify the management IP.
15. Access the ESXi Host Client.

The exact screens and supported installation process vary by ESXi release and server hardware. Verify the target installation device carefully before proceeding.

---

## Q8. Explain common Virtual Machine file extensions in VMware ESXi.

**Answer:**

| File extension | Purpose |
|---|---|
| `.vmx` | VM configuration file |
| `.vmdk` | Virtual disk descriptor or disk metadata |
| `-flat.vmdk` | Common virtual disk data extent |
| `-delta.vmdk` | Snapshot delta disk in certain formats |
| `-sesparse.vmdk` | Snapshot-related sparse disk format |
| `.vmsd` | Snapshot metadata |
| `.vmsn` | Snapshot state file; may contain memory state |
| `.vmem` | VM memory backing file |
| `.vswp` | VM swap file used by ESXi |
| `.nvram` | VM firmware settings |
| `.log` | VM log file |
| `.vmxf` | Additional VM configuration information |

**Important distinctions:** `.vmx` describes VM configuration; `.vmdk` represents virtual disk structure and data; `.vmsd` records snapshot metadata; `.vmsn` stores snapshot state. The exact files present depend on VM state, disk format, snapshot state and configuration.

---

## Q9. Explain VMware VM Resource Management, including Shares, Reservations and Limits.

**Answer:**

VMware manages VM resources through resource allocation and scheduling.

1. **Shares:** Define relative priority when resources are contended. A VM with higher shares receives a greater proportion of available resources during contention.
2. **Reservation:** Guarantees a specified amount of resource capacity.
3. **Limit:** Restricts the maximum resource consumption.
4. **CPU Scheduling:** The hypervisor schedules vCPU execution on physical CPU resources.
5. **Memory Management:** Allocates and manages physical memory for VMs and may use memory-reclamation methods under pressure.
6. **NUMA:** Places VM memory and CPU resources with awareness of NUMA topology.
7. **Resource Pools:** Group VMs and provide hierarchical resource allocation.

**Remember:** Reservation = minimum guaranteed resource; Limit = maximum permitted resource; Shares = relative priority during contention. A configured limit can restrict performance even when the physical host has unused resources.

---

# PRIORITY 3 — SECONDARY

---

## Q1. Explain VMware HA Configuration in detail, including Host Monitoring, Datastore Heartbeating and Admission Control.

**Answer:**

VMware HA provides VM restart capability after eligible ESXi host failures. It is enabled and configured at the cluster level.

**Important configuration areas:**

1. **HA Enablement:** Enable vSphere HA at the cluster level and deploy/configure FDM agents on the hosts.
2. **Host Monitoring:** Monitor ESXi host availability using heartbeats.
3. **Datastore Heartbeating:** Use supported shared datastores to help distinguish a host failure from a management-network partition scenario.
4. **Admission Control:** Reserve enough cluster resources for the configured failure tolerance. It prevents excessive VM placement that would make the selected failure capacity unavailable.
5. **VM Restart Priority:** Determines the restart priority of affected VMs.
6. **Host Isolation Response:** Defines what a host should do when it loses network connectivity to the HA cluster but may still be running.
7. **VM Monitoring:** Can monitor VM or application heartbeats when supported and configured.
8. **Verification:** Check HA agent status, check cluster health and perform a controlled failure test in a lab environment.

HA is designed to restart VMs; it does not provide uninterrupted execution like FT.

---

## Q2. Explain VMware Fault Tolerance Requirements in detail, including CPU compatibility, networking, shared storage and resource requirements.

**Answer:**

Fault Tolerance maintains Primary and Secondary VM instances on different ESXi hosts. The participating hosts and VM configuration must meet the supported FT requirements.

**Common requirements:**

- Compatible ESXi hosts.
- Compatible CPU and VM configurations.
- Shared storage accessible to participating hosts.
- Dedicated or suitably provisioned FT logging network connectivity.
- Sufficient CPU and memory resources.
- Supported VM hardware version and Guest OS configuration.
- Appropriate vCenter and licensing support.
- Network and storage redundancy.

**Working:**

1. The Primary VM runs on the source host.
2. The Secondary VM runs on another host.
3. VM execution state is synchronized.
4. If the primary host fails, the secondary takes over.
5. A new secondary is created to restore redundancy.

**Important:** FT limits and supported VM configurations depend on the vSphere release, hardware, licensing and configuration. Check the compatibility guide for the exact environment instead of assuming a universal maximum.

---

 # Git and Version Awareness Preparation

---

# 1. GIT

## Q1. What is Git? What is a Git Repository?

Git is a **distributed version-control system** used to track changes in files and manage project development.

A Git repository stores:

- Project files.
- Commit history and version history.
- Branch information.
- Repository configuration and metadata.

There are two common repository locations:

**Local Repository**

- Stored on the developer's computer.
- Used to track local changes and create commits.

**Remote Repository**

- Hosted on a service such as GitHub, GitLab or Bitbucket.
- Used to share code and collaborate with other developers.

Git helps developers maintain change history, work on separate branches and combine changes in a controlled manner.

---

## Q2. Explain important Git Commands. What is the difference between Git Push and Git Pull?

### Important Git Commands

| Command | Purpose |
|---|---|
| `git init` | Initialize a new local repository. |
| `git clone <URL>` | Copy an existing remote repository to the local system. |
| `git status` | Check the current working-tree and staging status. |
| `git add <file>` | Stage a file's changes for the next commit. |
| `git add .` | Stage changes in the current directory and its subdirectories. |
| `git commit -m "message"` | Save staged changes as a commit in local history. |
| `git log` | View commit history. |
| `git diff` | View changes that have not been staged. |
| `git branch` | List or manage branches. |
| `git switch <branch>` | Switch to an existing branch. |
| `git switch -c <branch>` | Create and switch to a new branch. |
| `git merge <branch>` | Merge the named branch into the current branch. |
| `git fetch` | Download remote updates without integrating them into the current branch. |
| `git pull` | Fetch remote changes and integrate them into the current branch. |
| `git push` | Send local commits to a remote repository. |
| `git remote -v` | Display configured remote repositories. |

### Git Push

`git push` sends local commits to a remote repository and updates the corresponding remote branch.

Example:

```bash
git push origin main
```

### Git Pull

`git pull` fetches changes from a remote repository and integrates them into the current local branch. Depending on configuration, the integration may use merge or rebase behavior.

Example:

```bash
git pull origin main
```

### Main Difference

| Git Push | Git Pull |
|---|---|
| Sends local commits to the remote repository. | Downloads and integrates remote changes into the current local branch. |
| Local to remote. | Remote to local. |
| Used to share local work. | Used to update local work. |

**Remember:** `git fetch` downloads remote updates but does not integrate them into the current branch; `git pull` performs fetch followed by integration.

---

## Q3. What is Git Merge? Explain a Basic Git Branching Workflow.

**Git Merge** combines changes from one branch into another branch. The branch receiving the changes is the branch currently checked out.

Example:

```bash
git switch main
git merge feature
```

This merges the `feature` branch into the current `main` branch.

Git may perform a fast-forward merge or a three-way merge. If the same part of a file has conflicting changes, Git reports a merge conflict that must be resolved before the merge can be completed.

### Basic Git Branching Workflow

1. Clone the remote repository:

   ```bash
   git clone https://github.com/user/storage-project.git
   ```

2. Enter the repository directory:

   ```bash
   cd storage-project
   ```

3. Check the repository status:

   ```bash
   git status
   ```

4. Create and switch to a feature branch:

   ```bash
   git switch -c nvme-validation
   ```

5. Modify the required project files.

6. Stage the changes:

   ```bash
   git add .
   ```

7. Commit the staged changes:

   ```bash
   git commit -m "Add NVMe validation tests"
   ```

8. Push the feature branch to the remote repository:

   ```bash
   git push -u origin nvme-validation
   ```

9. Create a Pull Request on GitHub or GitLab for review.

10. After review and approval, merge the feature branch into the main branch.

Git preserves the project history and allows team members to work on separate branches before combining their changes.

---

# 2. VERSION AWARENESS

---

## Q1. What is the current Ubuntu version? How do you verify it?

As of **22 December 2026**:

- **Latest standard/interim release:** Ubuntu 26.10 — *Stonking Stingray*, released on 15 October 2026.
- **Latest LTS release:** Ubuntu 26.04.1 LTS — *Resolute Raccoon*, released on 27 August 2026.
- Ubuntu 24.04 LTS also remains within its standard support period; its current point release is 24.04.5 LTS.

Ubuntu releases a new version approximately every six months. Interim releases receive a shorter support period, while LTS releases are published every two years and receive five years of standard security maintenance. For enterprise and server environments, an LTS release is generally preferred when longer support and stability are required.

### Verify the installed Ubuntu version

```bash
cat /etc/os-release
```

Or:

```bash
lsb_release -a
```

These commands display the installed distribution and release information. The installed version may be older than the latest available release.

---

## Q2. What is the current Red Hat Enterprise Linux version? How do you verify it?

---

- **RHEL 10.3** — released on 10 November 2026. This is the latest minor release in the RHEL 10 stream.
- **RHEL 9.9** — released on 10 November 2026. This is the latest minor release in the RHEL 9 stream.

RHEL 9 and RHEL 10 are separate major-version streams. An organization may continue using RHEL 9 because of application, driver, hardware or compatibility requirements even when a newer major-version stream is available.

### Verify the installed RHEL version

```bash
cat /etc/redhat-release
```

You can also query the installed release package:

```bash
rpm -q redhat-release
```

Check the running kernel version separately:

```bash
uname -r
```

**Important:** `uname -r` displays the running kernel release. It does not, by itself, identify the complete RHEL product release.

---

## Q3. Explain ESXi 7.0, ESXi 8.0 and newer vSphere versions. How do you check the installed version?

VMware ESXi is a Type 1 hypervisor used to run virtual machines directly on physical server hardware. ESXi 7.0, 8.0 and 9.x are successive generations of the platform. The exact update and build installed on a host matter for compatibility and support.

### ESXi 7.0

- Earlier enterprise hypervisor generation.
- ESXi 7.0 initial release supported virtual machine hardware version 17; later supported 7.0 updates introduced version 19.
- General Support for vSphere ESXi/vCenter 7.0 ended on **2 October 2025**.

### ESXi 8.0

- Successor generation to ESXi 7.0, with newer hardware support and virtualization capabilities.
- ESXi 8.0 introduced virtual machine hardware version 20; version 21 is supported from ESXi 8.0 Update 2.
- Introduced the vSphere Distributed Services Engine for supported Data Processing Unit (DPU) offload.

### Newer vSphere 9.x generation

- vSphere 9.0 followed the 8.0 generation.
- vSphere 9.1 became generally available in May 2026.
- VMware Cloud Foundation 9.1.2 became generally available on 24 November 2026; Broadcom's release material includes the ESX 9.1.2 release.
- The 9.1.2 release line has subsequent patch/build updates. Always verify the exact ESXi build and matching vCenter version from Broadcom's release notes and product lifecycle information rather than relying only on the major version.

### Virtual machine hardware compatibility examples

| ESXi generation/update | Virtual machine hardware version |
|---|---:|
| ESXi 7.0 initial release | 17 |
| ESXi 7.0 U2 | 19 |
| ESXi 8.0 | 20 |
| ESXi 8.0 U2 | 21 |
| ESXi 9.0 | 22 |

A VM configured with a newer virtual hardware version may not run on an older ESXi host. Check compatibility before migrating or upgrading hosts and VMs.

### Check the installed ESXi version

From the ESXi Shell or an SSH session to the host:

```bash
vmware -v
```

This displays the ESXi version and build information.

You can also open the ESXi Host Client or vSphere Client, select the host and check its **Summary** information for the installed version and build.

---

## Q4. What are Platform-Specific Firmware Versions? How do you verify them?

Firmware versions are specific to the server model and its individual hardware components. There is **no single firmware version for the entire server**.

Examples include:

| Component | Firmware information |
|---|---|
| Motherboard | BIOS/UEFI version |
| BMC | iDRAC, iLO or other BMC firmware version |
| CPLD | CPLD firmware version |
| RAID Controller | RAID controller firmware version |
| HBA | HBA firmware version |
| NIC | Network adapter firmware version |
| NVMe SSD | NVMe firmware revision |
| SAS/SATA Drive | Drive firmware revision |
| Backplane / Expander | Platform-specific firmware, where applicable |

### Useful verification commands

**BIOS information:**

```bash
dmidecode -t bios
```

**BMC information:**

```bash
ipmitool mc info
```

**NVMe SSD controller information and firmware revision:**

```bash
nvme id-ctrl /dev/nvme0
```

Check the `fr` field in the Identify Controller output. The exact command spelling can differ between `nvme-cli` versions.

**SAS/SATA drive information, where supported:**

```bash
smartctl -i /dev/sdX
```

**NIC driver and firmware information:**

```bash
ethtool -i eth0
```

For RAID controllers, HBAs, CPLDs and platform-specific components, use the supported vendor management interface or component utility and confirm the reported component identity before using the version information.

### Before performing a firmware update, verify

1. Server model and component model.
2. Current firmware revision and intended target revision.
3. Hardware, operating-system and driver compatibility.
4. Manufacturer release notes and compatibility matrix.
5. Required update order and dependencies.
6. Required reset or reboot behavior.
7. Recovery or rollback procedure.

A firmware image suitable for one server generation or component revision may not be suitable for another. Always use the manufacturer's compatibility information and approved update procedure.

---

# END OF GIT AND VERSION AWARENESS PREPARATION
