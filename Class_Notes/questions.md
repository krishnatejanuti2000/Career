## DECEMBER 29, 2026 – JANUARY 1, 2027

# TUESDAY — DECEMBER 29

## 1. STORAGE

### Revision — Previously Learned

**Priority 1**

1. Q1 — What is Storage? Explain Primary Storage, Secondary Storage, Local Storage and Remote Storage.
2. Q2 — What is RAID? Why do we use RAID?
3. Q3 — Explain RAID 0, RAID 1, RAID 5 and RAID 6. What are their main characteristics?
4. Q4 — How do you calculate RAID usable capacity?
5. Q5 — Explain Striping, Mirroring, Parity and XOR parity.

### New Learning

**Priority 1**

6. Q20 — What is the difference between DAS, SAN and NAS?
7. Q21 — What is the difference between Block-Level and File-Level Storage?
8. Q22 — What is the difference between SATA and SAS?

## 2. SERVERS

**Priority 1**

1. Q1 — What is a Server? How is it different from a Desktop Computer? Explain Rack, Tower and Blade Servers.
2. Q2 — Explain the Architecture and Major Physical Components of an Enterprise Server.

## 3. NETWORKING

### Fundamentals

1. What is a Network?
2. What is an IP Address?
3. What is a MAC Address?
4. What is the difference between an IP Address and a MAC Address?


## 4. LINUX

**Priority 1**

1. Q1 — What is Linux? Explain Linux as an Operating System and its role in a Server Environment.
2. Q2 — Explain common Linux File and Directory Operations.

## 5. PYTEST

### Pytest Fundamentals

1. Q1 — What is pytest? Why would you use it for storage-device validation?
2. Q2 — How does pytest identify test files and test functions?


---

# WEDNESDAY — DECEMBER 30

## 1. STORAGE

### Revision — Previously Learned

**Priority 1**

1. Q6 — What is the difference between RAID 10 and RAID 01?
2. Q7 — What is the difference between RAID 5 and RAID 6?
3. Q8 — What is the difference between a RAID Controller and an HBA?
4. Q9 — What is the difference between Hardware RAID and Software RAID?
5. Q10 — How do you create and manage RAID? How do you identify RAID group membership?
6. Q11 — What is a Hot Spare? Explain its types and how it works during a drive failure.

**Priority 2**

7. Q1 — Explain RAID 3 and RAID 4.
8. Q2 — Explain RAID 50 and RAID 60.
9. Q3 — What is RAID Initialization? Explain Rebuild and Copyback.
10. Q4 — What are ORCE and ORLM?
11. Q5 — What is a RAID Consistency Check?

### New Learning

**Priority 1**

12. Q23 — What is the difference between Fibre Channel and iSCSI?
13. Q24 — What is a LUN? How is it mapped to a host?
14. Q25 — What is Multipathing? Explain its importance in enterprise storage.

**Priority 2**

15. Q7 — What are SAS Expanders? Explain Edge and Fan-out Expanders.
16. Q8 — What are SAS PHYs and Ports? Explain Narrow and Wide Ports.
17. Q9 — What is SAS WWN?

**Priority 3**

18. Q1 — Explain detailed SATA Architecture, ATA fundamentals, Protocol Layers and FIS types.
19. Q2 — Explain SAS Architecture Layers and SAS Primitives.
20. Q3 — Explain Fibre Channel Layers in detail.

## 2. SERVERS

**Priority 1**

1. Q5 — What is BIOS? What is the difference between BIOS and UEFI?
2. Q6 — What is POST? Explain its role during server startup.
3. Q7 — What is a BMC? Explain its responsibilities and how it differs from BIOS/UEFI.

## 3. LINUX

**Priority 1**

1. Q3 — Explain the Linux Filesystem Hierarchy and important directories.
2. Q4 — What are Linux File Permissions? Explain Read, Write, Execute, chmod and chown.
3. Q5 — What is Process Management in Linux?
4. Q6 — Explain the Linux Booting Process.

**Priority 2**

5. Q3 — What is the difference between Static and Dynamic IP Configuration? How do you configure a Static IP using nmcli?
   - Include DHCP, static IP and dynamic IP.
6. Q7 — What are Linux Run Levels and Systemd Targets?
7. Q8 — Which Linux Logs are important for Troubleshooting?
8. Q11 — What are the steps to install a Linux Operating System?
   - Include bootable USB installation using Rufus.

## 4. PYTEST

### Pytest Fundamentals

1. Q3 — What is an assertion in pytest? How do you validate expected and actual results?
2. Q4 — What is a pytest fixture? Why do we use fixtures?
3. Q5 — How do you create and use a pytest fixture to initialize an NVMe drive object?
4. Q6 — What are the different fixture scopes in pytest?
5. Q7 — How do setup and teardown work in pytest? Explain using yield in a fixture.
6. Q8 — What is parameterization in pytest? How would you test NVMe, SAS and SATA devices using @pytest.mark.parametrize?

### Additional Pytest Questions

7. Q1 — What is conftest.py? Why is it useful in a larger test automation framework?
8. Q2 — What is an autouse fixture? When would you use it?


---

# THURSDAY — DECEMBER 31

## 1. STORAGE

### Revision — Previously Learned

**Priority 1**

1. Q12 — What is the difference between HDD and SSD?
2. Q13 — Explain SSD Architecture and the role of the SSD Controller, NAND Flash and DRAM.
3. Q14 — What is NVMe? Why was it introduced?
4. Q15 — Explain NVMe Architecture and Working.
5. Q16 — Explain NVMe Submission Queues, Completion Queues and Doorbell Registers.

**Priority 2**

6. Q6 — What is Patrol Read?
7. Q12 — What is NVMe Namespace Management?
8. Q13 — Explain NAND Cells, Pages, Blocks and Dies. What are SLC, MLC, TLC and QLC?
9. Q14 — What is FTL (Flash Translation Layer)?
10. Q15 — What is Wear Leveling?
11. Q16 — What is Garbage Collection?

### New Learning

**Priority 2**

12. Q10 — Explain SCSI Architecture, SCSI Command Descriptor Block (CDB) and important SCSI Commands.
13. Q11 — Explain PCIe Architecture, Lanes, Switches and PCIe Device Enumeration.
14. Q25 — Explain iSCSI Discovery and Session Establishment.
15. Q26 — Explain Fibre Channel Architecture and its important port types, WWN and WWPN.
16. Q27 — What is SAN Zoning? Explain Soft and Hard Zoning.
17. Q28 — What is LUN Masking? What is a Host Group?
18. Q29 — What is a Storage Snapshot?
19. Q30 — What is the difference between Synchronous and Asynchronous Replication?

**Priority 3**

20. Q4 — What is FCoE (Fibre Channel over Ethernet)?

