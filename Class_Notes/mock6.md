# SUBJECT — SERVERS

# SECTION 1 — SERVER HARDWARE AND ARCHITECTURE

## Q1. What is a physical server? Explain server architecture.

**Answer:**

A physical server is a dedicated hardware system designed to provide computing resources, applications and services to other systems over a network.

It is designed for continuous operation, reliability, scalability and centralized management.

A typical enterprise server consists of the following major subsystems:

1. **Compute:** CPU, processor cores, threads and sockets.
2. **Memory:** RAM, DIMMs, memory channels and CPU cache.
3. **Storage:** HDDs, SSDs, drive bays, backplanes and storage controllers.
4. **I/O Connectivity:** PCIe slots, NICs, HBAs and expansion cards.
5. **Power:** Power Supply Units (PSUs) and motherboard power circuitry.
6. **Cooling:** Fans, heat sinks and thermal management components.
7. **Platform Management:** BIOS/UEFI, BMC and CPLD.

These components work together to execute applications, process data, store information and provide services.

---

## Q2. What are the major physical components of a server?

**Answer:**

The major physical components of a server are:

| Component | Purpose |
|---|---|
| Motherboard | Provides electrical and communication connectivity between components |
| CPU | Executes instructions and performs processing |
| RAM | Temporarily stores data and instructions currently in use |
| Storage Drives | Provide persistent data storage |
| PSU | Converts AC input power into regulated DC power |
| Backplane | Provides connectivity between drive bays and storage interfaces |
| PCIe Slots | Allow installation of expansion cards |
| NIC | Provides network connectivity |
| HBA | Connects the server to storage devices or storage networks |
| Fans | Provide airflow and cooling |
| Heat Sink | Transfers heat away from components |
| BMC | Provides remote hardware monitoring and management |
| CPLD | Performs platform-level control and programmable logic functions |
| CMOS Battery | Provides backup power for the real-time clock and supported configuration retention |

---

## Q3. What is the difference between Rack, Tower and Blade servers?

**Answer:**

These are three common physical server form factors.

**1. Rack Server**

- Designed to be installed inside a server rack.
- Commonly available in 1U, 2U and 4U sizes.
- Provides structured installation and centralized management.
- Commonly used in data centers.

**2. Tower Server**

- Has a standalone tower-shaped cabinet.
- Similar in appearance to a desktop computer.
- Suitable for small offices and environments without dedicated server racks.

**3. Blade Server**

- A compact server module installed inside a blade enclosure.
- Multiple blade servers can share enclosure-level resources.
- The enclosure may provide shared power, cooling and networking infrastructure.
- Used in high-density computing environments.

| Feature | Rack | Tower | Blade |
|---|---|---|---|
| Design | Rack-mountable | Standalone cabinet | Compact server module |
| Installation | Server rack | Floor or desk | Blade enclosure |
| Space usage | Structured rack space | Requires more individual space | High-density arrangement |
| Power and cooling | Usually individual server components | Individual components | May use shared enclosure infrastructure |
| Common usage | Data centers | Small offices | High-density enterprise environments |

---

## Q4. What is a server backplane? What is its purpose?

**Answer:**

A backplane is a circuit board located behind the drive bays of a server or storage enclosure.

It provides electrical and data connectivity between the installed drives and the server's storage controller or host interface.

Its main responsibilities include:

- Connecting drives to the storage interface.
- Providing drive power and signal connectivity.
- Supporting drive insertion and removal.
- Supporting hot-plug functionality when the platform is designed for it.
- Providing connectivity for SAS, SATA or NVMe drives, depending on the backplane design.

A backplane provides connectivity. It is not automatically a RAID controller.

---

## Q5. Explain the connectivity between a server's drives, backplane and storage controller.

**Answer:**

The connectivity depends on the drive type and server design.

A typical SAS/SATA storage path is:

```text
SAS/SATA Drive
      |
Drive Bay
      |
Backplane
      |
SAS/SATA Cable
      |
RAID Controller or HBA
      |
PCIe Slot
      |
CPU / Host System
```

For an NVMe drive, the connectivity may be:

```
NVMe SSD
    |
Drive Bay
    |
NVMe Backplane
    |
PCIe Connection
    |
CPU Root Port or PCIe Switch
    |
Host System
```

The important difference is that an NVMe drive communicates through PCIe, while SAS and SATA drives use their respective storage interfaces.

The exact connectivity depends on the server's motherboard, backplane, cabling and controller configuration.

## **Q6. What is the difference between a SAS/SATA backplane and an NVMe backplane?**

**Answer:**

A SAS/SATA backplane provides connectivity for SAS and SATA drives through their respective storage interfaces.

An NVMe backplane provides PCIe connectivity for NVMe SSDs.

