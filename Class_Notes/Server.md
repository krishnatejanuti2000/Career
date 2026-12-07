# SUBJECT 3 — SERVERS
## Complete Interview Preparation Q&A

---

# 1. SERVER FUNDAMENTALS

### Q1. What is a physical server?

A physical server is a dedicated hardware system designed to provide services, resources, or applications to other computers called clients.

It generally contains:
- One or more CPUs.
- RAM.
- Storage devices.
- Power supply units.
- Network interfaces.
- Motherboard and firmware.
- Remote management hardware such as a BMC.

Servers are designed for continuous operation, reliability, scalability and centralized management.

**Example:** An enterprise server may host databases, virtual machines, applications or storage services.

### Q2. What is the difference between a server and a desktop computer?

| Server | Desktop |
|---|---|
| Designed for continuous operation | Generally designed for personal use |
| Supports enterprise workloads | Supports individual workloads |
| May have multiple CPU sockets | Commonly has one CPU socket |
| Supports larger memory configurations | Usually has smaller memory capacity |
| Often supports ECC memory | ECC support depends on the platform |
| May have redundant power supplies | Usually has a single PSU |
| Supports remote management through BMC | Usually has limited remote hardware management |
| Designed for high availability and reliability | Generally designed for everyday computing |

**Interview example:**

A desktop may be sufficient for one person's applications. A server can support multiple users, databases, virtual machines and enterprise workloads simultaneously.

### Q3. What are the different types of physical servers?

The three common physical server types are:

**1. Rack Server**
- Designed to be installed inside a server rack.
- Has a horizontal, rack-mountable form factor.
- Commonly available in 1U, 2U and 4U sizes.
- Used in data centers.

**2. Tower Server**
- Has a standalone tower-shaped cabinet.
- Similar in appearance to a desktop tower, but designed for server workloads.
- Suitable for small offices and environments without dedicated server racks.

**3. Blade Server**
- A compact server module installed inside a blade enclosure.
- Multiple blade servers can share enclosure-level resources.
- The enclosure may provide shared power, cooling and networking infrastructure.
- Used in environments requiring high-density computing.

### Q4. What is a server form factor? What is Rack Unit (U)?

A server form factor describes the physical size, shape and mounting design of a server.

Rack Unit (U) is the standard measurement used for equipment height in a server rack.

**1U = 1.75 inches = 44.45 mm.**

Examples:
- 1U server: 1.75 inches high.
- 2U server: 3.5 inches high.
- 4U server: 7 inches high.

A rack provides a structured arrangement for mounting servers, storage enclosures and networking equipment.

### Q5. What is the difference between JBOD and a Storage Array?

**JBOD** stands for Just a Bunch of Disks.

- It contains multiple physical drives in an enclosure.
- Drives may be presented individually to the host.
- It is commonly used to provide additional storage capacity.
- It does not necessarily provide RAID or advanced storage-management functionality.

**Storage Array:**
- A storage system containing multiple drives.
- Provides centralized storage management.
- May support RAID, logical volumes, snapshots, replication and other enterprise storage features.

**Main difference:** JBOD primarily provides drive capacity and connectivity, while a storage array provides managed storage services and functionality.

### Q6. What is a bare-metal server?

A bare-metal server is a physical server where the operating system or workload runs directly on the server hardware without a host virtualization layer.

For example, installing RHEL directly on a physical server and running applications on it is a bare-metal deployment.

It is different from running an operating system inside a virtual machine managed by a hypervisor.

---

# 2. PHYSICAL SERVER COMPONENTS AND ARCHITECTURE

### Q7. What is a server motherboard? What are its responsibilities?

The motherboard is the main circuit board of a server.

It provides the physical and electrical connectivity between the major hardware components.

It contains or connects:
- CPU sockets.
- RAM/DIMM slots.
- PCIe slots.
- Storage interfaces.
- Power connections.
- BIOS/UEFI firmware.
- BMC.
- CMOS battery.
- Various controllers and connectors.

**Example:** The CPU communicates with RAM and PCIe devices through the platform's motherboard and processor connectivity.

### Q8. Explain the major physical components of a server.

**CPU:** Executes instructions and performs processing.

**RAM:** Temporarily stores data and instructions being used by the CPU.

**Storage:** Stores operating systems, applications and user data.

**PSU:** Converts incoming AC power into regulated DC power required by server components.

**Motherboard:** Connects and coordinates the physical hardware components.

**Backplane:** Provides drive connectivity between drive bays and the server's storage controller or host interface.

**BMC:** Provides independent hardware monitoring and remote management.

**PCIe slots:** Allow installation of additional hardware such as network cards, HBAs, RAID controllers and other PCIe devices.

### Q9. What are drive bays and backplanes? How are they connected?

**Drive Bays:**

Drive bays are physical slots in a server where HDDs or SSDs are installed.