## 2. SERVERS

**Priority 1**

1. Q8 — What is a Backplane? Explain Drive Bays and Server Storage Connectivity.
2. Q10 — What is Firmware? Explain the difference between Firmware, Software and Device Drivers.
3. Q11 — What is CPLD? Explain its role in server hardware.

**Priority 2**

4. Q2 — What is IPMI? Explain its role in BMC-based management.

## 3. LINUX

**Priority 1**

1. Q7 — How do you identify disks and manage partitions in Linux?
   - Include MBR vs GPT, disk identification and partition management.
2. Q8 — What is a Linux Filesystem? Explain Filesystem Creation, Mounting and /etc/fstab.

**Priority 2**

3. Q1 — How do you manage Users and Groups in Linux?
4. Q2 — Explain Linux Networking Fundamentals, including IP Address, MAC Address, Subnet Mask and Gateway.
   - Cover Subnet Mask and Default Gateway.
   - Recall IP Address and MAC Address from December 29.
5. Q5 — How do you install and manage packages using RPM, DNF, APT and dpkg?
6. Q6 — What is Service Management in Linux? Explain systemctl.

**Priority 3**

7. Q1 — What is the difference between a Soft Link and a Hard Link?

## 4. PYTEST

### Pytest Fundamentals

1. Q9 — How do you test exceptions in pytest using pytest.raises()?
2. Q10 — How do you integrate Python classes and objects into pytest test automation?
3. Q11 — How do you ensure test cases execute independently without sharing unwanted object or device state?
4. Q12 — How do you capture and validate application or storage-device logs using pytest?

### Additional Pytest Questions

5. Q3 — What are pytest markers? Explain skip, skipif and xfail.
6. Q4 — How can one fixture depend on another fixture?
7. Q5 — What are commonly used pytest command-line options such as -v, -s, -k and -m?
8. Q6 — How would you mock or replace hardware-dependent operations when testing storage validation logic without accessing a physical SSD?


---

# FRIDAY — JANUARY 1

## 1. STORAGE

### Revision — Previously Learned

**Priority 1**

1. Q17 — What is the difference between an NVMe Controller and a Namespace?
2. Q18 — What are NVMe Admin Commands and I/O Commands? Explain their differences.
3. Q19 — How do you identify NVMe drives, check their firmware and perform a firmware update?

**Priority 2**

4. Q17 — What is Write Amplification?
5. Q18 — What is Over-Provisioning?
6. Q19 — What are TRIM and UNMAP?
7. Q20 — What is ECC? Explain Correctable and Uncorrectable Errors.
8. Q21 — What is SMART? How do you check SSD Health?
9. Q22 — What is SSD Endurance? Explain P/E Cycles.
10. Q23 — What are TBW and DWPD?
11. Q24 — What are PLP and SPOR?
12. Q31 — What is the difference between Thin and Thick Provisioning?

### New Learning

**Priority 3**

13. Q5 — What is NVMe over Fabrics (NVMe-oF)? What is RDMA?
14. Q6 — Explain Storage Array Architecture, including controllers, enclosures, JBOD and expanders.
15. Q7 — What is the difference between Active-Active and Active-Passive Architecture?
16. Q8 — What is a Storage Pool? Explain Storage Pool Management.
17. Q9 — What are Deduplication and Compression?
18. Q10 — What is Remote Copy?

## 2. SERVERS

**Priority 2**

1. Q3 — What is ipmitool? Explain its purpose and common operations.
2. Q4 — What is Redfish? Explain its purpose and main HTTP Methods.
3. Q9 — What are PCIe Generations and Lanes? Explain their importance in servers.

## 3. LINUX

**Priority 1**

1. Q9 — How do you verify Multipathing and perform basic Storage Troubleshooting in Linux?

**Priority 2**

2. Q4 — What is DNS? Explain its role in Linux Networking.
3. Q9 — What is a Linux Kernel Module? Explain insmod and modprobe.
4. Q10 — Explain Advanced Linux File Permissions, including SUID, SGID, Sticky Bit, ACL and umask.

**Priority 3**

1. Q3 — How do you transfer files between Linux and Windows?

## 4. NETWORKING

1. DNS — Revise DNS resolution and its role in Linux networking.
   - Reference: Linux → Priority 2 → Q4.
2. ping — How do you use the ping command to verify network connectivity?

## 5. PYTEST

### Additional Pytest Questions

1. Q7 — How do you debug a failed pytest test and identify its root cause?
2. Q8 — How do you generate and use pytest reports, such as JUnit XML reports?
3. Q9 — How would you organize test files, test classes and reusable fixtures in a larger storage validation automation framework?

### Pytest Framework Explanation

1. Q1 — Explain the complete directory structure of your Python Pytest automation framework.
2. Q2 — Explain the responsibilities of devices/, tests/, utils/, conftest.py, logs/ and reports/.
3. Q3 — Explain how fixtures initialize the test environment and provide resources to test functions.
4. Q4 — Explain the complete Pytest execution flow, starting from test discovery through setup, test execution, assertions and teardown.
5. Q5 — Explain how logging, failure investigation and test reports are handled.
6. Q6 — Explain how you would maintain test independence and organize a larger storage validation automation framework.


---

# FINAL COMPLETION TARGET

**Friday night — January 1, 2027**
---


# FINAL HOURLY STUDY AND REVISION SCHEDULE
## 16-Hour Schedule — All Subjects with Pytest Integration
## order: 13,14,15,8,9,4,10,11,12,6,7,3,2,1,5,16
---

# HOUR 1 — 12:30 PM to 1:30 PM

## NEW LEARNING — LINUX P1 (2 QUESTIONS)

1. What is Linux? Explain Linux as an Operating System and its role in a Server Environment.
   - Linux P1 — Q1

2. Explain common Linux File and Directory Operations.
   - Linux P1 — Q2

## REVISION — VIRTUALIZATION P1 (8 QUESTIONS)

1. What is Virtualization? Explain its purpose, benefits and limitations.
   - Virtualization P1 — Q1

2. What is a Hypervisor? Explain Type 1 and Type 2 Hypervisors and their differences.
   - Virtualization P1 — Q2

3. What is VMware ESXi? Explain its Bare-Metal Architecture.
   - Virtualization P1 — Q3

4. What is a Virtual Machine? Explain its important components, including vCPU, vRAM, vNIC, VMDK and Guest OS.
   - Virtualization P1 — Q4

5. What is a Datastore? What is VMFS?
   - Virtualization P1 — Q5

6. What is a Virtual Switch? Explain Standard vSwitch and Distributed vSwitch.
   - Virtualization P1 — Q6

7. What are the steps to create a VM and install a Guest OS in VMware ESXi?
   - Virtualization P1 — Q7