| Feature         | SAS/SATA Backplane                                      | NVMe Backplane                |
| --------------- | ------------------------------------------------------- | ----------------------------- |
| Drive support   | SAS and/or SATA                                         | NVMe SSDs                     |
| Interface       | SAS or SATA                                             | PCIe                          |
| Controller path | SAS HBA or RAID controller for supported configurations | PCIe Root Port or PCIe Switch |
| Protocol        | SCSI over SAS or ATA over SATA                          | NVMe                          |
| Common usage    | SAS/SATA HDDs and SSDs                                  | Enterprise NVMe SSDs          |

The backplane must be designed to support the required drive interface.

## **Q7. What is a PSU? Explain its working.**

**Answer:**

PSU stands for **Power Supply Unit**.

It supplies electrical power to the server's components.

The PSU converts incoming AC power into regulated DC power required by the motherboard, CPU, memory, storage devices and other components.

A simplified power path is:

```
AC Power Source
      |
     PSU
      |
AC-to-DC Conversion
      |
Regulated DC Outputs
      |
Motherboard and Server Components
```

The PSU performs functions such as:

- AC-to-DC conversion.
- Voltage regulation.
- Power protection.
- Power-good signalling.
- Reporting supported power and health information.

## **Q8. What is a CPU? Explain CPU architecture.**

**Answer:**

CPU stands for **Central Processing Unit**.

It is the main processing component of a computer. It executes instructions, performs calculations and controls processing operations.

The main functional components of a CPU include:

1. Arithmetic Logic Unit (ALU).
2. Control Unit (CU).
3. Registers.
4. Cache memory.

A modern CPU also contains multiple cores and other internal components to support parallel processing and improve performance.

## **Q9. What is the difference between a CPU core and a thread?**

**Answer:**

**CPU Core:**

A core is a physical processing unit inside a CPU.

Each core can execute instructions independently.

**Hardware Thread:**

A hardware thread is a logical execution context supported by a CPU core.

Technologies such as Intel Hyper-Threading and AMD Simultaneous Multithreading (SMT) allow one physical core to support multiple hardware threads.

Example:

A CPU with 4 physical cores and 8 hardware threads can expose 8 logical processors to the operating system.

- Core = Physical processing unit.
- Thread = Logical execution context.

## **Q10. What is a CPU socket? Explain single-socket and multi-socket servers.**

**Answer:**

A CPU socket is the physical and electrical interface on the motherboard where a processor is installed.

**Single-Socket Server:**

- Contains one CPU socket.
- Supports one installed processor.
- Suitable for workloads supported by that platform's resources.

**Multi-Socket Server:**

- Contains two or more CPU sockets.
- Supports multiple physical processors.
- Provides additional processing and memory capacity, depending on the platform.
- Processors communicate through high-speed inter-socket links.

For example, supported Intel platforms use Intel UPI, while AMD platforms use Infinity Fabric-based interconnect technology.

## **Q11. What is the difference between a CPU and a GPU?**

**Answer:**

CPU stands for Central Processing Unit, while GPU stands for Graphics Processing Unit.

A CPU is designed for general-purpose processing, whereas a GPU is designed to perform many similar operations in parallel.

| CPU                                      | GPU                                            |
| ---------------------------------------- | ---------------------------------------------- |
| Designed for general-purpose processing  | Designed for highly parallel processing        |
| Usually has fewer, more powerful cores   | Usually has many smaller processing units      |
| Handles OS and application instructions  | Accelerates parallel workloads                 |
| Good for varied and sequential workloads | Good for graphics, AI and scientific workloads |

## **Q12. What is memory architecture in a server?**

**Answer:**

Memory architecture describes how memory is organized and connected to the CPU.

In a server, the CPU accesses RAM through its integrated memory controller and memory channels.

A typical memory architecture includes:

- CPU.
- Integrated Memory Controller (IMC).
- Memory channels.
- DIMM slots.
- Installed memory modules.

In a multi-socket server, each CPU generally has its own directly attached memory channels.

The memory population must follow the server manufacturer's supported configuration to achieve the expected capacity and performance.

## **Q13. What is memory hierarchy? Explain the different levels.**

**Answer:**

Memory hierarchy is the arrangement of different types of memory based on access speed, capacity and cost.

The typical hierarchy is:

```
CPU Registers
      |
L1 Cache
      |
L2 Cache
      |
L3 Cache
      |
Main Memory (RAM)
      |
SSD / HDD
      |
Remote Storage
```

**1. Registers**

- Located inside the CPU.
- Very small and extremely fast.
- Hold immediate operands, addresses and intermediate results.

**2. L1 Cache**

- Smallest and generally fastest CPU cache.
- Located within a CPU core.
- Commonly divided into instruction and data caches.

**3. L2 Cache**

- Larger than L1.
- Usually slower than L1.
- Commonly dedicated to a core, depending on the CPU architecture.

