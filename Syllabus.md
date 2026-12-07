Subject 1 — Testing


1. Testing Fundamentals
	- Meaning and importance of software testing.
	- Manual Testing and Automation Testing.
	- Advantages and disadvantages of both.
	- How testing is performed.
	- White Box, Black Box and Grey Box Testing.
2. SDLC and STLC
	- SDLC — all seven stages.
	- STLC — all six stages.
	- Responsibilities of a tester in each stage.
3. Build and Testing Workflow
	- What is a Build?
	- DUT vs SUT.
	- How developers release builds.
	- How testers receive and install builds.
	- Test execution workflow.
	- PASS and FAIL results.
	- Test failure investigation: Script Issue, Setup Issue and Product Issue.
4. Test Case Design and Documentation
	- Test Scenario vs Test Case.
	- How to prepare test cases using FVD/PVD.
	- Test case fields.
	- Positive and Negative Testing.
	- Test Plan and Master Test Suite.
	- Test Suite and Test Cycle.
	- Release Test Cycle.
	- Test Case Execution and Reporting.
5. Test Case Writing Techniques
	- Equivalence Partitioning.
	- Boundary Value Analysis.
	- Error Guessing.
	- Practical test-case writing exercises.
6. Functional Testing
	- DVT — Design Verification Testing.
	- FVT — Functional Verification Testing.
	- Unit Testing.
	- Integration Testing.
	- System Testing.
	- Regression Testing.
	- Retesting.
	- Smoke Testing.
	- Sanity Testing.
	- Compatibility Testing.
	- Adhoc Testing.
	- Acceptance Testing.
	- Alpha Testing.
	- Beta Testing.
7. Non-Functional Testing
	- Performance Testing.
	- Load Testing.
	- Stress Testing.
	- Security Testing.
	- Scalability Testing.
8. Bug Life Cycle and Defect Management
	- Bug Life Cycle.
	- Bug states: New, Open, In Progress, Fixed, Closed and Reopened.
	- Bug resolutions: Duplicate, Invalid, Won't Fix, Deferred and Cannot Reproduce.
	- How to report a bug.
	- Bug-tracking tools mentioned in your notes.
	- Priority vs Severity.
	- Bug-report fields and log attachments.
9. RTM
	- Requirement Traceability Matrix.
	- Mapping requirements to test cases.
	- Requirement coverage and execution status.
10. Entry and Exit Criteria
	- Entry Criteria.
	- Exit Criteria.
	- Build readiness.
	- Defect status and testing completion.
11. Software Development Models
	- Waterfall Model.
	- V-Model.
	- Agile Model.
	- Differences between Waterfall and Agile.
12. Agile and Scrum
	- Scrum.
	- Scrum Master.
	- Sprint and Sprint Planning.
	- Epic.
	- User Story.
	- Subtask.
	- Story Points.
	- Product Backlog and Sprint Backlog.
	- Daily Scrum.
	- Sprint Review.
	- Retrospective.

---------------------------
Subject 2 — Linux and Networking
1. Linux Fundamentals
	- What is Linux?
	- Linux architecture and operating system layers.
	- Types of operating systems: Single-user vs Multi-user.
	- Linux vs Windows.
	- Desktop OS vs Server OS.
2. Linux OS Installation
	- Installation using bootable USB.
	- Installation using BMC virtual media.
	- Network/PXE installation.
	- SAN boot.
	- Linux installation in VirtualBox/VMware.
3. Linux Booting Process
	- BIOS vs UEFI.
	- POST.
	- MBR and GPT.
	- GRUB bootloader.
	- Kernel initialization.
	- Init process.
	- Run-level selection.
	- System startup and login prompt.
4. Filesystem Hierarchy
	- Root directory /.
	- /root, /home, /etc, /boot.
	- /bin, /sbin, /usr, /var.
	- /dev, /proc, /sys, /tmp.
	- Important Linux configuration and log directories.
5. File and Directory Management
	- Creating, deleting and renaming files.
	- Creating and removing directories.
	- Copying and moving files.
	- touch, cat, cp, mv, rm, mkdir, cd, ls.
	- vi editor.
	- Input/output redirection.
	- grep and find.