They allow drives to be inserted, removed and replaced.

**Backplane:**

A backplane is a circuit board located behind the drive bays.

It provides the electrical and data connectivity required to connect installed drives to the server.

Typical connectivity:

1. HDD or SSD is inserted into a drive bay.
2. The drive connects to the backplane.
3. The backplane connects to a suitable storage controller or host interface.
4. The server can communicate with the drive through that storage path.

Depending on the server design, the backplane may support SAS, SATA or NVMe connectivity.

**Important:** A backplane provides connectivity. It is not automatically a RAID controller.

### Q10. What are PCI slots and external ports in a server?

**PCIe slots** allow additional expansion cards to be installed.

Examples:
- HBA.
- RAID controller.
- Network interface card.
- GPU.
- Other PCIe expansion devices.

**External ports** provide physical connectivity to external devices.

Examples:
- USB ports.
- VGA or other display ports.
- Ethernet/network ports.
- Serial management ports on supported platforms.

The exact ports available depend on the server model.

### Q11. Explain the connectivity between the major server components.

A simplified server architecture works like this:

1. The PSU supplies regulated DC power to the motherboard and other components.
2. The CPU executes instructions.
3. RAM stores the data and instructions currently required by the CPU.
4. Storage devices hold persistent data.
5. Drives communicate through a suitable storage interface, backplane and controller or host path.
6. PCIe provides connectivity for expansion devices.
7. BIOS/UEFI initializes platform hardware during startup.
8. The BMC independently monitors and manages supported hardware functions.

A server engineer should understand not only what each component does, but also how the components communicate.

---

# 3. CPU ARCHITECTURE

### Q12. What is a CPU? Explain ALU, Control Unit and Registers.

CPU stands for Central Processing Unit.

It is the main processing component of a computer. It executes instructions, performs calculations and controls processing operations.

Its basic functional components include:

**1. ALU — Arithmetic Logic Unit**
- Performs arithmetic operations.
- Performs logical operations.
- Examples: addition, subtraction and comparisons.

**2. Control Unit**
- Controls the execution of instructions.
- Coordinates operations within the CPU.
- Directs the movement of data between processing components.

**3. Registers**
- Very small and very fast storage locations inside the CPU.
- Hold data, instructions and intermediate results currently required for processing.

### Q13. What is the difference between a CPU core and a thread?

**CPU Core:**

A core is a physical processing unit inside a CPU.

Each core can execute instructions independently.

**Thread:**

A hardware thread is a logical execution context supported by a CPU core.

Technologies such as Intel Hyper-Threading and AMD SMT allow one physical core to support multiple hardware threads.

**Example:**

A CPU with 4 physical cores and 8 hardware threads can expose 8 logical processors to the operating system.

Remember:
- Core = physical processing unit.
- Thread = logical execution context.

### Q14. What is a CPU socket? What is the difference between single-socket and multi-socket servers?

A CPU socket is the physical and electrical interface on the motherboard where a processor is installed.

**Single-socket server:**
- Contains one CPU socket.
- Supports one installed processor.
- Suitable for workloads supported by that platform's available resources.

**Multi-socket server:**
- Contains two or more CPU sockets.
- Supports multiple physical processors.
- Provides additional processing and memory capacity, depending on the platform.

In multi-socket systems, processors communicate through high-speed inter-socket links.

For example, supported Intel platforms use Intel Ultra Path Interconnect (UPI), while AMD platforms use Infinity Fabric-based interconnect technology.

The processors and operating system coordinate access to memory and other system resources.

### Q15. What is the difference between a CPU and a GPU?

| CPU | GPU |
|---|---|
| Designed for general-purpose processing | Designed for highly parallel processing |
| Usually has fewer, more powerful cores | Usually has many smaller processing units |
| Good at sequential and varied workloads | Good at performing many similar operations simultaneously |
| Handles OS and application instructions | Accelerates parallel workloads |
| Used in general computing and servers | Used in AI, graphics and scientific computing |

**Example:**

A CPU handles general operating-system and application processing. A GPU accelerates highly parallel workloads such as AI model training and graphics processing.

### Q16. What is the difference between a microprocessor and a microcontroller?

**Microprocessor:**
- Primarily contains the CPU processing unit.
- Generally requires external memory and other supporting components.
- Used in general-purpose computing systems.

Examples: Intel Core processors and AMD Ryzen processors.

**Microcontroller:**
- Integrates a CPU, RAM, ROM/Flash and I/O interfaces into a single chip.
- Designed for embedded applications.
- Used in appliances, automotive systems and IoT devices.

**Main difference:** A microprocessor is commonly used for general-purpose computing, while a microcontroller is designed to control specific embedded functions.

---

# 4. MEMORY ARCHITECTURE

### Q17. What is the difference between RAM and ROM?