**4. L3 Cache**

- Larger than L1 and L2.
- Usually slower than L1 and L2.
- Commonly shared among multiple CPU cores.

**5. RAM**

- Main working memory.
- Stores programs and data currently being used by the system.
- Volatile memory.

**6. SSD/HDD**

- Persistent storage.
- Stores the operating system, applications and user data.
- Slower to access than RAM.

As we move down the hierarchy, capacity generally increases and access latency increases.

## **Q14. What is CPU cache? Explain L1, L2 and L3 cache.**

**Answer:**

CPU cache is high-speed memory located inside or close to the CPU.

It stores frequently used instructions and data so the CPU can access them faster than retrieving them from main memory.

**L1 Cache:**

- Smallest and fastest cache.
- Located within a CPU core.
- Commonly separated into instruction and data caches.

**L2 Cache:**

- Larger than L1.
- Usually slower than L1.
- Often dedicated to a CPU core.

**L3 Cache:**

- Larger than L1 and L2.
- Usually slower than L1 and L2.
- Commonly shared among multiple CPU cores.

The exact cache size and sharing arrangement depend on the processor architecture.

## **Q15. What is a DIMM? What is its purpose in a server?**

**Answer:**

DIMM stands for **Dual Inline Memory Module**.

It is the physical memory module installed in the motherboard's memory slots.

DIMMs provide the server with main memory used by the CPU and operating system.

Important DIMM characteristics include:

- Memory generation, such as DDR4 or DDR5.
- Capacity.
- Data rate.
- ECC support.
- Rank configuration.
- Registered or unbuffered design.

The installed DIMMs must be compatible with the CPU and motherboard.

## **Q16. What are the different types of DIMMs used in servers?**

**Answer:**

Important DIMM types include:

**1. UDIMM – Unbuffered DIMM**

- Does not contain a register to buffer command and address signals.
- Has a simpler memory interface.
- Commonly used in desktops and some entry-level servers.
- ECC UDIMMs are available on supported platforms.

**2. RDIMM – Registered DIMM**

- Contains a register that buffers command and address signals.
- Reduces the electrical load on the memory controller.
- Commonly used in enterprise servers.
- Supports larger memory configurations on compatible platforms.

**3. LRDIMM – Load-Reduced DIMM**

- Uses memory-buffering technology to reduce the electrical load on the memory bus.
- Supports higher memory capacities on compatible platforms.
- Commonly used in servers requiring large memory configurations.

| Feature         | UDIMM                                     | RDIMM                              | LRDIMM                                       |
| --------------- | ----------------------------------------- | ---------------------------------- | -------------------------------------------- |
| Full form       | Unbuffered DIMM                           | Registered DIMM                    | Load-Reduced DIMM                            |
| Buffering       | No register for command/address buffering | Registered command/address signals | Additional buffering, including data signals |
| Electrical load | Higher compared with registered designs   | Reduced                            | Further reduced                              |
| Common usage    | Desktops and some entry servers           | Enterprise servers                 | High-capacity enterprise servers             |

DIMM types must be supported by the CPU and motherboard. RDIMM and LRDIMM modules generally cannot be mixed in the same memory configuration.

## **Q17. What is the difference between DDR3, DDR4 and DDR5?**

**Answer:**

DDR stands for **Double Data Rate**.

DDR generations represent different memory technologies with improvements in speed, bandwidth, capacity support and power efficiency.

| Feature                           | DDR3                   | DDR4                        | DDR5                                    |
| --------------------------------- | ---------------------- | --------------------------- | --------------------------------------- |
| Representative starting data rate | 800 MT/s               | 1600 MT/s                   | 4800 MT/s                               |
| Typical operating voltage         | 1.5 V                  | 1.2 V                       | 1.1 V                                   |
| Main improvement                  | Earlier DDR generation | Higher speed and efficiency | Higher bandwidth and capacity potential |
| Common usage                      | Older systems          | Previous-generation servers | Modern server platforms                 |

These are representative standard values, not the complete speed ranges of each generation.

DDR3, DDR4 and DDR5 DIMMs are physically and electrically different. They are not interchangeable.

The supported memory generation depends on the CPU and motherboard.

## **Q18. What is the difference between RAM and ROM?**

**Answer:**

**RAM – Random Access Memory**

- Temporary working memory.
- Volatile memory.
- Data is normally lost when power is removed.
- Stores programs and data currently being used by the system.

**ROM – Read Only Memory**

- Non-volatile memory.
- Retains stored information without power.
- Used for persistent instructions or firmware-related storage, depending on the implementation.

The main difference is that RAM is generally used as working memory, while ROM refers to non-volatile memory.

## **Q19. What is the difference between DRAM and SRAM?**

**Answer:**

**DRAM – Dynamic RAM**