8. What is a VM Snapshot? How is it different from a Backup?
   - Virtualization P1 — Q8

---

# HOUR 2 — 1:30 PM to 2:30 PM

## NEW LEARNING — LINUX P1 (2 QUESTIONS)

1. Explain the Linux Filesystem Hierarchy and important directories.
   - Linux P1 — Q3

2. What are Linux File Permissions? Explain Read, Write, Execute, chmod and chown.
   - Linux P1 — Q4

## REVISION — VIRTUALIZATION P1 + TESTING P1 (8 QUESTIONS)

### Virtualization P1

1. What is a VM Clone? What is a VM Template? Explain their differences and deployment.
   - Virtualization P1 — Q9

2. What are vMotion and Storage vMotion? Explain their differences, hot/cold migration and important prerequisites.
   - Virtualization P1 — Q10

### Testing P1

3. What is Software Testing? Why is it important?
   - Testing P1 — Q1

4. What is the difference between Manual Testing and Automation Testing?
   - Testing P1 — Q2

5. Explain the Software Testing Workflow from Requirement Analysis to Test Reporting. Include Test Planning, Test Design, Test Environment, Test Plan, Test Suite and Test Cycle.
   - Testing P1 — Q3

6. What is the difference between a Test Scenario and a Test Case? Explain Test Case Design and its important fields.
   - Testing P1 — Q4

7. What is the difference between Functional and Non-Functional Testing? Explain important testing levels and types.
   - Testing P1 — Q5

8. What is Smoke Testing? What is Sanity Testing? Explain their differences.
   - Testing P1 — Q6

---

# HOUR 3 — 2:30 PM to 3:30 PM

## NEW LEARNING — LINUX P1 (2 QUESTIONS)

1. What is Process Management in Linux?
   - Linux P1 — Q5

2. Explain the Linux Booting Process.
   - Linux P1 — Q6

## REVISION — TESTING P1 + SERVERS P1 (8 QUESTIONS)

### Testing P1

1. What is Regression Testing? What is Retesting? Explain their differences.
   - Testing P1 — Q7

2. Explain the Release Testing Scenario, including Build, DUT, SUT, Test Execution, Pass/Fail results and Defect Reporting.
   - Testing P1 — Q8

### Servers P1

3. What is a Server? How is it different from a Desktop Computer? Explain Rack, Tower and Blade Servers.
   - Servers P1 — Q1

4. Explain the Architecture and Major Physical Components of an Enterprise Server.
   - Servers P1 — Q2

5. Explain CPU Architecture and the functions of the CPU, Cores, Threads, Sockets and Cache.
   - Servers P1 — Q3

6. Explain the basic role of RAM and ROM in a server.
   - Servers P1 — Q4

7. What is BIOS? What is the difference between BIOS and UEFI?
   - Servers P1 — Q5

8. What is POST? Explain its role during server startup.
   - Servers P1 — Q6

---

# HOUR 4 — 3:30 AM to 4:30 AM

## NEW LEARNING — LINUX P1 (2 QUESTIONS)

1. How do you identify disks and manage partitions in Linux?
   - Linux P1 — Q7

2. What is a Linux Filesystem? Explain Filesystem Creation, Mounting and /etc/fstab.
   - Linux P1 — Q8

## REVISION (10 QUESTIONS)

### Servers P1

1. What is a BMC? Explain its responsibilities and how it differs from BIOS/UEFI.
   - Servers P1 — Q7

2. What is a Backplane? Explain Drive Bays and Server Storage Connectivity.
   - Servers P1 — Q8

3. What is a PSU? Explain AC and DC power and the purpose of redundant PSUs.
   - Servers P1 — Q9

4. What is Firmware? Explain the difference between Firmware, Software and Device Drivers.
   - Servers P1 — Q10

5. What is CPLD? Explain its role in server hardware.
   - Servers P1 — Q11

### Servers P3

6. What is the difference between a Microprocessor and a Microcontroller?
   - Servers P3 — Q2

7. What is the difference between PCI and PCI-X?
   - Servers P3 — Q3

### Testing P2

8. What is SDLC? Explain its stages.
   - Testing P2 — Q1

### Pytest P1

9. What is Pytest? Why would you use it for storage-device validation?
   - Pytest P1 — Q1

10. How does Pytest identify test files and test functions?
    - Pytest P1 — Q2

---

# HOUR 5 — 4:30 AM to 5:30 AM

## NEW LEARNING — LINUX P1 (1 QUESTION)

1. Explain df vs du.
   - Additional Linux revision topic — Not separately numbered in the main question bank.

## REVISION (10 QUESTIONS)

### Testing P2

1. What is STLC? Explain its stages and difference from SDLC.
   - Testing P2 — Q2

2. What is the Bug Life Cycle?
   - Testing P2 — Q3

3. What is a Bug Report? What is Bug Configuration?
   - Testing P2 — Q4

4. What is the difference between Severity and Priority?
   - Testing P2 — Q5

5. What is Test Case Execution? Explain Test Execution Reporting.
   - Testing P2 — Q6

6. What is Agile Methodology?
   - Testing P2 — Q7

7. What is Scrum? Explain Scrum Terminology and Sprint Planning.
   - Testing P2 — Q8

8. What is Performance Testing? Explain Load Testing, Stress Testing and Scalability Testing.
   - Testing P2 — Q9

### Pytest P1

9. What is an assertion in Pytest? How do you validate expected and actual results?
   - Pytest P1 — Q3

10. What is a Pytest fixture? Why do we use fixtures?
    - Pytest P1 — Q4

---

# HOUR 6 — 5:30 AM to 6:30 AM

## NEW LEARNING — LINUX P2 (3 QUESTIONS)

1. What is Service Management in Linux? Explain systemctl.
   - Linux P2 — Q6

2. What are Linux Run Levels and Systemd Targets?
   - Linux P2 — Q7

3. Explain Linux Networking Fundamentals, including IP Address, MAC Address, Subnet Mask and Gateway.
   - Linux P2 — Q2

## REVISION (8 QUESTIONS)

### Testing P3

1. What is the difference between White Box, Black Box and Grey Box Testing?
   - Testing P3 — Q1

2. What is Equivalence Partitioning?
   - Testing P3 — Q2

3. What is Boundary Value Analysis?
   - Testing P3 — Q3

### Storage P1

4. What is Storage? Explain Primary Storage, Secondary Storage, Local Storage and Remote Storage.
   - Storage P1 — Q1

5. What is RAID? Why do we use RAID?
   - Storage P1 — Q2

6. Explain RAID 0, RAID 1, RAID 5 and RAID 6. What are their main characteristics?
   - Storage P1 — Q3

### Pytest P1

7. How do you create and use a Pytest fixture to initialize an NVMe drive object?
   - Pytest P1 — Q5

