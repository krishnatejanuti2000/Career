##Virtualization 

### **Q1. What is Virtualization? Explain its purpose, benefits and limitations.**

**Answer:**

Virtualization is a technology that allows us to create and run multiple Virtual Machines on a single physical server using a software layer called a Hypervisor.

Each virtual machine works like an independent computer with its own Guest Operating System, virtual CPU, memory, storage and network interface. However, all the VMs share the resources of the underlying physical server.

The main purpose of virtualization is to utilize physical hardware resources efficiently

The major benefits are better resource utilization, reduced hardware and operational costs, easy VM creation and management, reduced power comsumption

However, virtualization has some limitations. Multiple VMs may compete for the same physical resources, which can cause performance degradation. Also, if a physical host fails, multiple VMs running on that host will become unavailable.

---

### **Q2. What is a Hypervisor? Explain Type 1 and Type 2 Hypervisors and their differences.**

**Answer:**

A Hypervisor is a virtualization layer that allows multiple Virtual Machines to run on a single physical server. It manages and allocates physical resources such as CPU, memory, storage and network connectivity to the virtual machines.

There are two types of Hypervisors: **Type 1 and Type 2.**

A **Type 1 Hypervisor**, also called a Bare-Metal Hypervisor, runs directly on the physical server hardware without requiring a separate host operating system. It is commonly used in enterprise data centers. Examples include VMware ESXi and Microsoft Hyper-V.

A **Type 2 Hypervisor**, also called a Hosted Hypervisor, runs as an application on top of an existing operating system. The host operating system manages the physical hardware. It is commonly used for desktop virtualization. Examples include VMware Workstation and Oracle VirtualBox.

The main difference is that a Type 1 Hypervisor runs directly on physical hardware, whereas a Type 2 Hypervisor runs on top of an existing host operating system.

---

### **Q3. What is VMware ESXi? Explain its Bare-Metal Architecture.**

**Answer:**

ESXi stands for (Elastic Sky X Integrated), it is a Type 1 Bare-Metal Hypervisor developed by VMware. It is installed directly on physical server hardware and allows multiple Virtual Machines to run on a single physical server.

The main responsibility of ESXi is to manage physical hardware resources such as CPU, memory, storage and network adapters. It allocates these physical resources to virtual machines, provides virtual hardware and manages VM execution and connectivity.

The basic ESXi architecture consists of three layers.

The first layer is **Physical Hardware**, which includes CPU, RAM, storage, network adapters and other server components.

The second layer is the **ESXi Hypervisor**, which runs directly on physical hardware. It manages the physical resources and allocates them to virtual machines.

The third layer is **Virtual Machines**. Each VM has its own virtual hardware, Guest Operating System and applications.

**VMware ESXi Bare-Metal Architecture:**

```plaintext
+--------------------------------+
|             VM 1               |
| Guest OS + Applications        |
| vCPU + vRAM + Virtual Disk     |
+--------------------------------+
|             VM 2               |
| Guest OS + Applications        |
| vCPU + vRAM + Virtual Disk     |
+--------------------------------+
|             VM 3               |
| Guest OS + Applications        |
| vCPU + vRAM + Virtual Disk     |
+--------------------------------+
|        ESXi Hypervisor         |
+--------------------------------+
|       Physical Hardware        |
| CPU | RAM | Storage | Network  |
+--------------------------------+
```

This architecture allows multiple independent virtual machines to share the resources of a single physical server.

---

### **Q4. What is a Virtual Machine? Explain its important components, including vCPU, vRAM, vNIC, VMDK and Guest OS.**

**Answer:**

A Virtual Machine (VM) is a software-based computer that runs on a physical server through a Hypervisor. It behaves like an independent computer and can run its own operating system and applications.

A virtual machine consists of several important components.

**vCPU (Virtual CPU)** represents the virtual processor resources allocated to the VM. The Hypervisor schedules the vCPU to execute on the available physical CPU resources.

**vRAM (Virtual RAM)** is the memory capacity allocated to the VM. The Hypervisor manages this memory using the physical memory available on the host server.