- Stores data using capacitors.
- Requires periodic refreshing.
- Commonly used as system main memory.
- Has lower cost per bit than SRAM.

**SRAM – Static RAM**

- Uses a circuit that retains data while powered without periodic refresh.
- Faster and more expensive than DRAM.
- Commonly used for CPU cache memory.

| DRAM                         | SRAM                              |
| ---------------------------- | --------------------------------- |
| Requires periodic refresh    | Does not require periodic refresh |
| Commonly used as main memory | Commonly used as CPU cache        |
| Lower cost per bit           | Higher cost per bit               |
| Generally slower             | Generally faster                  |

## **Q20. What is the difference between PCI, PCI-X and PCIe?**

**Answer:**

**PCI – Peripheral Component Interconnect**

- An older parallel expansion bus.
- Used to connect devices such as network and storage cards.
- Devices shared the bus.

**PCI-X – PCI Extended**

- An extension of the traditional PCI bus.
- Provided higher bandwidth than earlier PCI implementations.
- Mainly associated with older server platforms.

**PCIe – PCI Express**

- A high-speed serial expansion interface.
- Uses dedicated point-to-point links.
- Supports multiple lanes.
- Used in modern servers for NVMe SSDs, GPUs, NICs and HBAs.

| Feature           | PCI                 | PCI-X                 | PCIe                  |
| ----------------- | ------------------- | --------------------- | --------------------- |
| Technology        | Parallel bus        | Extended parallel bus | Serial point-to-point |
| Connectivity      | Shared bus          | Shared bus            | Dedicated links       |
| Lane architecture | No PCIe-style lanes | No PCIe-style lanes   | Multiple lanes        |
| Usage             | Legacy systems      | Older servers         | Modern servers        |

## **Q21. What is PCIe? Explain its architecture.**

**Answer:**

PCIe stands for **Peripheral Component Interconnect Express**.

It is a high-speed serial interface used to connect components such as NVMe SSDs, GPUs, NICs and storage controllers to a server.

Important PCIe components include:

- **Root Complex:** Connects the CPU and memory subsystem to PCIe devices.
- **Root Port:** Provides a PCIe connection from the Root Complex.
- **PCIe Switch:** Allows multiple PCIe devices to communicate through a shared upstream connection.
- **Endpoint:** A PCIe device such as an NVMe SSD or NIC.
- **PCIe Link:** The communication connection between two PCIe components.
- **PCIe Lane:** A full-duplex communication path consisting of transmit and receive differential pairs.

PCIe uses a point-to-point architecture rather than a traditional shared parallel bus.

## **Q22. What are PCIe lanes? Explain x1, x4, x8 and x16.**

**Answer:**

A PCIe lane is a communication path between two PCIe devices.

Each lane contains:

- One transmit differential pair.
- One receive differential pair.

This allows simultaneous communication in both directions.

Common lane configurations include:

- x1 = 1 lane.
- x4 = 4 lanes.
- x8 = 8 lanes.
- x16 = 16 lanes.

More lanes generally provide higher bandwidth.

**Example:**

An NVMe SSD commonly uses a PCIe x4 connection, while a GPU may use a PCIe x16 connection.

## **Q23. What are PCIe generations? Explain their transfer rates.**

**Answer:**

PCIe generations define improvements in the data-transfer rate of the interface.

Each new generation increases the transfer rate per lane.

| PCIe Generation | Raw Transfer Rate per Lane |
| --------------- | -------------------------- |
| PCIe Gen1       | 2.5 GT/s                   |
| PCIe Gen2       | 5 GT/s                     |
| PCIe Gen3       | 8 GT/s                     |
| PCIe Gen4       | 16 GT/s                    |
| PCIe Gen5       | 32 GT/s                    |
| PCIe Gen6       | 64 GT/s                    |
| PCIe Gen7       | 128 GT/s                   |

Important points:

- GT/s means Giga Transfers per second.
- GB/s means Gigabytes per second.
- Transfer rate and usable data bandwidth are not the same.
- Encoding and protocol overhead affect usable data bandwidth.
- PCIe Gen1 and Gen2 use 8b/10b encoding.
- PCIe Gen3, Gen4 and Gen5 use 128b/130b encoding.
- PCIe Gen6 and Gen7 use PAM4 signalling and Flit-based operation.

PCIe 7.0 defines a raw transfer rate of 128 GT/s per lane.

## **Q24. What is the difference between GT/s and GB/s in PCIe?**

**Answer:**

**GT/s – Giga Transfers per Second**

- Measures the number of transfers performed per second on a PCIe lane.
- Represents the raw transfer rate.

**GB/s – Gigabytes per Second**

- Measures the amount of data transferred per second.
- Represents bandwidth.

GT/s cannot be directly treated as GB/s because encoding and protocol overhead affect usable data bandwidth.