8. What are the different fixture scopes in Pytest?
   - Pytest P1 — Q6

---

# HOUR 7 — 6:30 AM to 7:30 AM

## NEW LEARNING — LINUX P2 (3 QUESTIONS)

1. What is the difference between Static and Dynamic IP Configuration? How do you configure a Static IP using nmcli?
   - Linux P2 — Q3

2. What is DNS? Explain its role in Linux Networking.
   - Linux P2 — Q4

3. What is a Linux Kernel Module? Explain insmod and modprobe.
   - Linux P2 — Q9

## REVISION (8 QUESTIONS)

### Testing P3

1. What is Error Guessing?
   - Testing P3 — Q4

2. What is RTM? What are Entry Criteria and Exit Criteria?
   - Testing P3 — Q5

3. Explain the Waterfall Model and V-Model. What are their differences?
   - Testing P3 — Q6

### Storage P1

4. How do you calculate RAID usable capacity?
   - Storage P1 — Q4

5. Explain Striping, Mirroring, Parity and XOR parity.
   - Storage P1 — Q5

6. What is the difference between RAID 10 and RAID 01?
   - Storage P1 — Q6

### Pytest P1

7. How do setup and teardown work in Pytest? Explain using yield in a fixture.
   - Pytest P1 — Q7

8. What is parameterization in Pytest? How would you test NVMe, SAS and SATA devices using @pytest.mark.parametrize?
   - Pytest P1 — Q8

---

# HOUR 8 — 7:30 AM to 8:30 AM

## NEW LEARNING — LINUX P2 + SERVERS P2 (3 QUESTIONS)

### Linux

1. What are the steps to install a Linux Operating System?
   - Linux P2 — Q11

### Servers

2. What is IPMI? Explain its role in BMC-based management.
   - Servers P2 — Q2

3. What is ipmitool? Explain its purpose and common operations.
   - Servers P2 — Q3

## REVISION (8 QUESTIONS)

### Storage P1

1. What is the difference between RAID 5 and RAID 6?
   - Storage P1 — Q7

2. What is the difference between a RAID Controller and an HBA?
   - Storage P1 — Q8

3. What is the difference between Hardware RAID and Software RAID?
   - Storage P1 — Q9

4. How do you create and manage RAID? How do you identify RAID group membership?
   - Storage P1 — Q10

5. What is a Hot Spare? Explain its types and how it works during a drive failure.
   - Storage P1 — Q11

6. What is the difference between HDD and SSD?
   - Storage P1 — Q12

### Pytest P1 and P2

7. How do you test exceptions in Pytest using pytest.raises()?
   - Pytest P1 — Q9

8. What is conftest.py in Pytest?
   - Pytest P2 — Q1

---

# HOUR 9 — 8:30 AM to 9:30 AM

## NEW LEARNING — SERVERS P2 (3 QUESTIONS)

1. What is Redfish? Explain its purpose and main HTTP Methods.
   - Servers P2 — Q4

2. What is CPLD Firmware? Why might it need to be updated?
   - Servers P2 — Q5

3. What is DediProg? Explain hardware SPI Programmer-based firmware programming.
   - Servers P2 — Q6

## REVISION (8 QUESTIONS)

### Storage P1

1. Explain SSD Architecture and the role of the SSD Controller, NAND Flash and DRAM.
   - Storage P1 — Q13

2. What is NVMe? Why was it introduced?
   - Storage P1 — Q14

3. Explain NVMe Architecture and Working.
   - Storage P1 — Q15

4. Explain NVMe Submission Queues, Completion Queues and Doorbell Registers.
   - Storage P1 — Q16

5. What is the difference between an NVMe Controller and a Namespace?
   - Storage P1 — Q17

6. What are NVMe Admin Commands and I/O Commands? Explain their differences.
   - Storage P1 — Q18

### Pytest P2

7. Why is conftest.py useful in a larger test automation framework?
   - Pytest P2 — Q1

8. What is an autouse fixture? When would you use it?
   - Pytest P2 — Q2

---

# HOUR 10 — 9:30 AM to 10:30 AM

## NEW LEARNING — SERVERS P2 + VIRTUALIZATION P2 (3 QUESTIONS)

### Servers

1. What are PCIe Generations and Lanes? Explain their importance in servers.
   - Servers P2 — Q9

### Virtualization

2. What is vCenter? Why is it used?
   - Virtualization P2 — Q1

3. What is a VMware Cluster? Explain its purpose, requirements and basic configuration.
   - Virtualization P2 — Q2

## REVISION (8 QUESTIONS)

### Storage P1

1. How do you identify NVMe drives, check their firmware and perform a firmware update?
   - Storage P1 — Q19

2. What is the difference between DAS, SAN and NAS?
   - Storage P1 — Q20

3. What is the difference between Block-Level and File-Level Storage?
   - Storage P1 — Q21

4. What is the difference between SATA and SAS?
   - Storage P1 — Q22

5. What is the difference between Fibre Channel and iSCSI?
   - Storage P1 — Q23

6. What is a LUN? How is it mapped to a host?
   - Storage P1 — Q24

### Pytest P2

7. What are Pytest markers?
   - Pytest P2 — Q3

8. Explain skip, skipif and xfail markers.
   - Pytest P2 — Q3

---

# HOUR 11 — 10:30 AM to 11:30 AM

## NEW LEARNING — VIRTUALIZATION P2 (3 QUESTIONS)

1. What is VMware HA? Explain its working during an ESXi host failure.
   - Virtualization P2 — Q3

2. What is VMware Fault Tolerance (FT)? Explain its working.
   - Virtualization P2 — Q4

3. What is VMware DRS? How does it manage resources across ESXi hosts?
   - Virtualization P2 — Q5

## REVISION (8 QUESTIONS)

### Storage P1

1. What is Multipathing? Explain its importance in enterprise storage.
   - Storage P1 — Q25

### Storage P2

2. Explain RAID 3 and RAID 4.
   - Storage P2 — Q1

3. Explain RAID 50 and RAID 60.
   - Storage P2 — Q2

4. What is RAID Initialization? Explain Rebuild and Copyback.
   - Storage P2 — Q3

5. What are ORCE and ORLM?
   - Storage P2 — Q4

6. What is a RAID Consistency Check?
   - Storage P2 — Q5

### Pytest P2

7. How do you generate and use JUnit XML reports using Pytest?
   - Pytest P2 — Q8

8. How do you use Pytest reports for test execution and result analysis?
   - Pytest P2 — Q8

---

# HOUR 12 — 11:30 PM to 12:30 AM

## NEW LEARNING — VIRTUALIZATION P2 (2 QUESTIONS)

1. What is the difference between VMware HA, FT and DRS?
   - Virtualization P2 — Q6