6. File Permissions and User Management
	- Read, Write and Execute permissions.
	- Owner, Group and Others.
	- chmod, chown.
	- Root user vs normal user.
	- Creating and deleting users.
	- Switching users.
	- File ownership and inode basics.
7. Soft Link vs Hard Link
	- Symbolic link.
	- Hard link.
	- Creation commands.
	- Differences in inode, deletion and file access.
8. Disk and Partition Management
	- Physical disk and partitions.
	- MBR vs GPT.
	- Primary and Extended partitions.
	- Partition creation and deletion using fdisk.
	- lsblk.
	- Disk identification.
9. Filesystem Management
	- What is a filesystem?
	- ext3, ext4, XFS, NTFS, FAT32 and VMFS mentioned in the notes.
	- Creating filesystems using mkfs.
	- Mounting and unmounting.
	- Local and remote mounting.
	- Disk space management.
	- df vs du.
10. Process and Memory Management
	- What is a process?
	- Foreground and background processes.
	- ps, ps -ef, top.
	- kill, kill -9, pkill.
	- PID and PPID.
	- CPU and memory utilisation.
	- RAM and Swap memory.
	- free command.
	- Process priority and nice.
11. Service and Run-Level Management
	- What are Linux services?
	- Starting, stopping and restarting services.
	- service and systemctl.
	- Checking service status.
	- Enabling and disabling services.
	- Different run levels.
	- System startup targets.
12. Package Management
	- RPM.
	- YUM.
	- APT.
	- Installing, removing and updating packages.
	- Checking installed packages.
	- Downloading packages.
13. Logs and Troubleshooting
	- /var/log/messages.
	- /var/log/secure.
	- /var/log/boot.log.
	- /var/log/dmesg.
	- dmesg command.
	- System logs and crash logs.
	- Understanding logs during boot and hardware failures.
14. Hardware and Kernel Management
	- dmidecode.
	- lspci.
	- lsblk.
	- lsscsi.
	- lsmod.
	- Kernel modules.
	- insmod vs modprobe.
	- Hardware and device information.
15. Networking Fundamentals
	- IP address.
	- MAC address.
	- IPv4 vs IPv6.
	- Static IP vs Dynamic IP.
	- IP address classes.
	- Subnet mask.
	- Default gateway.
	- DNS.
	- DHCP.
	- Port numbers.
	- DHCP working process.
16. Network Configuration and Troubleshooting
	- Assigning/changing IP addresses.
	- Network interface configuration.
	- Checking connectivity.
	- ping.
	- traceroute.
	- nslookup.
	- SSH and Telnet.
	- PuTTY and remote access.
	- Network troubleshooting approach.
17. Additional Linux Commands
	- tar and zip.
	- wget.
	- uptime.
	- date.
	- uname.
	- hostname.
	- crontab.
	- Basic command help and manual pages.
	
----------------------------------
Subject 3 — Servers

1. Server Fundamentals
	- What is a physical server?
	- Server vs Desktop.
	- Different types of servers: Rack, Tower and Blade.
	- Server form factors and Rack Units (U).
	- JBOD and Storage Array.
	- Bare-metal server.
2. Physical Server Components and Architecture
	- Server motherboard and architecture.
	- CPU, RAM, Storage and PSU.
	- Drive bays and Backplane.
	- PCI slots and external ports.
	- Server component layout and connectivity.
3. CPU Architecture
	- What is a CPU?
	- ALU, Control Unit and Registers.
	- CPU Core vs Thread.
	- CPU Socket.
	- Single Socket vs Multi-Socket architecture.
	- Communication between multiple CPUs.
	- CPU vs GPU.
	- Microprocessor vs Microcontroller.
4. Memory Architecture
	- RAM vs ROM.
	- DRAM vs SRAM.
	- Cache Memory — L1, L2 and L3.
	- DDR3 vs DDR4 vs DDR5.
	- DIMM and server memory.
	- Memory population basics.
5. Power Supply and Server Storage Components
	- PSU and its role.
	- AC vs DC.
	- Backplane and its role.
	- Drive slots and storage connectivity.
	- JBOD and storage enclosure concepts.