## **Q25. Is a PCIe Gen5 x4 device compatible with a PCIe Gen4 x4 slot?**

**Answer:**

PCIe is designed to support backward compatibility.

A PCIe Gen5 device can generally operate in a compatible Gen4 slot, but it will operate at the highest generation and lane width supported by both sides.

For example, a Gen5 x4 device connected to a Gen4 x4 slot will operate at Gen4 x4, assuming the platform supports the connection.

Actual compatibility also depends on the motherboard, CPU, firmware and physical connector.

## **Q26. What is PCIe bifurcation?**

**Answer:**

PCIe bifurcation is the process of splitting a wider PCIe link into multiple smaller links.

For example, a PCIe x16 link may be configured as:

- x8 + x8.
- x8 + x4 + x4.
- x4 + x4 + x4 + x4.

It allows multiple PCIe devices to use lanes from a wider PCIe connection.

Bifurcation support depends on the CPU, motherboard, BIOS/UEFI and PCIe slot configuration.

# **SECTION 2 — BIOS, FIRMWARE AND LOGIC**

## **Q27. What is BIOS? What is its role in a server?**

**Answer:**

BIOS stands for **Basic Input/Output System**.

It is firmware responsible for initializing the server's hardware and starting the boot process.

When the server is powered ON, BIOS performs hardware initialization and POST.

Its responsibilities include:

- Initializing supported hardware.
- Performing POST.
- Detecting installed hardware.
- Applying hardware configuration.
- Identifying available boot devices.
- Selecting the configured boot device.
- Starting the operating-system bootloader.

BIOS is one of the first firmware components involved in server startup.

## **Q28. What is UEFI? How is it different from Legacy BIOS?**

**Answer:**

UEFI stands for **Unified Extensible Firmware Interface**.

It is a modern firmware interface designed to provide more advanced hardware initialization and boot capabilities than traditional Legacy BIOS.

| Legacy BIOS                              | UEFI                                  |
| ---------------------------------------- | ------------------------------------- |
| Traditional firmware interface           | Modern firmware interface             |
| Commonly uses MBR booting                | Commonly used with GPT booting        |
| Uses legacy boot code                    | Loads EFI boot applications           |
| More limited preboot environment         | Supports a richer preboot environment |
| Limited support for modern boot features | Supports features such as Secure Boot |
| Older platform boot architecture         | Common in modern servers              |

UEFI can load an operating-system boot application from the EFI System Partition (ESP).

**Important:** MBR and GPT are partitioning schemes, while BIOS and UEFI are firmware boot interfaces. They are related but are not the same thing.

## **Q29. What is POST? Explain its role during server startup.**

**Answer:**

POST stands for **Power-On Self-Test**.

It is a set of hardware initialization and diagnostic operations performed during server startup.

POST checks whether important hardware components can be initialized correctly.

Examples include:

- CPU.
- RAM.
- Motherboard.
- Storage devices.
- PCIe devices.
- Other platform components.

If a critical component fails, the server may stop during startup and report a POST error, diagnostic message or code.

The exact POST code meanings depend on the server manufacturer and model.

## **Q30. What is CMOS? What is the role of the CMOS battery?**

**Answer:**

CMOS traditionally refers to the memory and circuitry associated with retaining certain system configuration information.

The CMOS battery provides backup power for the real-time clock and supported configuration-retention circuitry when the server is disconnected from its main power source.

Possible symptoms of a weak or failed battery include:

- Date and time resetting.
- RTC-related warnings.
- Loss of configuration on platforms that depend on battery-backed retention.

Modern platforms may store most BIOS/UEFI settings in non-volatile memory. Therefore, not every platform loses all firmware settings when the CMOS battery fails.

## **Q31. What is firmware?**

**Answer:**

Firmware is low-level code stored in non-volatile memory associated with a hardware device.

It controls or implements the internal functionality of that device.

Examples include:

- BIOS/UEFI firmware.
- BMC firmware.
- SSD firmware.
- NIC firmware.
- RAID controller firmware.
- HBA firmware.
- CPLD programming image.

Firmware allows hardware components to perform their intended operations.

## **Q32. What is the difference between firmware, software and a device driver?**

**Answer:**

**Firmware:**

Low-level code stored in a hardware component that controls or implements its internal functionality.

**Software:**

Programs and applications that run on a computing system to perform tasks.

**Device Driver:**

Software that allows the operating system to communicate with and control a hardware device.

| Firmware                                      | Software                             | Device Driver                      |
| --------------------------------------------- | ------------------------------------ | ---------------------------------- |
| Stored in device non-volatile memory          | Stored on system storage             | Installed in the OS                |
| Controls device behavior                      | Performs application or system tasks | Enables OS-to-device communication |
| Runs within or is executed by device hardware | Runs on the host system              | Runs within the OS environment     |

**Example:**