**RAM — Random Access Memory**
- Temporary working memory.
- Volatile memory.
- Data is normally lost when power is removed.
- Stores data and instructions currently being used by the system.

**ROM — Read Only Memory**
- Non-volatile memory.
- Retains stored information without power.
- Used to store firmware or other persistent instructions, depending on the implementation.

**Example:** RAM holds operating-system data while the server is running. Firmware is stored in non-volatile memory.

### Q18. What is the difference between DRAM and SRAM?

**DRAM — Dynamic RAM**
- Stores data using capacitors.
- Requires periodic refreshing.
- Generally slower and less expensive than SRAM.
- Commonly used as system main memory.

**SRAM — Static RAM**
- Does not require periodic refreshing in the same way as DRAM.
- Faster and more expensive.
- Commonly used for CPU cache memory.

| DRAM | SRAM |
|---|---|
| Requires refresh | Does not require periodic refresh |
| Slower | Faster |
| Lower cost per bit | Higher cost per bit |
| Used as main memory | Commonly used as cache |

### Q19. What is CPU cache memory? Explain L1, L2 and L3.

Cache is high-speed memory located inside or very close to the CPU.

It stores frequently used instructions and data so the CPU can access them faster than retrieving them from RAM.

**L1 Cache:**
- Smallest and generally fastest cache.
- Located within a CPU core.
- Commonly separated into instruction and data caches.

**L2 Cache:**
- Larger than L1.
- Usually slower than L1.
- Commonly dedicated to a core, depending on the CPU architecture.

**L3 Cache:**
- Larger than L1 and L2.
- Usually slower than L1 and L2.
- Commonly shared among multiple CPU cores.

Typical hierarchy:

L1 → L2 → L3 → RAM → Storage

The exact cache sizes and sharing arrangements depend on the CPU model.

### Q20. What is the difference between DDR3, DDR4 and DDR5?

DDR stands for Double Data Rate.

DDR generations represent different memory technologies with improvements in speed, capacity support and power efficiency.

| Feature | DDR3 | DDR4 | DDR5 |
|---|---|---|---|
| Introduction period | Around 2007 | Around 2014 | Around 2020 |
| Common starting data rate | 800 MT/s | 1600 MT/s | 4800 MT/s |
| Typical operating voltage | 1.5 V | 1.2 V | 1.1 V |
| Main improvement | Earlier DDR generation | Higher speed and efficiency | Higher bandwidth and capacity potential |

These are representative values, not the complete speed range of every module.

**Important:** DDR3, DDR4 and DDR5 DIMMs are not interchangeable. The motherboard and CPU must support the memory generation being installed.

### Q21. What is a DIMM? Explain basic server memory population.

DIMM stands for Dual Inline Memory Module.

It is the physical memory module installed in the motherboard's memory slots.

In a server, memory population means installing DIMMs according to the platform's supported configuration.

Important checks include:

- Supported DIMM type.
- Supported memory capacity.
- Supported memory speed.
- Correct memory slot.
- CPU-to-memory channel association.
- Recommended population order.
- Compatibility between installed modules.

**Example:** In a multi-socket server, DIMMs may need to be installed in the memory slots associated with each populated CPU. Leaving one CPU's memory channels unpopulated can affect memory capacity and performance.

Always follow the server manufacturer's memory population guide.

---

# 5. POWER SUPPLY AND SERVER STORAGE COMPONENTS

### Q22. What is a PSU? Explain AC vs DC.

PSU stands for Power Supply Unit.

It supplies electrical power to the server's components.

The PSU takes AC power from the electrical supply and converts it into regulated DC power required by server components.

**AC — Alternating Current**
- Direction of current changes periodically.
- Supplied by the electrical power source.

**DC — Direct Current**
- Flows in one direction.
- Used by server electronic components.

Typical power path:

AC power source → PSU → Regulated DC outputs → Motherboard, CPU, storage and other components.

Enterprise servers may use redundant PSUs.

For example, in a redundant power configuration, one PSU can continue supplying the required power if another PSU fails, provided the server's redundancy design and load conditions support it.

### Q23. What is the difference between a server backplane and a JBOD enclosure?

**Backplane:**
- A circuit board providing drive connectivity.
- Located behind the drive bays in a server or storage enclosure.
- Connects installed drives to a controller or host interface.

**JBOD Enclosure:**
- A physical enclosure containing multiple drive slots.
- Provides additional drive capacity.
- Connects to a server or storage system through a suitable external storage interface.

A backplane is a connectivity component. A JBOD is a storage enclosure containing drives.

---

# 6. PCI AND PCIe ARCHITECTURE

### Q24. What is the difference between PCI, PCI-X and PCIe?

**PCI — Peripheral Component Interconnect**
- An older parallel expansion bus.
- Used to connect devices such as network and storage cards.