2. What are the steps to install VMware ESXi using BMC Virtual Media?
   - Virtualization P2 — Q7

## REVISION (8 QUESTIONS)

### Storage P2

1. What is Patrol Read?
   - Storage P2 — Q6

2. What is SAS WWN?
   - Storage P2 — Q9

3. Explain SCSI Architecture, SCSI Command Descriptor Block (CDB) and important SCSI Commands.
   - Storage P2 — Q10

4. Explain PCIe Architecture, Lanes, Switches and PCIe Device Enumeration.
   - Storage P2 — Q11

5. What is NVMe Namespace Management?
   - Storage P2 — Q12

6. Explain NAND Cells, Pages, Blocks and Dies. What are SLC, MLC, TLC and QLC?
   - Storage P2 — Q13

### Pytest Framework

7. Explain the complete directory structure of your Python Pytest automation framework.
   - Additional Framework — Q1
   - Related: Pytest P2 — Q9

8. Explain the responsibilities of the devices/ and tests/ directories.
   - Additional Framework — Q2

---

# HOUR 13 — 12:30 AM to 1:30 AM

## NEW LEARNING — LINUX P3 + STORAGE P3 (3 QUESTIONS)

### Linux

1. What is the difference between a Soft Link and a Hard Link?
   - Linux P3 — Q1

2. How do you transfer files between Linux and Windows?
   - Linux P3 — Q3

### Storage

3. Explain detailed SATA Architecture, ATA fundamentals, Protocol Layers and FIS types.
   - Storage P3 — Q1

## REVISION (8 QUESTIONS)

### Storage P2

1. What is FTL (Flash Translation Layer)?
   - Storage P2 — Q14

2. What is Wear Leveling?
   - Storage P2 — Q15

3. What is Garbage Collection?
   - Storage P2 — Q16

4. What is Write Amplification?
   - Storage P2 — Q17

5. What is Over-Provisioning?
   - Storage P2 — Q18

6. What are TRIM and UNMAP?
   - Storage P2 — Q19

### Pytest Framework

7. Explain the responsibilities of utils/, conftest.py, logs/ and reports/.
   - Additional Framework — Q2

8. Explain how fixtures initialize the test environment and provide resources to test functions.
   - Additional Framework — Q3
   - Related: Pytest P1 — Q4 and Q5

---

# HOUR 14 — 1:30 AM to 2:30 AM

## NEW LEARNING — STORAGE P3 (3 QUESTIONS)

1. Explain SAS Architecture Layers and SAS Primitives.
   - Storage P3 — Q2

2. Explain Fibre Channel Layers in detail.
   - Storage P3 — Q3

3. What is NVMe over Fabrics (NVMe-oF)? What is RDMA?
   - Storage P3 — Q5

## REVISION (7 QUESTIONS)

### Storage P2

1. What is ECC? Explain Correctable and Uncorrectable Errors.
   - Storage P2 — Q20

2. What is SMART? How do you check SSD Health?
   - Storage P2 — Q21

3. What is SSD Endurance? Explain P/E Cycles.
   - Storage P2 — Q22

4. What are TBW and DWPD?
   - Storage P2 — Q23

5. What are PLP and SPOR?
   - Storage P2 — Q24

### Pytest Framework

6. Explain the complete Pytest execution flow, starting from test discovery through setup, test execution, assertions and teardown.
   - Additional Framework — Q4
   - Related: Pytest P1 — Q1, Q2, Q4 and Q7

7. Explain how logging and failure investigation are handled in your automation framework.
   - Additional Framework — Q5
   - Related: Pytest P2 — Q7
   - Related: Pytest P1 — Q12

---

# HOUR 15 — 2:30 AM to 3:30 AM

## NEW LEARNING — STORAGE P3 (3 QUESTIONS)

1. Explain Storage Array Architecture, including controllers, enclosures, JBOD and expanders.
   - Storage P3 — Q6

2. What is the difference between Active-Active and Active-Passive Architecture?
   - Storage P3 — Q7

3. What are Deduplication and Compression?
   - Storage P3 — Q9

## REVISION (7 QUESTIONS)

### Storage P2

1. Explain iSCSI Discovery and Session Establishment.
   - Storage P2 — Q25

2. Explain Fibre Channel Architecture and its important port types, WWN and WWPN.
   - Storage P2 — Q26

3. What is SAN Zoning? Explain Soft and Hard Zoning.
   - Storage P2 — Q27

4. What is LUN Masking? What is a Host Group?
   - Storage P2 — Q28

5. What is a Storage Snapshot?
   - Storage P2 — Q29

### Pytest Framework

6. Explain how test reports are generated and how failures are analyzed.
   - Additional Framework — Q5
   - Related: Pytest P2 — Q7 and Q8

7. How would you maintain test independence in a larger storage validation automation framework?
   - Additional Framework — Q6
   - Related: Pytest P1 — Q11

---

# HOUR 16 — 3:30 AM to 4:30 AM

## NEW LEARNING — STORAGE P3 (1 QUESTION)

1. What is Remote Copy?
   - Storage P3 — Q10
   
## REVISION — STORAGE P2 (1 QUESTION)

1. What is the difference between Thin and Thick Provisioning?
   - Storage P2 — Q31

## PYTEST REVISION (2 QUESTIONS)

1. Explain your complete Pytest storage automation framework, from test discovery and fixture initialization to execution and reporting.
   - Additional Framework — Q1 to Q5

2. How would you organize and maintain a scalable framework for testing NVMe, SAS and SATA devices?
   - Additional Framework — Q6
   - Related: Pytest P2 — Q9
   - Related: Pytest P1 — Q5, Q8, Q10 and Q11

---

# 7. SEPARATE CODING PREPARATION

## A. Python String-Based Problems

- [✔ ] Palindrome checking.
- [✔ ] Anagram checking.
- [✔ ] Character-frequency counting.
- [✔ ] Duplicate character removal.
- [✔ ] First non-repeating character.

## B. Python List and Number-Based Problems

- [✔ ] Maximum and minimum values.
- [✔ ] Second-highest distinct value.
- [✔ ] List sorting and merging.
- [✔ ] Number-based logic.
- [✔ ] Searching and filtering.

## C. Python Dictionary Problems

- [✔ ] Dictionary frequency counting.
- [✔ ] Nested dictionary processing.
- [✔ ] Flattening nested dictionaries.

## D. Python File Handling and Log Analysis

- [✔ ] Reading log files.
- [✔ ] Finding errors and counting occurrences.

## E. Python OOP Coding

- [✔ ] Create classes and objects.
- [✔ ] Implement encapsulation.
- [✔ ] Use @property and setters.
- [✔ ] Implement inheritance.
- [✔ ] Demonstrate method overriding.
- [✔ ] Use super().
- [✔ ] Implement class, instance and static methods.
- [✔ ] Implement abstract classes.
- [✔ ] Demonstrate polymorphism and composition.