An SSD contains firmware that manages its internal operations. Linux uses an NVMe driver to communicate with the SSD. Applications access storage through the operating system.

## **Q33. Where is firmware stored in a server?**

**Answer:**

Firmware is stored in non-volatile memory associated with the respective hardware component.

Examples:

| Component             | Firmware Storage                                                    |
| --------------------- | ------------------------------------------------------------------- |
| Motherboard BIOS/UEFI | Non-volatile firmware flash memory                                  |
| BMC                   | Non-volatile memory associated with the BMC                         |
| SSD                   | Internal flash memory                                               |
| NIC                   | Flash memory on the adapter                                         |
| RAID Controller       | Controller firmware storage                                         |
| HBA                   | Adapter firmware storage                                            |
| CPLD                  | Non-volatile configuration memory or supported programmable storage |

The exact storage technology depends on the component design.

## **Q34. What is DediProg? Why is it used?**

**Answer:**

DediProg is a manufacturer of flash-memory programming tools.

Its programmers can be used to program supported SPI flash devices, including SPI flash memory soldered onto a motherboard.

It is used for:

- BIOS flash programming.
- Firmware recovery.
- Motherboard development.
- Manufacturing and repair.

The programmer must support the target flash chip, and the motherboard must support the required ISP connection.

## **Q35. What is a CPLD? What is its role in a server?**

**Answer:**

CPLD stands for **Complex Programmable Logic Device**.

It is a programmable logic device installed on the server motherboard.

It performs platform-level control and logic functions.

Depending on the server design, it may help manage:

- Power-control signals.
- Hardware sequencing.
- Reset signals.
- Sensor-related control.
- Board-level monitoring and control functions.
- Coordination of platform control signals.

It works as part of the server's low-level hardware-control architecture.

## **Q36. What is the difference between a BMC and a CPLD?**

**Answer:**

A BMC and CPLD are different hardware components with different responsibilities.

**BMC:**

- Dedicated management controller.
- Runs its own management firmware.
- Provides remote hardware monitoring and management.
- Supports functions such as sensor monitoring, power control and remote console.

**CPLD:**

- Programmable logic device.
- Implements platform-level digital control logic.
- Can manage signals related to power sequencing, reset and hardware control.

| BMC                                        | CPLD                                        |
| ------------------------------------------ | ------------------------------------------- |
| Management controller                      | Programmable logic device                   |
| Runs management firmware                   | Implements programmed logic                 |
| Provides remote monitoring and management  | Performs platform-level control functions   |
| Communicates through management interfaces | Interfaces with motherboard control signals |

## **Q37. What is the difference between a soft reset, hard reset and power cycle?**

**Answer:**

**Soft Reset:**

- Restarts a component or controller without necessarily removing its power.
- Example: BMC reset.

**Hard Reset:**

- Uses a hardware reset mechanism to restart a component or system.
- The exact behavior depends on the platform.

**Power Cycle:**

- Removes and restores power to the system or component according to the supported power-control process.
- Commonly used when a full restart is required.

The reset requirement for a firmware update depends on the component and server design.

# **SECTION 3 — OUT-OF-BAND MANAGEMENT**

## **Q38. What is a BMC? Explain its responsibilities.**

**Answer:**

BMC stands for **Baseboard Management Controller**.

It is a dedicated management controller embedded in the server motherboard.

It provides out-of-band management capabilities.

Its responsibilities include:

- Monitoring hardware health.
- Reading sensor information.
- Monitoring temperature, fan speed and voltage.
- Recording system events.
- Controlling supported server power operations.
- Providing remote console access.
- Supporting firmware and hardware management operations.
- Providing hardware inventory information.

The BMC can perform supported management tasks independently of the host operating system.

For example, even if the server's operating system is not booting, an engineer may still access the BMC to inspect sensors and system event logs.

## **Q39. How does a BMC communicate with server components?**

**Answer:**

The BMC is a separate management processor with its own firmware and management interfaces.

It communicates with supported motherboard components through management buses, sensor interfaces and platform-specific sideband connections.

It can obtain information such as:

- CPU and memory status.
- Temperature readings.
- Fan speed.
- Power supply health.
- Hardware events.

The BMC also provides a dedicated or shared management network interface, depending on the server design.

For basic out-of-band management functions, the BMC does not require the host operating system to be running.

## **Q40. What is the difference between in-band and out-of-band management?**

**Answer:**

**In-Band Management:**

Management operations are performed through the host operating system or host-side management interface.

Examples:

- SSH into the server.
- Execute Linux commands.
- Run local hardware-management utilities.

**Out-of-Band Management:**

Management operations are performed through the BMC's management interface independently of the host operating system.

Examples:

- Accessing the remote console.
- Checking hardware sensors.
- Performing supported power operations.
- Viewing system event logs.