**PCI-X — PCI Extended**
- An extension of the traditional PCI bus.
- Provided higher bandwidth than earlier PCI implementations.
- Mainly associated with older server platforms.

**PCIe — PCI Express**
- A high-speed serial expansion interface.
- Uses dedicated point-to-point links.
- Supports multiple lanes.
- Used in modern servers for NVMe drives, GPUs, NICs and HBAs.

| Feature | PCI | PCI-X | PCIe |
|---|---|---|---|
| Technology | Parallel bus | Extended parallel bus | Serial point-to-point |
| Performance | Older/lower | Higher than earlier PCI | Higher and scalable |
| Lane architecture | Shared bus | Shared bus | Multiple dedicated lanes |
| Usage | Legacy systems | Older servers | Modern servers |

### Q25. What are PCIe generations? Explain their speed differences.

PCIe generations increase the data-transfer rate per lane.

Representative transfer rates:

| Generation | Transfer rate |
|---|---:|
| PCIe Gen1 | 2.5 GT/s |
| PCIe Gen2 | 5 GT/s |
| PCIe Gen3 | 8 GT/s |
| PCIe Gen4 | 16 GT/s |
| PCIe Gen5 | 32 GT/s |
| PCIe Gen6 | 64 GT/s |

Approximate theoretical bandwidth per lane, per direction:

| Generation | Approximate bandwidth |
|---|---:|
| Gen1 | 250 MB/s |
| Gen2 | 500 MB/s |
| Gen3 | 1 GB/s |
| Gen4 | 2 GB/s |
| Gen5 | 4 GB/s |
| Gen6 | 8 GB/s |

These are rounded reference values. Actual usable payload bandwidth depends on encoding, protocol overhead and implementation.

Remember:
- GT/s means Giga Transfers per second.
- GB/s means Gigabytes per second.
- Transfer rate and usable data bandwidth are not the same measurement.

### Q26. What are PCIe lanes? Explain x1, x4, x8 and x16.

A PCIe lane is a communication path between two PCIe devices.

A lane contains transmit and receive communication paths, allowing simultaneous communication in both directions.

Common lane configurations:

- x1 = 1 lane.
- x4 = 4 lanes.
- x8 = 8 lanes.
- x16 = 16 lanes.

More lanes generally provide higher bandwidth.

**Example:**

A PCIe Gen4 x4 device has four Gen4 lanes.

Its approximate theoretical bandwidth is:

2 GB/s × 4 = 8 GB/s per direction.

PCIe connectivity commonly comes from CPU-provided lanes or platform chipset connectivity, depending on the motherboard design.

**Practical example:** An NVMe SSD may connect through a PCIe x4 interface, while a GPU may use a wider link such as x16.

---

# 7. FIRMWARE FUNDAMENTALS

### Q27. What is firmware? What is the difference between firmware, software and a device driver?

**Firmware:**

Firmware is low-level code stored in non-volatile memory within a hardware device. It controls or implements the device's basic functionality.

**Software:**

Software is a broader category of programs and applications used to perform tasks.

**Device Driver:**

A device driver is software that allows an operating system to communicate with and control a hardware device.

| Firmware | Software | Device Driver |
|---|---|---|
| Embedded in a hardware device | Runs on a computing system | Runs as part of the OS environment |
| Controls device behavior | Performs application or system tasks | Enables OS-to-device communication |
| Stored in device non-volatile memory | Stored on system storage | Installed in the OS |

**Example:**

An SSD has firmware that manages its internal operation. Linux uses an NVMe driver to communicate with the SSD. Applications use the storage through the operating system.

### Q28. Where is firmware stored? What happens during a firmware upgrade?

Firmware is generally stored in non-volatile memory associated with the hardware component.

Examples:

- BIOS/UEFI firmware on the motherboard.
- BMC firmware in the BMC's storage.
- SSD firmware in the SSD.
- NIC firmware in a network adapter.
- RAID controller firmware in the controller.
- CPLD firmware in the CPLD.

A firmware upgrade replaces or updates the existing firmware with a new version.

Possible reasons:
- Fix defects.
- Improve reliability.
- Add functionality.
- Improve compatibility.
- Address security issues.

Possible impacts:
- Device or component reset.
- Server reboot.
- Temporary loss of management connectivity.
- Temporary loss of access to a device.
- Changed hardware behavior.

Before an upgrade, an engineer should check the supported firmware version, release notes, compatibility, update procedure and recovery process.

**Important:** Not every firmware update requires a full server reboot. The reset requirement depends on the component and platform.

---

# 8. BIOS AND UEFI

### Q29. What is BIOS? What is its role in a server?

BIOS stands for Basic Input/Output System.

It is motherboard firmware responsible for initializing hardware and starting the boot process.

When the server is powered on, BIOS performs initial hardware checks and executes POST.