**VMDK (Virtual Machine Disk)** is a virtual disk file that provides storage to the VM. It is stored on an ESXi datastore and is presented to the Guest OS as a virtual disk.

**vNIC (Virtual Network Interface Card)** is a virtual network adapter assigned to the VM. It provides network connectivity to the Guest OS through a virtual switch.

**Guest OS (Guest Operating System)** is the operating system installed inside the VM. Examples include Windows Server, RHEL and Ubuntu.

For example, we can create a VM with 4 vCPUs, 8 GB vRAM and a 100 GB VMDK, assign a vNIC and install RHEL as its Guest OS. The VM then operates like an independent computer.

---

### **Q5. What is a Datastore? What is VMFS?**

**Answer:**

A Datastore is a logical storage location in VMware ESXi where virtual machine files are stored. These files include VM configuration files, virtual disks, snapshot files, log files and ISO images.

**VMFS stands for Virtual Machine File System.** It is a clustered file system developed by VMware to store and manage virtual machine files on supported block storage, such as SAN LUNs.

VMFS also allows multiple supported ESXi hosts to access the same shared datastore in a coordinated manner.

**In simple terms, a Datastore is the storage location, whereas VMFS is the file system used to manage files on that storage.**

---

### **Q6. What is a Virtual Switch? Explain Standard vSwitch and Distributed vSwitch.**

**Answer:**

A Virtual Switch (vSwitch) is a software-based network switch provided by the VMware ESXi hypervisor. It allows virtual machines to communicate with each other and connect to the external physical network.

A VM connects to a virtual switch through its virtual NIC, which is connected to a port group. When the VM needs to communicate with the external physical network, the virtual switch uses a physical NIC called an uplink.

**Basic VM Network Connectivity:**