| In-Band                          | Out-of-Band                          |
| -------------------------------- | ------------------------------------ |
| Uses host-side management access | Uses BMC management connectivity     |
| Commonly depends on the OS       | Can work without the host OS running |
| Uses host network and software   | Uses BMC management network          |
| Example: SSH                     | Example: IPMI or Redfish through BMC |

## **Q41. What is IPMI? What is its relationship with the BMC?**

**Answer:**

IPMI stands for **Intelligent Platform Management Interface**.

It is a standardized interface and protocol for managing and monitoring server hardware.

The BMC is the management controller that implements supported platform-management functionality.

IPMI provides a way for management tools to communicate with the BMC and perform operations.

For example, using `ipmitool`, an engineer can:

- Check server chassis status.
- Read sensor values.
- Read system event logs.
- Perform power operations.
- Check BMC information.
- Configure supported BMC LAN settings.

Remember:

- BMC = Management controller.
- IPMI = Management interface/protocol.
- ipmitool = Utility used to interact with IPMI functionality.

## **Q42. What is ipmitool?**

**Answer:**

`ipmitool` is a command-line utility used to communicate with an IPMI-enabled BMC.

It is used for:

- Checking server power status.
- Performing supported power operations.
- Reading sensor information.
- Reading the System Event Log.
- Checking BMC information.
- Checking supported BMC network configuration.

It can be used locally through the host or remotely through the BMC network.

## **Q43. What are the important ipmitool commands used in server management?**

**Answer:**

The following are commonly used `ipmitool` commands.

**1. Check chassis status**

```
ipmitool chassis status
```

Displays chassis and power-related status.

**2. Check server power status**

```
ipmitool chassis power status
```

**3. Power ON the server**

```
ipmitool chassis power on
```

**4. Power OFF the server**

```
ipmitool chassis power off
```

**5. Power cycle the server**

```
ipmitool chassis power cycle
```

A power cycle can interrupt the operating system and workload.

**6. View sensor information**

```
ipmitool sensor list
```

**7. View available sensor data records**

```
ipmitool sdr list
```

**8. View System Event Log**

```
ipmitool sel list
```

**9. Check BMC information**

```
ipmitool mc info
```

**10. Reset the BMC**

```
ipmitool mc reset cold
```

**11. View BMC LAN configuration**

```
ipmitool lan print 1
```

**12. Configure the BMC IP address**

```
ipmitool lan set 1 ipaddr <IP_ADDRESS>
```

**13. Configure the BMC subnet mask**

```
ipmitool lan set 1 netmask <SUBNET_MASK>
```

The LAN channel number can differ by platform. Confirm the correct channel before changing its configuration.

## **Q44. What are sensors and SEL in a BMC?**

**Answer:**

**Sensors:**

Sensors provide hardware health and environmental information.

Examples:

- CPU temperature.
- System temperature.
- Fan speed.
- Voltage.
- PSU status.

Command:

```
ipmitool sensor list
```

**SEL – System Event Log:**

SEL stores hardware and platform-related events.

Examples:

- Temperature threshold exceeded.
- Fan failure.
- PSU failure.
- Memory-related events.
- Voltage-related events.

Command:

```
ipmitool sel list
```

SEL information is useful during server troubleshooting because it provides recorded hardware-related events.

## **Q45. How do you access a BMC remotely using ipmitool?**

**Answer:**

A BMC can be accessed remotely using IPMI over LAN.

The common command is:

```
ipmitool -I lanplus -H <BMC_IP> -U <USERNAME> -a chassis status
```

Where:

- `-I lanplus` selects the IPMI LAN Plus interface.
- `-H` specifies the BMC IP address.
- `-U` specifies the username.
- `-a` prompts for the password.
- `chassis status` retrieves chassis information.

The workstation must have network connectivity to the BMC, and the BMC must allow the required IPMI access.

## **Q46. What is Redfish?**

**Answer:**

Redfish is a RESTful API standard designed for managing and monitoring servers and data-center hardware.

It uses HTTP-based communication and JSON-formatted data.

It is used by management software to remotely monitor and manage server hardware, including health information, sensors, power operations and system inventory.

## **Q47. What is the difference between IPMI and Redfish?**

**Answer:**

| IPMI                                      | Redfish                                       |
| ----------------------------------------- | --------------------------------------------- |
| Traditional platform-management interface | Modern RESTful management API                 |
| Commonly used through IPMI commands       | Commonly used through HTTP requests           |
| Often used with `ipmitool`                | Used with cURL, Postman and API clients       |
| Traditional command structure             | HTTP methods and JSON                         |
| Common in existing server environments    | Common in modern server-management interfaces |

Both can provide hardware-management functionality, depending on the platform's supported implementation.

# **SECTION 4 — PRACTICAL SERVER VALIDATION QUESTIONS**