6. PCI and PCIe Architecture
	- PCI fundamentals.
	- PCI vs PCI-X vs PCIe.
	- PCIe generations and their speed differences.
	- PCIe lanes — x1, x4, x8 and x16.
	- PCIe bandwidth.
	- CPU and PCIe connectivity.
7. Firmware Fundamentals
	- What is firmware?
	- Firmware vs Software.
	- Firmware vs Device Drivers.
	- Firmware stored in hardware components.
	- Firmware upgrade and its impact.
	- Component-specific firmware behaviour.
8. BIOS and UEFI
	- What is BIOS?
	- Role of BIOS in servers.
	- BIOS vs UEFI.
	- BIOS and motherboard connectivity.
	- CMOS and CMOS battery.
	- Power-on and POST process.
	- POST error codes.
	- BIOS configuration and available operations.
	- Boot configuration.
9. BMC — Baseboard Management Controller
	- What is BMC?
	- BMC architecture and role.
	- BMC and CPU communication.
	- Remote server management.
	- BMC interfaces.
	- Different vendor BMC names.
10. IPMI — Intelligent Platform Management Interface
	- What is IPMI?
	- IPMI architecture and functionality.
	- In-band vs Out-of-band management.
	- IPMI tools and commands.
	- Checking chassis status.
	- Power control and power cycling.
	- Sensor information and system event logs.
	- BMC reset and LAN configuration.
11. Redfish Management
	- What is Redfish?
	- Redfish RESTful API architecture.
	- Redfish vs IPMI fundamentals.
	- HTTP methods: GET, POST, PUT, PATCH and DELETE.
	- JSON-based communication.
	- Using CURL and Postman.
	- Redfish system information and power operations.
	- Redfish BIOS settings and storage information.
12. CPLD — Complex Programmable Logic Device
	- What is CPLD?
	- CPLD role in the server motherboard.
	- CPLD and sensor management.
	- CPLD firmware.
	- Impact of CPLD firmware updates.
	- Different server component reset behaviour.
-----------------------------------
Subject 4 — Virtualization

1. Virtualization Fundamentals
	- What is Virtualization?
	- Why do we use Virtualization?
	- Advantages and disadvantages.
	- Physical Server vs Virtual Machine.
	- Bare-metal server.
2. Hypervisor
	- What is a Hypervisor?
	- Type 1 Hypervisor.
	- Type 2 Hypervisor.
	- Type 1 vs Type 2.
	- VMware ESXi and other virtualization platforms mentioned in your notes.
3. VMware ESXi and Virtual Machines
	- What is VMware ESXi?
	- ESXi architecture.
	- What is a Virtual Machine?
	- Physical resources shared by VMs.
	- Virtual Machine components:
	  - Guest OS.
	  - Virtual CPU.
	  - Virtual Memory.
	  - Virtual Storage.
	  - Virtual Switch.
	  - Virtual NIC.
	- Creating a VM and installing Guest OS.
4. Datastore and VM Files
	- What is a Datastore?
	- VMFS.
	- Local and shared datastores.
	- Datastore storage structure.
	- Virtual Machine files:
	  - .vmx
	  - .vmdk
	  - .vmsd
	  - .vmem
	  - .vmsn
	  - VM log files.
	- ESXi datastore management.
5. Virtual Networking
	- What is a Virtual Switch?
	- Standard vSwitch.
	- Distributed vSwitch.
	- Standard vs Distributed vSwitch.
	- Port Groups.
	- VM network connectivity.
6. VM Migration
	- What is VM Migration?
	- Hot Migration vs Cold Migration.
	- vMotion.
	- Requirements for vMotion.
	- Storage vMotion.
	- Requirements for Storage vMotion.
	- vMotion vs Storage vMotion.
7. vCenter and Clusters
	- What is vCenter?
	- Managing multiple ESXi hosts.
	- What is a Cluster?
	- Why do we create clusters?
	- ESXi host resources in a cluster.
8. High Availability (HA)
	- What is VMware HA?
	- How HA works.
	- HA Agents and FDM.
	- Heartbeat mechanism.
	- VM restart after ESXi host failure.
	- HA requirements.
	- Enabling HA on a cluster.