Its responsibilities include:
- Initializing supported hardware.
- Checking system components.
- Detecting configured boot devices.
- Applying hardware configuration.
- Selecting a boot device.
- Starting the operating-system bootloader.

BIOS is one of the first firmware components involved in the server startup process.

### Q30. What is POST? Explain the basic server power-on process.

POST stands for Power-On Self-Test.

It is a set of hardware initialization and diagnostic checks performed during system startup.

A simplified sequence is:

1. The server receives power.
2. The platform begins its power-on sequence.
3. The CPU begins executing firmware instructions.
4. BIOS/UEFI initializes and checks supported hardware.
5. POST checks are performed.
6. The system identifies and initializes boot devices.
7. The selected bootloader is started.
8. The operating system begins loading.

If a critical hardware initialization error occurs, the system may stop during POST or report an error.

**Example:** If the system cannot initialize memory correctly, it may fail to continue the boot process.

### Q31. What is the difference between BIOS and UEFI?

BIOS is the older firmware interface, while UEFI is the modern Unified Extensible Firmware Interface.

| BIOS | UEFI |
|---|---|
| Older firmware interface | Modern firmware interface |
| Commonly associated with MBR booting | Supports GPT booting |
| More limited boot environment | Supports richer boot applications |
| Generally has more limited boot capabilities | Supports more modern boot features |
| Older platform designs | Common in modern servers |

UEFI can load boot applications from the EFI System Partition (ESP).

**Important:** MBR and GPT describe partitioning schemes, while BIOS and UEFI describe firmware boot interfaces. They are related to boot configuration but are not the same thing.

### Q32. What is CMOS? What is the role of the CMOS battery?

CMOS traditionally refers to the memory and circuitry associated with retaining certain system configuration information.

The CMOS battery provides backup power for the real-time clock and supported firmware configuration retention when the server is disconnected from its main power source.

If the battery fails, possible symptoms include:
- Date and time resetting.
- Configuration information not being retained on platforms that depend on the battery for it.
- CMOS or RTC-related warnings.

The exact configuration-storage implementation depends on the motherboard platform.

### Q33. What are POST error codes? What BIOS configurations can an engineer check?

POST error codes help identify problems encountered during hardware initialization.

The exact meaning of a code depends on the server manufacturer and model.

Examples shown in the class notes include:

| Example code | Meaning in the class notes |
|---|---|
| 0000 | Time issue |
| 0003 | Battery low |
| 0006 | RAM failed |
| 000E | Drive failure |
| 8601 | BMC not responding |
| 8102 | USB port failed to initialize |
| 00D0 | SMART error |
| 0011 | Display memory test failed |
| 00FE | Processor missing microcode |
| 0160 | Thermal trip failure |

These are class-note examples, not universal POST-code definitions. Always check the server manufacturer's documentation.

Common BIOS/UEFI configuration operations include:
- Checking boot order and boot priority.
- Setting date and time.
- Discovering or checking hardware.
- Configuring virtualization settings.
- Checking BMC-related configuration.
- Configuring supported RAID, AHCI or storage modes.
- Checking UEFI/Legacy boot configuration.
- Enabling or disabling supported devices.

**Interview point:** BIOS settings can affect whether the operating system detects or boots from a particular device.

---

# 9. BMC — BASEBOARD MANAGEMENT CONTROLLER

### Q34. What is a BMC? What are its responsibilities?

BMC stands for Baseboard Management Controller.

It is a dedicated management controller embedded in the server motherboard.

It provides out-of-band management capabilities.

Its responsibilities include:
- Monitoring hardware health.
- Reading supported sensor information.
- Monitoring temperature, fan speed and voltage.
- Recording system events.
- Controlling server power operations.
- Providing remote console access on supported platforms.
- Supporting firmware and hardware management operations.

The BMC can perform supported management tasks independently of the host operating system.

**Example:** Even if the server's operating system is not booting, an engineer may still access the BMC to inspect sensors and system event logs.

### Q35. How does a BMC communicate with the CPU and other server components?

The BMC is a separate management processor with its own firmware and management interfaces.

It communicates with supported motherboard components through management buses, sensor interfaces and platform-specific sideband connections.

It can obtain information such as:
- CPU and memory status.
- Temperature readings.
- Fan speed.
- Power supply health.
- Hardware events.

The BMC also provides an out-of-band network interface or a shared management network interface, depending on the server design.

**Important:** The BMC does not need the host operating system to be running for basic out-of-band management functions.

### Q36. What are common BMC interfaces? Give examples of vendor-specific names.

Different server manufacturers use different names for their remote management systems.

| Vendor | Management interface |
|---|---|
| Dell | iDRAC |
| HPE | iLO |
| Cisco | CIMC |
| Lenovo | XClarity Controller |
| Supermicro | Supermicro BMC / IPMI interface |
| Inspur | iBMC |
| IBM | IMM on supported older platforms |