## **Q48. A physical server is not powering ON. How would you troubleshoot it?**

**Answer:**

I would follow a systematic troubleshooting approach.

**Step 1 – Check external power**

- Verify the power cable.
- Check the electrical source and PDU.
- Check whether PSU input power is available.

**Step 2 – Check PSU status**

- Inspect PSU LEDs.
- Check PSU health and redundancy status.
- Check for PSU alarms.

**Step 3 – Check BMC access**

- Verify whether the BMC is reachable.
- Check chassis power status.
- Read supported power and temperature sensors.

**Step 4 – Check system events**

- Review the SEL.
- Look for PSU, voltage or hardware-related errors.

**Step 5 – Check server hardware**

- Follow the vendor's service procedure.
- Inspect motherboard and power connections.

**Step 6 – Reproduce and document**

- Record the original condition.
- Perform only authorized corrective actions.
- Verify whether the server powers ON successfully.

## **Q49. A server powers ON but does not complete POST. How would you investigate?**

**Answer:**

I would first identify where the startup process stops.

1. Check the BMC console or remote console.
2. Record the displayed POST code or error.
3. Review the SEL.
4. Check CPU and memory status.
5. Check BIOS/UEFI hardware initialization messages.
6. Verify recently installed or changed hardware.
7. Isolate the suspected component using the vendor's troubleshooting procedure.
8. Verify the server completes POST after the corrective action.

For example, if the POST error indicates a memory initialization problem, I would check DIMM status, memory population order, supported memory configuration and CPU memory-channel connectivity.

## **Q50. A newly installed PCIe card is not detected by the server. How would you troubleshoot it?**

**Answer:**

I would investigate the issue in stages.

**1. Physical Installation**

- Check whether the card is properly seated.
- Verify the PCIe slot and card condition.
- Check required auxiliary power, if applicable.

**2. Platform Configuration**

- Check whether the PCIe slot is enabled in BIOS/UEFI.
- Verify platform and card compatibility.
- Check supported slot and lane configuration.

**3. Hardware Detection**

- Check BMC hardware inventory.
- Check BIOS/UEFI device information.
- Use Linux `lspci` after the operating system boots.

**4. Firmware and Driver**

- Check the card firmware.
- Check whether the required operating-system driver is available.
- Review kernel and system logs.

**5. Isolation**

- Test a supported alternate slot or known-good compatible card when appropriate.
- Compare the result.
- Record evidence and report the root cause.

## **Q51. A server's BMC is reachable, but the host operating system is not booting. What would you do?**

**Answer:**

BMC availability and host OS availability are separate.

I would use the BMC to investigate the host without depending on the operating system.

1. Check chassis power status.
2. Open the remote console.
3. Observe the POST sequence.
4. Record the POST code or error message.
5. Check sensor information.
6. Review the SEL.
7. Check BIOS/UEFI boot configuration.
8. Identify whether the problem is related to POST, boot-device detection, bootloader or operating-system loading.

This is one of the major benefits of out-of-band management.

## **Q52. A firmware update fails or is interrupted. What would you do?**

**Answer:**

I would first identify which component was being updated and whether the firmware update process completed any programming stage.

My approach would be:

1. Record the update method and firmware version.
2. Check the BMC, console and system logs for error information.
3. Verify whether the component is still detected.
4. Check the component's current firmware state using a supported method.
5. Check the vendor recovery procedure.
6. Use an approved recovery or reprogramming method if required.
7. Avoid repeated programming attempts without identifying the cause.
8. Verify the component's functionality and version after recovery.

The recovery procedure depends on the component and platform. Some components support firmware recovery through BMC or bootable utilities, while others may require external programming.

## **Q53. A server is reporting a memory initialization failure. How would you troubleshoot it?**

**Answer:**

I would investigate the memory configuration and hardware status.

1. Check the POST message and error code.
2. Review BMC sensor information and SEL.
3. Identify the affected DIMM.
4. Verify DIMM compatibility with the CPU and motherboard.
5. Check whether the DIMM is installed in the recommended slot.
6. Verify the memory population order.
7. Check the CPU socket and supported memory-channel configuration.
8. Test using a known-good compatible DIMM when authorized.
9. Verify that memory initialization completes successfully.

I would record the failed configuration and the result after isolation.

## **Q54. A server is reachable through BMC but remote console access is not working. How would you troubleshoot it?**

**Answer:**

I would check the management path separately from the host operating-system path.

1. Verify the BMC network connectivity.
2. Check whether the BMC web interface is accessible.
3. Verify user permissions for remote console access.
4. Check the BMC event logs and management service status.
5. Verify browser or remote-console compatibility.
6. Check whether the remote console service is enabled.
7. Restart the relevant management service or BMC only when permitted.
8. Verify remote console access again.

I would distinguish a BMC network problem from a remote-console service problem.