9. Fault Tolerance (FT) and DRS
	- What is Fault Tolerance?
	- How FT works.
	- Primary VM and Secondary VM.
	- FT vs HA.
	- FT requirements.
	- What is DRS?
	- How DRS works.
	- Automatic VM migration and resource balancing.
	- DRS requirements.
10. Snapshots, Clones and Templates
	- What is a Snapshot?
	- Snapshot creation, revert and deletion.
	- Snapshot vs Backup.
	- What is a Clone?
	- Hot Clone vs Cold Clone.
	- Snapshot vs Clone.
	- What is a VM Template?
	- Template creation and VM deployment using templates.
------------------------------------------
Subject 5 — Storage

1. Storage Fundamentals
	- What is Storage?
	- Primary vs Secondary Storage.
	- Local vs Remote Storage.
	- Types of Storage Devices: HDD, SSD, JBOD and Storage Array.
	- HDD Architecture and Components.
	- How HDD stores and reads data.
	- Sectors, Blocks and Block Size.
	- SSD Architecture and Components.
	- DRAM Cache, SSD Controller and NAND Flash.
	- HDD vs SSD.
	- SSD Form Factors and NAND Types: SLC, MLC, TLC and QLC.
2. RAID Fundamentals and RAID Levels
	- What is RAID and why do we use RAID?
	- Striping, Mirroring and Parity.
	- XOR Parity Calculation.
	- Dedicated Parity vs Distributed Parity.
	- RAID 0, RAID 1, RAID 3, RAID 4, RAID 5 and RAID 6.
	- Nested RAID: RAID 10, RAID 01, RAID 50 and RAID 60.
	- RAID Performance and Fault Tolerance.
	- RAID Usable Capacity Calculation.
	- RAID 10 vs RAID 01.
	- RAID 5 vs RAID 6.
3. RAID Management and Advanced Features
	- RAID Group and Logical Drive.
	- RAID Initialization.
	- Online and Offline RAID States.
	- RAID Degraded State.
	- Drive Failure and Fault Tolerance.
	- RAID Rebuild and Reconstruction.
	- Copyback.
	- Hot Spare: Local vs Global.
	- Online RAID Capacity Expansion (ORCE).
	- Online RAID Level Migration (ORLM).
	- Consistency Check.
	- Patrol Read.
	- ECC and Parity Error Detection.
	- Hardware RAID vs Software RAID.
	- RAID Management using mdadm and storcli.
	- RAID Controller vs HBA.
4. Storage Performance and Benchmarking
	- What is Storage Performance Testing?
	- IOPS.
	- Throughput.
	- Latency.
	- Block Size.
	- Queue Depth.
	- Sequential Read and Write.
	- Random Read and Write.
	- Read/Write Workload Ratios.
	- Factors affecting Storage Performance.
	- Performance Testing using Iometer.
	- Performance Testing using FIO.
	- Benchmarking and Result Analysis.
	- Performance Impact of RAID Degradation.
	- Performance Comparison of HDD, SSD, SATA, SAS and NVMe.
5. Storage Interfaces and Protocols
	- What is a Storage Protocol?
	- ATA and PATA.
	- SATA Architecture.
	- SATA Commands and FIS.
	- SATA Layers.
	- SAS Architecture.
	- SAS Expanders: Edge and Fan-out.
	- SAS PHYs and Ports.
	- Narrow Port vs Wide Port.
	- SAS WWN.
	- SAS Architecture Layers and Primitives.
	- SATA vs SAS.
	- SCSI Architecture.
	- SCSI Command Descriptor Block (CDB).
	- SCSI Read, Write and Other Commands.
	- SCSI Device Management.
	- SCSI vs SATA vs SAS.