```plaintext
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

There are two main types of virtual switches in VMware: **Standard vSwitch and Distributed vSwitch.**

A **Standard vSwitch (vSS)** is configured and managed separately on each ESXi host. Each host maintains its own virtual switch configuration. It is commonly used in smaller or simpler virtualization environments.

A **Distributed vSwitch (vDS)** is centrally managed through vCenter. It provides consistent network configuration across multiple participating ESXi hosts and helps maintain consistent networking when virtual machines migrate between hosts.

The main difference is that a Standard vSwitch is configured separately on each ESXi host, whereas a Distributed vSwitch is managed centrally through vCenter across multiple ESXi hosts.

---

### **Q7. What are the steps to create a VM and install a Guest OS in VMware ESXi?**

**Answer:**

The steps to create a Virtual Machine and install a Guest Operating System in VMware ESXi are:

1. Log in to the **ESXi Host vCenter**.
2. Select the required ESXi host.
3. Click on **Create/Register VM**.
4. Select **Create a new virtual machine**.
5. Enter the Virtual Machine name.
6. Select the compatible VM hardware version.
7. Select the Guest OS type and version.
8. Select the datastore where the VM files will be stored.
9. Configure the virtual hardware:
   - Number of vCPUs.
   - Memory (vRAM).
   - Virtual disk capacity.
   - Virtual NIC and network or port group.
10. Attach the Guest OS ISO image.
11. Power on the virtual machine.
12. Open the VM console.
13. Follow the operating system installation procedure.
14. Verify that the Guest OS boots successfully.
15. Finally, verify the VM's CPU, memory, storage and network configuration.

---

### **Q8. What is a VM Snapshot? How is it different from a Backup?**

**Answer:**

A VM Snapshot captures the state of a Virtual Machine at a particular point in time. It is mainly used to rollback the VM to its previous state if any problem occurs.

For example, before installing a software update, we can take a snapshot. If the update causes any issue, we can revert the VM to its earlier state. After creating a snapshot, any further disk changes are tracked using snapshot-related disk files.

A **Backup**, on the other hand, creates a separate recovery copy of the virtual machine data. It is mainly used to protect data and recover the VM in case of failures or data loss.

The main difference is that a Snapshot is generally used for short-term rollback and depends on the original VM and its snapshot files, whereas a Backup provides a separate recovery copy and can be stored on different storage.

**An important point to remember is that a Snapshot is not a replacement for a Backup.** If the datastore fails, the snapshots stored on that datastore may also be lost.

---

### **Q9. What is a VM Clone? What is a VM Template? Explain their differences and deployment.**

**Answer:**

A **VM Clone** is a copy of an existing Virtual Machine. It creates another VM with its own virtual hardware configuration and virtual disk data. Clones are commonly used for testing, development and creating duplicate environments.

For example, if we have an existing RHEL virtual machine, we can create a clone to use for testing without installing RHEL from the beginning.

A **VM Template** is a prepared and reusable base image of a virtual machine. It contains a Guest OS, standard configurations, required software and common settings. It is used to deploy multiple similar virtual machines and helps maintain consistency.

The main difference is that a **Clone creates a separate copy of an existing VM**, which can be powered on and used independently, whereas a **Template acts as a reusable base image** from which we can deploy multiple new virtual machines.

**Steps to deploy a VM from a Template:**

1. Log in to ESXI vCenter.
2. Locate the required VM Template.
3. Select **Deploy VM from Template**.
4. Enter the new VM name.
5. Select the destination ESXi host or cluster.
6. Select the datastore.
7. Configure the network and other deployment settings.
8. Complete the deployment.
9. Power on the newly deployed VM.
10. Verify that the Guest OS boots successfully and network connectivity is working.

**For example**, an organization can prepare a RHEL template with standard configurations. Whenever a new RHEL virtual machine is required, the administrator can deploy a new VM from that template instead of installing and configuring everything from the beginning.

---

### **Q10. What are vMotion, Storage vMotion and XvMotion? Explain their differences, hot/cold migration and important prerequisites.**

**Answer:**

VM Migration is the process of moving a Virtual Machine from one ESXi host or datastore to another. It is commonly used for hardware maintenance, load balancing, resource optimization and planned maintenance.

There are three important types of VM migration: **vMotion, Storage vMotion and XvMotion.**

**vMotion** is a VMware technology used to migrate a powered-on Virtual Machine from one ESXi host to another. During migration, the VM's memory and execution state are transferred to the destination host, while the VM continues running with minimal interruption. In traditional vMotion, the VM files remain on shared storage accessible to both hosts.

**Storage vMotion** is used to migrate the VM's storage files, such as virtual disks and configuration files, from one datastore to another while the VM remains powered on. The VM continues running on the same ESXi host.

**XvMotion** combines vMotion and Storage vMotion. It allows us to migrate a powered-on VM to another ESXi host and another datastore in the same operation.

The main difference is that **vMotion moves the VM between ESXi hosts, Storage vMotion moves the VM files between datastores, whereas XvMotion moves both the VM and its storage together.**

**Hot and Cold Migration:**

**Hot Migration** means migrating a VM while it is powered on. The VM continues running during the migration with minimal service interruption. vMotion and Storage vMotion are examples of hot migration.

**Cold Migration** means migrating a VM after powering it off. The VM remains unavailable during the migration and is powered on after the migration is completed.


**Important Prerequisites for Migration:**

1. Host Compatibility and Resources: Source and destination ESXi hosts must be compatible, and the destination host must have sufficient CPU and memory resources.

2. Network Connectivity: The required vMotion network connectivity must be configured between hosts, and the VM's network or port group must be available on the destination host.

3. Storage Requirements:
- vMotion: Shared storage must be accessible to both ESXi hosts in a traditional shared-storage migration.
- Storage vMotion: Source and destination datastores must be accessible, and the destination datastore must have sufficient free space.
- XvMotion: The destination host and datastore must support the combined migration and have sufficient resources and capacity.

For example, suppose a VM is running on ESXi Host 1 using Datastore 1. We can use vMotion to move it to ESXi Host 2 while keeping its storage on Datastore 1. We can use Storage vMotion to move its files to Datastore 2 while keeping it on Host 1. Using XvMotion, we can move it to both ESXi Host 2 and Datastore 2 in the same operation.

---