## F. Python Regex Coding

- [✔ ] Indian mobile-number validation.
- [✔ ] Email validation.
- [✔ ] MAC-address validation.
- [✔ ] IPv4-address validation.
- [✔ ] Password-strength validation.
---
# 1. STORAGE

## PRIORITY 1 — ESSENTIAL

1. What is Storage? Explain Primary Storage, Secondary Storage, Local Storage and Remote Storage.

2. What is RAID? Why do we use RAID?

3. Explain RAID 0, RAID 1, RAID 5 and RAID 6. What are their main characteristics?

4. How do you calculate RAID usable capacity?

5. Explain Striping, Mirroring, Parity and XOR parity.

6. What is the difference between RAID 10 and RAID 01?

7. What is the difference between RAID 5 and RAID 6?

8. What is the difference between a RAID Controller and an HBA?

9. What is the difference between Hardware RAID and Software RAID?

10. How do you create and manage RAID? How do you identify RAID group membership?

11. What is a Hot Spare? Explain its types and how it works during a drive failure.

12. What is the difference between HDD and SSD?

13. Explain SSD Architecture and the role of the SSD Controller, NAND Flash and DRAM.

14. What is NVMe? Why was it introduced?

15. Explain NVMe Architecture and Working.

16. Explain NVMe Submission Queues, Completion Queues and Doorbell Registers.

17. What is the difference between an NVMe Controller and a Namespace?

18. What are NVMe Admin Commands and I/O Commands? Explain their differences.

19. How do you identify NVMe drives, check their firmware and perform a firmware update?

20. What is the difference between DAS, SAN and NAS?

21. What is the difference between Block-Level and File-Level Storage?

22. What is the difference between SATA and SAS?

23. What is the difference between Fibre Channel and iSCSI?

24. What is a LUN? How is it mapped to a host?

25. What is Multipathing? Explain its importance in enterprise storage.

## PRIORITY 2 — IMPORTANT

1. Explain RAID 3 and RAID 4.

2. Explain RAID 50 and RAID 60.

3. What is RAID Initialization? Explain Rebuild and Copyback.

4. What are ORCE and ORLM?

5. What is a RAID Consistency Check?

6. What is Patrol Read?

7. What are SAS Expanders? Explain Edge and Fan-out Expanders.

8. What are SAS PHYs and Ports? Explain Narrow and Wide Ports.

9. What is SAS WWN?

10. Explain SCSI Architecture, SCSI Command Descriptor Block (CDB) and important SCSI Commands.

11. Explain PCIe Architecture, Lanes, Switches and PCIe Device Enumeration.

12. What is NVMe Namespace Management?

13. Explain NAND Cells, Pages, Blocks and Dies. What are SLC, MLC, TLC and QLC?

14. What is FTL (Flash Translation Layer)?

15. What is Wear Leveling?

16. What is Garbage Collection?

17. What is Write Amplification?

18. What is Over-Provisioning?

19. What are TRIM and UNMAP?

20. What is ECC? Explain Correctable and Uncorrectable Errors.

21. What is SMART? How do you check SSD Health?

22. What is SSD Endurance? Explain P/E Cycles.

23. What are TBW and DWPD?

24. What are PLP and SPOR?

25. Explain iSCSI Discovery and Session Establishment.

26. Explain Fibre Channel Architecture and its important port types, WWN and WWPN.

27. What is SAN Zoning? Explain Soft and Hard Zoning.

28. What is LUN Masking? What is a Host Group?

29. What is a Storage Snapshot?

30. What is the difference between Synchronous and Asynchronous Replication?

31. What is the difference between Thin and Thick Provisioning?

## PRIORITY 3 — SECONDARY

1. Explain detailed SATA Architecture, ATA fundamentals, Protocol Layers and FIS types.

2. Explain SAS Architecture Layers and SAS Primitives.

3. Explain Fibre Channel Layers in detail.

4. What is FCoE (Fibre Channel over Ethernet)?

5. What is NVMe over Fabrics (NVMe-oF)? What is RDMA?

6. Explain Storage Array Architecture, including controllers, enclosures, JBOD and expanders.

7. What is the difference between Active-Active and Active-Passive Architecture?

8. What is a Storage Pool? Explain Storage Pool Management.

9. What are Deduplication and Compression?

10. What is Remote Copy?

11. What is Storage Scalability? Explain Scale Up and Scale Out.

12. Explain Storage Performance Testing using Iometer and FIO.

---

# 2. SERVERS

## PRIORITY 1 — ESSENTIAL

1. What is a Server? How is it different from a Desktop Computer? Explain Rack, Tower and Blade Servers.

2. Explain the Architecture and Major Physical Components of an Enterprise Server.

3. Explain CPU Architecture and the functions of the CPU, Cores, Threads, Sockets and Cache.

4. Explain the basic role of RAM and ROM in a server.

5. What is BIOS? What is the difference between BIOS and UEFI?

6. What is POST? Explain its role during server startup.

7. What is a BMC? Explain its responsibilities and how it differs from BIOS/UEFI.

8. What is a Backplane? Explain Drive Bays and Server Storage Connectivity.

9. What is a PSU? Explain AC and DC power and the purpose of redundant PSUs.

10. What is Firmware? Explain the difference between Firmware, Software and Device Drivers.

11. What is CPLD? Explain its role in server hardware.

## PRIORITY 2 — IMPORTANT

1. What BIOS Configurations are commonly available in servers? What is CMOS and what is the role of a CMOS Battery?

2. What is IPMI? Explain its role in BMC-based management.

3. What is ipmitool? Explain its purpose and common operations.

4. What is Redfish? Explain its purpose and main HTTP Methods.

5. What is CPLD Firmware? Why might it need to be updated?

6. What is DediProg? Explain hardware SPI Programmer-based firmware programming.

7. Explain DIMM Types, ECC Memory and DDR3, DDR4 and DDR5.

8. Explain Server Memory Architecture and NUMA.

9. What are PCIe Generations and Lanes? Explain their importance in servers.

10. Explain CPU Architecture in more detail, including ALU, Control Unit, Registers and CPU versus GPU.

## PRIORITY 3 — SECONDARY

1. What are the different vendor-specific BMC names?

2. What is the difference between a Microprocessor and a Microcontroller?

3. What is the difference between PCI and PCI-X?

---

# 3. TESTING

## PRIORITY 1 — ESSENTIAL

1. What is Software Testing? Why is it important?

2. What is the difference between Manual Testing and Automation Testing?

3. Explain the Software Testing Workflow from Requirement Analysis to Test Reporting. Include Test Planning, Test Design, Test Environment, Test Plan, Test Suite and Test Cycle.