Common management capabilities include:
- Remote power operations.
- Remote console.
- Hardware monitoring.
- Sensor information.
- System event logs.
- Firmware management.
- Hardware inventory.

---

# 10. IPMI — INTELLIGENT PLATFORM MANAGEMENT INTERFACE

### Q37. What is IPMI? What is its relationship with the BMC?

IPMI stands for Intelligent Platform Management Interface.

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

**Remember:**
- BMC = management controller.
- IPMI = management interface/protocol.
- ipmitool = utility used to interact with IPMI functionality.

### Q38. What is the difference between in-band and out-of-band management?

**In-band management:**

Management commands are executed through the host operating system or host-side management interface.

Example:

Running an IPMI command locally on the server:

`ipmitool chassis status`

**Out-of-band management:**

Management commands are sent through the BMC's management network, independently of the host operating system.

Example:

An engineer sitting on a remote management workstation can communicate with the BMC's IP address.

`ipmitool -I lanplus -H <BMC_IP> -U <USERNAME> -a chassis status`

The `-a` option prompts for the password.

| In-band | Out-of-band |
|---|---|
| Uses host-side management access | Uses BMC management connectivity |
| Commonly executed through the OS | Can work without the host OS running |
| Depends on host-side access being available | Depends on BMC and its management network being available |

### Q39. What are the important IPMI commands used in server management?

The following are commonly used `ipmitool` commands.

**1. Check chassis status**

`ipmitool chassis status`

Displays chassis information and power-related status.

**2. Check power status**

`ipmitool chassis power status`

**3. Power on the server**

`ipmitool chassis power on`

**4. Power off the server**

`ipmitool chassis power off`

**5. Power cycle the server**

`ipmitool chassis power cycle`

A power cycle switches the server off and then back on. It can interrupt the operating system and workload.

**6. View sensor information**

`ipmitool sensor list`

**7. View System Event Log**

`ipmitool sel list`

**8. Check BMC information**

`ipmitool mc info`

**9. Reset the BMC**

`ipmitool mc reset cold`

**10. View BMC LAN configuration**

`ipmitool lan print 1`

**11. Configure the BMC IP address**

`ipmitool lan set 1 ipaddr <IP_ADDRESS>`

**12. Configure the BMC subnet mask**

`ipmitool lan set 1 netmask <SUBNET_MASK>`

The LAN channel number can differ by platform. Confirm the correct channel before changing its configuration.

### Q40. What are sensors and SEL? What is a BMC reset?

**Sensors:**

Sensors provide hardware health information.

Examples:
- CPU temperature.
- System temperature.
- Fan speed.
- Voltage.
- PSU status.

Command:

`ipmitool sensor list`

**SEL — System Event Log:**

SEL stores hardware and platform-related events.

Examples:
- Temperature threshold exceeded.
- Fan failure.
- PSU failure.
- Memory-related events.
- Voltage-related events.

Command:

`ipmitool sel list`

**BMC reset:**

A BMC reset restarts the management controller.

Command:

`ipmitool mc reset cold`

A BMC reset is different from a server power cycle.

- BMC reset restarts the management controller.
- Server power cycle interrupts and restarts the host platform.

A BMC reset may temporarily interrupt remote management access, but it does not ordinarily mean that the host itself has been powered off.

---

# 11. REDFISH MANAGEMENT

### Q41. What is Redfish?

Redfish is a RESTful API standard designed for managing and monitoring servers and data-center hardware.

It uses HTTP-based communication and JSON-formatted data.

It allows management software to perform operations such as:
- Reading server information.
- Checking hardware health.
- Monitoring sensors.
- Performing power operations.
- Reading BIOS configuration.
- Checking storage information.
- Accessing system inventory.

Redfish provides a modern API-based approach to server management.

### Q42. What is the difference between IPMI and Redfish?

| IPMI | Redfish |
|---|---|
| Traditional platform-management interface | Modern RESTful management API |
| Commonly used through IPMI commands | Commonly used through HTTP requests |
| Often used with `ipmitool` | Used with cURL, Postman and API clients |
| Traditional IPMI command structure | HTTP methods and JSON |
| Common in existing server environments | Common in modern server-management interfaces |

Both can provide hardware-management functionality, depending on the platform's supported implementation.

**Example:**
- IPMI: `ipmitool chassis status`
- Redfish: HTTP GET request to a Redfish System resource.

### Q43. Explain the HTTP methods used in Redfish.

Redfish uses HTTP methods to perform management operations.

| Method | Purpose | Example |
|---|---|---|
| GET | Retrieve information | Read server details |
| POST | Create a resource or execute an action | Perform a power operation |
| PUT | Replace an existing resource | Replace resource contents |
| PATCH | Update selected properties | Change supported BIOS settings |
| DELETE | Remove a resource | Remove a supported resource |