6. NVMe Architecture and Protocol
	- What is NVMe?
	- Why NVMe was introduced.
	- PCIe-based NVMe Connectivity.
	- NVMe Controller Architecture.
	- NVMe Queues.
	- Submission Queue (SQ).
	- Completion Queue (CQ).
	- Admin Submission Queue and Admin Completion Queue.
	- I/O Submission Queue and I/O Completion Queue.
	- Queue Depth.
	- Doorbell Mechanism.
	- Interrupts.
	- NVMe Admin Commands.
	- NVMe I/O Commands.
	- NVMe Command Structure.
	- Namespace.
	- Namespace Creation, Attachment and Detachment.
	- NVMe CLI Commands.
	- NVMe Firmware Update.
	- NVMe vs SATA and SAS.
7. SSD Internals and NAND Flash Management
	- NAND Flash Architecture.
	- NAND Cells, Pages, Blocks and Dies.
	- NAND Read, Write and Erase Operations.
	- Flash Translation Layer (FTL).
	- Logical Block Address (LBA).
	- Physical Block Address (PBA).
	- Wear Leveling.
	- Garbage Collection.
	- Write Amplification.
	- Over-Provisioning.
	- TRIM and UNMAP.
	- Error Correction Code (ECC).
	- Correctable and Uncorrectable Errors.
	- SMART Health Monitoring.
	- SSD Endurance.
	- Program/Erase (P/E) Cycles.
	- TBW and DWPD.
	- MTTF.
	- Power Loss Protection (PLP).
	- Sudden Power-Off Recovery (SPOR).
8. Storage Topologies and Architecture
	- DAS — Direct Attached Storage.
	- SAN — Storage Area Network.
	- NAS — Network Attached Storage.
	- Block-Level Storage vs File-Level Storage.
	- DAS vs SAN vs NAS.
	- NFS and CIFS.
	- JBOD Architecture.
	- Storage Enclosure.
	- Storage Array Architecture.
	- Storage Array Components:
	  - Controllers and Nodes.
	  - I/O Modules.
	  - Drives.
	  - Backplane.
	  - Expanders.
	  - Power Supplies.
	  - Network Interfaces.
	- HBA and Storage Connectivity.
	- Storage Array Features.
	- Active-Active vs Active-Passive Architecture.
	- High Availability.
9. iSCSI and Fibre Channel
	- What is iSCSI?
	- iSCSI Architecture.
	- iSCSI Initiator and Target.
	- IQN — iSCSI Qualified Name.
	- iSCSI Discovery Process.
	- iSCSI Session Establishment.
	- iSCSI Volume Mapping.
	- iSCSI Commands in Linux.
	- Fibre Channel (FC) Architecture.
	- FC HBA and Switch Connectivity.
	- FC Layers.
	- FC Ports: N-Port, F-Port, E-Port and other ports covered in your notes.
	- WWN and WWPN.
	- Fibre Channel Topology.
	- Zoning.
	- Soft Zoning vs Hard Zoning.
	- FCoE.
	- NVMe over Fabrics (NVMe-oF).
	- RDMA Basics.
10. Storage Provisioning and Data Services
	- Storage Pools and RAID Groups.
	- Volume Creation.
	- LUN — Logical Unit Number.
	- LUN Creation and Mapping.
	- LUN Masking.
	- Host Groups.
	- Host-to-Storage Connectivity.
	- WWN-Based LUN Mapping.
	- Multipathing.
	- Path Failover and Failback.
	- Snapshots.
	- Replication.
	- Synchronous vs Asynchronous Replication.
	- Remote Copy.
	- Deduplication.
	- Compression.
	- Thin Provisioning vs Thick Provisioning.
	- Storage Scalability.
11. Storage Validation and Troubleshooting
	- HDD and SSD Detection Validation.
	- BIOS/UEFI Drive Detection.
	- Linux OS Drive Detection.
	- NVMe Drive Detection.
	- Drive Health Validation.
	- Read/Write Validation.
	- RAID Compatibility Validation.
	- RAID Degraded State Validation.
	- RAID Rebuild Validation.
	- LUN Mapping Validation.
	- LUN Discovery Troubleshooting.
	- SAN Zoning Troubleshooting.
	- Multipath Validation.
	- Snapshot Validation.
	- Storage Performance Validation.
	- Firmware Update and Verification.
	- Firmware Update Failure Recovery.
	- Storage Logs and Error Investigation.
	- Practical Storage Test Scenarios.
	
--------------------------------------------