4. What is the difference between a Test Scenario and a Test Case? Explain Test Case Design and its important fields.

5. What is the difference between Functional and Non-Functional Testing? Explain important testing levels and types.

6. What is Smoke Testing? What is Sanity Testing? Explain their differences.

7. What is Regression Testing? What is Retesting? Explain their differences.

8. Explain the Release Testing Scenario, including Build, DUT, SUT, Test Execution, Pass/Fail results and Defect Reporting.

## PRIORITY 2 — IMPORTANT

1. What is SDLC? Explain its stages.

2. What is STLC? Explain its stages and difference from SDLC.

3. What is the Bug Life Cycle?

4. What is a Bug Report? What is Bug Configuration?

5. What is the difference between Severity and Priority?

6. What is Test Case Execution? Explain Test Execution Reporting.

7. What is Agile Methodology?

8. What is Scrum? Explain Scrum Terminology and Sprint Planning.

9. What is Performance Testing? Explain Load Testing, Stress Testing and Scalability Testing.

## PRIORITY 3 — SECONDARY

1. What is the difference between White Box, Black Box and Grey Box Testing?

2. What is Equivalence Partitioning?

3. What is Boundary Value Analysis?

4. What is Error Guessing?

5. What is RTM? What are Entry Criteria and Exit Criteria?

6. Explain the Waterfall Model and V-Model. What are their differences?

7. What is Security Testing?

---

# 4. VIRTUALIZATION

## PRIORITY 1 — ESSENTIAL

1. What is Virtualization? Explain its purpose, benefits and limitations.

2. What is a Hypervisor? Explain Type 1 and Type 2 Hypervisors and their differences.

3. What is VMware ESXi? Explain its Bare-Metal Architecture.

4. What is a Virtual Machine? Explain its important components, including vCPU, vRAM, vNIC, VMDK and Guest OS.

5. What is a Datastore? What is VMFS?

6. What is a Virtual Switch? Explain Standard vSwitch and Distributed vSwitch.

7. What are the steps to create a VM and install a Guest OS in VMware ESXi?

8. What is a VM Snapshot? How is it different from a Backup?

9. What is a VM Clone? What is a VM Template? Explain their differences and deployment.

10. What are vMotion and Storage vMotion? Explain their differences, hot/cold migration and important prerequisites.

## PRIORITY 2 — IMPORTANT

1. What is vCenter? Why is it used?

2. What is a VMware Cluster? Explain its purpose, requirements and basic configuration.

3. What is VMware HA? Explain its working during an ESXi host failure.

4. What is VMware Fault Tolerance (FT)? Explain its working.

5. What is VMware DRS? How does it manage resources across ESXi hosts?

6. What is the difference between HA, FT and DRS?

7. What are the steps to install VMware ESXi?

8. Explain common Virtual Machine file extensions in VMware ESXi.

9. Explain VMware VM Resource Management, including Shares, Reservations and Limits.

## PRIORITY 3 — SECONDARY

1. Explain VMware HA Configuration in detail, including Host Monitoring, Datastore Heartbeating and Admission Control.

2. Explain VMware Fault Tolerance Requirements in detail, including CPU compatibility, networking, shared storage and resource requirements.

---

# 5. LINUX

## PRIORITY 1 — ESSENTIAL

1. What is Linux? Explain Linux as an Operating System and its role in a Server Environment.

2. Explain common Linux File and Directory Operations.

3. Explain the Linux Filesystem Hierarchy and important directories.

4. What are Linux File Permissions? Explain Read, Write, Execute, chmod and chown.

5. What is Process Management in Linux?

6. Explain the Linux Booting Process.

7. How do you identify disks and manage partitions in Linux?

8. What is a Linux Filesystem? Explain Filesystem Creation, Mounting and /etc/fstab.

9. How do you verify Multipathing and perform basic Storage Troubleshooting in Linux?

## PRIORITY 2 — IMPORTANT

1. How do you manage Users and Groups in Linux?

2. Explain Linux Networking Fundamentals, including IP Address, MAC Address, Subnet Mask and Gateway.

3. What is the difference between Static and Dynamic IP Configuration? How do you configure a Static IP using nmcli?

4. What is DNS? Explain its role in Linux Networking.

5. How do you install and manage packages using RPM, DNF, APT and dpkg?

6. What is Service Management in Linux? Explain systemctl.

7. What are Linux Run Levels and Systemd Targets?

8. Which Linux Logs are important for Troubleshooting?

9. What is a Linux Kernel Module? Explain insmod and modprobe.

10. Explain Advanced Linux File Permissions, including SUID, SGID, Sticky Bit, ACL and umask.

11. What are the steps to install a Linux Operating System?

## PRIORITY 3 — SECONDARY

1. What is the difference between a Soft Link and a Hard Link?

2. What is Crontab? Explain its purpose.

3. How do you transfer files between Linux and Windows?

4. Explain Linux Text Processing and Command Redirection using grep, sed, awk, pipes and redirection.

5. Explain the purpose of the vi/vim editor and other supplementary Linux commands.

---

# 6. GIT

1. What is Git? What is a Git Repository?

2. Explain important Git Commands. What is the difference between Git Push and Git Pull?

3. What is Git Merge? Explain a Basic Git Branching Workflow.

---

# 7. VERSION AWARENESS

1. What is the current Ubuntu version? How do you verify it?

2. What is the current Red Hat Enterprise Linux version? How do you verify it?

3. Explain ESXi 7.0, ESXi 8.0 and newer vSphere versions. How do you check the installed version?

4. What are Platform-Specific Firmware Versions? How do you verify them?

---
# 8. Python and Pytest

# PRIORITY 1 — MUST PREPARE FIRST

1. What are the different built-in data types available in Python? Explain them with examples.

2. What is the difference between List, Tuple, Set and Dictionary?

3. What are dictionaries in Python? Explain important dictionary operations and methods such as get(), update(), pop(), keys(), values() and items().

4. What is the difference between mutable and immutable objects in Python? Give examples.

5. What is the difference between aliasing, shallow copy and deep copy? Explain with a nested-list example.

6. What is the difference between == and is operators in Python?

7. How does memory management work in Python? Explain memory allocation and deallocation.

8. What is reference counting? What is garbage collection? How does Python handle circular references?

9. What is a function in Python? Explain parameters, arguments, positional arguments, keyword arguments, default arguments and variable scope.

10. What are *args and **kwargs? What is the difference between them? Explain argument packing and unpacking.

11. What is the difference between print() and return? Also explain break, continue and pass.


12. What are lambda functions? Explain map(), filter() and reduce() with examples.

13. What is the difference between an iterable, iterator and generator? Explain iter(), next(), yield and return.

14. How do you handle files and exceptions in Python? Explain file modes, read(), write(), the with statement, try, except, else, finally and raise.