**Important distinction:**

- PUT generally replaces the resource representation.
- PATCH updates selected properties.
- POST is commonly used to execute Redfish actions, such as resetting a system.

The exact operations supported depend on the Redfish resource and BMC implementation.

### Q44. What is JSON? How does Redfish use it?

JSON stands for JavaScript Object Notation.

It is a structured data format used to exchange information between systems.

Example:

```json
{
  "Name": "Enterprise Server",
  "PowerState": "On",
  "Status": {
    "Health": "OK"
  }
}
```

When a client sends a request to a Redfish endpoint, the server returns a response that commonly contains JSON-formatted data.

A client can read properties such as:
- System name.
- Power state.
- Health status.
- Processor information.
- Memory information.
- Storage information.

### Q45. How do you use cURL and Postman to communicate with Redfish?

**cURL:**

cURL is a command-line utility used to send HTTP requests.

It can be executed from Linux or Windows terminals.

**Example 1 — Get Redfish version/root information**

```bash
curl -k -u '<USERNAME>' \
https://<BMC_IP>/redfish/v1/
```

**Example 2 — List available systems**

```bash
curl -k -u '<USERNAME>' \
https://<BMC_IP>/redfish/v1/Systems
```

**Example 3 — Get system information**

```bash
curl -k -u '<USERNAME>' \
https://<BMC_IP>/redfish/v1/Systems/<SYSTEM_ID>
```

**Example 4 — Check system power status**

```bash
curl -k -u '<USERNAME>' \
https://<BMC_IP>/redfish/v1/Systems/<SYSTEM_ID>
```

Check the returned `PowerState` property.

**Example 5 — Perform a system reset**

```bash
curl -k -u '<USERNAME>' \
-H 'Content-Type: application/json' \
-X POST \
-d '{"ResetType":"GracefulRestart"}' \
https://<BMC_IP>/redfish/v1/Systems/<SYSTEM_ID>/Actions/ComputerSystem.Reset
```

The supported ResetType values depend on the implementation.

**Example 6 — Read BIOS settings**

```bash
curl -k -u '<USERNAME>' \
https://<BMC_IP>/redfish/v1/Systems/<SYSTEM_ID>/Bios
```

**Example 7 — Read storage information**

```bash
curl -k -u '<USERNAME>' \
https://<BMC_IP>/redfish/v1/Systems/<SYSTEM_ID>/Storage
```

The exact resource paths and identifiers should be discovered from the BMC's Redfish service. Implementations can expose additional resources.

**About the `-k` option:**

It disables TLS certificate verification. It can be useful in an isolated lab where the BMC uses a self-signed certificate, but it should not be treated as the preferred production configuration. Use trusted certificate validation in production.

**Postman:**

Postman is a graphical API testing tool.

Basic workflow:

1. Open Postman.
2. Create a new HTTP request.
3. Enter the Redfish endpoint URL.
4. Select the HTTP method.
5. Configure authentication.
6. Add the JSON request body when required.
7. Send the request.
8. Inspect the HTTP response and JSON content.

**HTTP response codes commonly encountered:**

| Code | Meaning |
|---|---|
| 200 | OK / successful response |
| 201 | Resource created |
| 202 | Request accepted |
| 204 | Successful request with no response body |
| 400 | Bad request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Resource not found |
| 500 | Internal server error |
| 503 | Service unavailable |

---

# 12. CPLD — COMPLEX PROGRAMMABLE LOGIC DEVICE

### Q46. What is a CPLD? What is its role in a server?

CPLD stands for Complex Programmable Logic Device.

It is a programmable logic device installed on the server motherboard.

It performs platform-level control and logic functions.

Depending on the server design, it may help manage:
- Power-control signals.
- Hardware sequencing.
- Reset signals.
- Sensor-related control.
- Board-level monitoring and control functions.

It works as part of the server's low-level hardware-control architecture.

### Q47. What is CPLD firmware? What happens when CPLD firmware is updated?

CPLD firmware or its programmable logic image defines the behavior of the CPLD.

An update may:
- Fix hardware-control issues.
- Improve platform compatibility.
- Correct sequencing or control behavior.
- Address firmware defects.

A CPLD update is important because the device participates in motherboard-level control functions.

Depending on the platform, an update may require a system reboot or a specific reset procedure.

Before performing an update, an engineer should:
1. Confirm the correct CPLD firmware version.
2. Check the release notes.
3. Verify platform compatibility.
4. Follow the vendor's update procedure.
5. Understand the expected reset or reboot behavior.
6. Verify the installed firmware version after updating.

### Q48. Explain different server component reset behavior.

Different components have different reset requirements.

A component reset is not necessarily the same as a server reboot.

The class notes contain the following example reset-behavior list:

| Component | Example behavior recorded in the notes |
|---|---|
| Drives | No reset |
| Backplane | No reset |
| HBA | No reset |
| RAID controller | No reset |
| BMC | Soft reset |
| BIOS | Hard reboot |
| CPLD | Hard reboot |
| PSU | No reset |
| Fans | No reset |
| Network card | No reset |

**Important interview clarification:**

This is a platform-specific example from the class notes, not a universal reset matrix for every server.

Actual behavior depends on:
- Server manufacturer.
- Motherboard design.
- Component architecture.
- Firmware update method.
- Whether the component supports a warm reset, cold reset or full power cycle.

A validation engineer must verify reset requirements from the exact server and component documentation before performing an operation.

---

# PRACTICAL SERVER SCENARIO QUESTIONS

### Q49. A physical server is not powering on. How would you troubleshoot it?

I would follow a systematic troubleshooting approach.

**Step 1 — Check external power**
- Verify the power cable.
- Check the electrical source and PDU.
- Check whether the PSU input is available.

**Step 2 — Check PSU status**
- Inspect PSU LEDs.
- Check PSU health and redundancy status.
- Check for PSU alarms.

**Step 3 — Check BMC access**
- Verify whether the BMC is reachable.
- Check chassis power status.
- Read supported power and temperature sensors.

**Step 4 — Check system events**
- Review the SEL.
- Look for PSU, voltage or hardware-related errors.

**Step 5 — Check server hardware**
- Follow the vendor's service procedure.
- Inspect motherboard, power connections and supported hardware indicators.

**Step 6 — Reproduce and document**
- Record the original condition.
- Perform only authorized corrective actions.
- Verify whether the server powers on successfully.

### Q50. A server powers on but does not complete POST. How would you investigate?

I would first identify where the startup process stops.

1. Check the BMC console or remote console.
2. Record the displayed POST code or error.
3. Review the SEL.
4. Check CPU and memory status.
5. Check BIOS/UEFI hardware initialization messages.
6. Verify recently installed or changed hardware.
7. Isolate the suspected component using the vendor's troubleshooting procedure.
8. Verify the server completes POST after the corrective action.

**Example:** If the POST error indicates a memory initialization problem, I would check the DIMM status, population order, supported memory configuration and relevant motherboard or CPU memory-channel issues.

### Q51. A newly installed PCIe card is not detected by the server. How would you troubleshoot it?

I would investigate the issue in stages.

**1. Physical installation**
- Check whether the card is properly seated.
- Verify the PCIe slot and card condition.
- Check required auxiliary power, if applicable.

**2. Platform configuration**
- Check whether the PCIe slot is enabled in BIOS/UEFI.
- Verify platform and card compatibility.
- Check supported slot and lane configuration.

**3. Hardware detection**
- Check BMC hardware inventory.
- Check BIOS/UEFI device information.
- Use Linux `lspci` after the operating system boots.

**4. Firmware and driver**
- Check the card firmware.
- Check whether the required operating-system driver is available.
- Review kernel and system logs.

**5. Isolation**
- Test a supported alternate slot or known-good compatible card when appropriate.
- Compare the result.
- Record evidence and report the root cause.

### Q52. A server's BMC is reachable, but the host operating system is not booting. What would you do?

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

---

# QUICK REVISION — IMPORTANT DIFFERENCES

| Topic | Key distinction |
|---|---|
| Rack vs Tower vs Blade | Different physical server form factors |
| JBOD vs Storage Array | Drive enclosure/capacity vs managed storage system |
| CPU Core vs Thread | Physical processing unit vs logical execution context |
| RAM vs ROM | Volatile working memory vs non-volatile memory |
| DRAM vs SRAM | Main memory technology vs commonly used cache technology |
| L1 vs L2 vs L3 | Cache levels with different sizes, speeds and sharing |
| CPU vs GPU | General-purpose processing vs parallel processing |
| PCI vs PCI-X vs PCIe | Parallel bus vs extended parallel bus vs serial point-to-point |
| PCIe GT/s vs GB/s | Transfer rate vs data bandwidth |
| AC vs DC | Alternating current vs direct current |
| Firmware vs Driver | Embedded device code vs OS-to-hardware communication software |
| BIOS vs UEFI | Older firmware interface vs modern firmware interface |
| BMC vs IPMI | Management controller vs management interface/protocol |
| In-band vs Out-of-band | Host-side management vs independent BMC management |
| IPMI vs Redfish | Traditional management interface vs RESTful API |
| GET vs POST vs PUT vs PATCH | Retrieve vs create/action vs replace vs partial update |
| BMC reset vs Server power cycle | Restart management controller vs restart host platform |
| CPLD vs BMC | Programmable platform-control logic vs dedicated management controller |

---

# INTERVIEW APPROACH — HOW TO ANSWER