---
### OOP Fundamentals

1. What is Object-Oriented Programming? Why do we use OOP in Python test automation and storage validation?

2. What is a class and what is an object? Explain with an NVMe drive example.

3. What is self in Python?

4. What is the purpose of the __init__() method?

5. What is the difference between instance variables and class variables?

6. What is the difference between instance methods, class methods and static methods?

7. What are the four pillars of Object-Oriented Programming? Explain each briefly with examples.

8. What is encapsulation? Why is it important in Python?

9. How do you implement encapsulation in Python? Explain public, protected and private attributes, getters, setters and the @property decorator with a storage-device example.

10. What is inheritance? Why is it useful in a storage validation framework?

11. What is method overriding? Explain using StorageDevice, NVMeDrive and SASDrive.

12. What is super() in Python? Why and when do we use it?

13. What is polymorphism? Explain runtime polymorphism with a practical Python example.

14. What is duck typing? How can it help when validating different storage devices?

15. What is abstraction? Explain using an enterprise storage-device example.

16. What is an abstract class and an abstract method in Python? How do ABC and @abstractmethod help enforce a common interface?

17. What is the difference between encapsulation and abstraction?


18. What is composition in Python? Explain using a StorageSystem containing a RAIDManager or HealthMonitor.

19. What is the difference between inheritance and composition? When would you use each in a storage validation framework?


##REGEX THEORY

1. What is a Regular Expression (Regex)? Why do we use regular expressions in Python? Explain raw strings and regex patterns.

2. What is the difference between re.match(), re.search() and re.fullmatch()?

3. What is the difference between re.findall() and re.finditer()?

4. Explain regex character classes, quantifiers, groups, anchors and lookaheads with examples.

5. How do you use regular expressions for input validation? Explain the basic principles of mobile-number, email, MAC-address and IPv4-address validation.

### Pytest Fundamentals

1. What is pytest? Why would you use it for storage-device validation?

2. How does pytest identify test files and test functions?

3. What is an assertion in pytest? How do you validate expected and actual results?

### Fixtures

4. What is a pytest fixture? Why do we use fixtures?

5. How do you create and use a pytest fixture to initialize an NVMe drive object?

6. What are the different fixture scopes in pytest?

7. How do setup and teardown work in pytest? Explain using yield in a fixture.

### Test Execution and Validation

8. What is parameterization in pytest? How would you test NVMe, SAS and SATA devices using @pytest.mark.parametrize?

9. How do you test exceptions in pytest using pytest.raises()?

10. How do you integrate Python classes and objects into pytest test automation?

11. How do you ensure test cases execute independently without sharing unwanted object or device state?

12. How do you capture and validate application or storage-device logs using pytest?


# PRIORITY 2 — IMPORTANT QUESTIONS


1. What are some less commonly used Python built-in functions? Explain enumerate(), zip(), any(), all(), sorted(), isinstance() and id().

2. What are decorators and closures in Python? Why do we use decorators?

3. What are comprehensions in Python? Explain list, set and dictionary comprehensions.

4. Explain advanced Python memory management and additional language concepts, including object references, reference cycles and object allocation.

---

## OOP THEORY

1. What is the difference between __new__() and __init__()?

2. What happens when you modify a class variable through a class name versus through an object?

3. What happens when a child class defines its own constructor? How do you initialize parent attributes?

4. What are the different types of inheritance in Python?

5. What is Method Resolution Order (MRO)? Why is it important?

6. How does super() work in multiple inheritance? What is cooperative inheritance?

7. Does Python support traditional method overloading? How can you handle different arguments using default arguments, *args and **kwargs?

8. Can an abstract class contain normal methods, constructors and multiple abstract methods?

9. Can an abstract method contain an implementation? How can a child class reuse that implementation using super()?

---

## PART C — REGEX THEORY

1. Explain re.sub() and re.split(). How do you extract and replace patterns in text?

2. What is the difference between greedy and non-greedy matching in regular expressions?

3. What are the limitations of regex-based validation? How do you choose suitable validation rules for different inputs?


## PYTEST THEORY

1. What is conftest.py? Why is it useful in a larger test automation framework?

2. What is an autouse fixture? When would you use it?

3. What are pytest markers? Explain skip, skipif and xfail.

4. How can one fixture depend on another fixture?

5. What are commonly used pytest command-line options such as -v, -s, -k and -m?

6. How would you mock or replace hardware-dependent operations when testing storage validation logic without accessing a physical SSD?

7. How do you debug a failed pytest test and identify its root cause?

8. How do you generate and use pytest reports, such as JUnit XML reports?

9. How would you organize test files, test classes and reusable fixtures in a larger storage validation automation framework?

# PRIORITY 3 — ADDITIONAL TECHNICAL QUESTIONS

1. What is operator overloading? Explain __add__() using a storage-capacity example.

2. What is name mangling in Python? Does it provide true private access?

3. What is an abstract property? How do you implement it?

4. What is the diamond problem in multiple inheritance, and how does Python's MRO handle it?

# ADDITIONAL MANDATORY PREPARATION

## PYTEST FRAMEWORK EXPLANATION

Prepare to answer these six framework-discussion prompts:

1. Explain the complete directory structure of your Python Pytest automation framework.

2. Explain the responsibilities of devices/, tests/, utils/, conftest.py, logs/ and reports/.

3. Explain how fixtures initialize the test environment and provide resources to test functions.

4. Explain the complete Pytest execution flow, starting from test discovery through setup, test execution, assertions and teardown.

5. Explain how logging, failure investigation and test reports are handled.

6. Explain how you would maintain test independence and organize a larger storage validation automation framework.

# SEPARATE CODING PREPARATION

These coding questions are additional to the 79 theory questions.

## 1. Python Coding

- Palindrome checking.
- Anagram checking.
- Character-frequency counting.
- Duplicate character removal.
- First non-repeating character.
- Maximum and minimum values.
- Second-highest distinct value.
- List sorting and merging.
- Dictionary frequency counting.
- Nested dictionary processing.
- Flattening nested dictionaries.
- Number-based logic.
- Searching and filtering.
- Reading log files.
- Finding errors and counting occurrences.

## 2. OOP Coding

- Create classes and objects.
- Implement encapsulation.
- Use @property and setters.
- Implement inheritance.
- Demonstrate method overriding.
- Use super().
- Implement class, instance and static methods.
- Implement abstract classes.
- Demonstrate polymorphism and composition.

## 3. Regex Coding

- Indian mobile-number validation.
- Email validation.
- MAC-address validation.
- IPv4-address validation.
- URL validation.
- Password-strength validation.
- Extract numbers and dates from strings.
- Extract device names and firmware versions.

# END OF MASTER MOCK PREPARATION SYLLABUS
