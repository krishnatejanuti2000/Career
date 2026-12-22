# SERVERS

---

# PRIORITY 1 — ESSENTIAL

## Q1. What is a Server? How is it different from a Desktop Computer? Explain Rack, Tower and Blade Servers.

A **server** is a computer system designed to provide services, applications or computing resources to other systems (clients) over a network. Servers are designed for continuous operation, reliability, scalability and centralized management.

### Server vs Desktop Computer

| Server | Desktop Computer |
|---|---|
| Designed for enterprise workloads and continuous operation | Generally designed for personal or individual use |
| Can support multiple users, applications and services | Usually supports one user's general computing needs |
| May support multiple CPU sockets and larger memory configurations | Commonly has one CPU socket and smaller memory configurations |
| Often supports ECC memory and redundant PSUs | ECC and redundant power support depend on the platform; less common |
| Commonly provides remote hardware management through a BMC | Usually has limited remote hardware management |

### Common physical server types

**1. Rack Server**
- Designed to be installed in a server rack.
- Commonly available in 1U, 2U and 4U sizes.
- Commonly used in data centers.

**2. Tower Server**
- Has a standalone, tower-shaped cabinet.
- Similar in appearance to a desktop tower.
- Suitable for small offices or environments without dedicated server racks.

**3. Blade Server**
- A compact server module installed inside a blade enclosure.
- Multiple blade servers can share enclosure-level resources.
- The enclosure may provide shared power, cooling and networking infrastructure.
- Used in high-density computing environments.

---

## Q2. Explain the Architecture and Major Physical Components of an Enterprise Server.

An enterprise server is built from interconnected hardware subsystems that provide processing, memory, storage, connectivity, power, cooling and platform management.

| Component / Subsystem | Main role |
|---|---|
| Motherboard | Provides electrical and communication connectivity between server components |
| CPU | Executes instructions and performs processing |
| RAM / DIMMs | Temporarily stores data and instructions currently in use |
| Storage drives | Provide persistent data storage |
| Backplane and drive bays | Provide physical drive installation and storage connectivity |
| RAID controller / HBA | Connects and manages supported storage devices |
| PCIe slots | Allow installation of expansion cards such as NICs, HBAs and RAID controllers |
| NIC | Provides network connectivity |
| PSU | Converts incoming AC power into regulated DC power |
| Fans and heat sinks | Provide airflow and remove heat from components |
| BMC | Provides independent hardware monitoring and remote management |
| BIOS/UEFI and CPLD | Support platform initialization and low-level hardware control |

These components work together: the PSU supplies power, the CPU processes instructions, RAM holds working data, storage retains data, PCIe connects expansion devices, and the BMC monitors and manages supported hardware functions.

---

## Q3. Explain CPU Architecture and the functions of the CPU, Cores, Threads, Sockets and Cache.

The **CPU (Central Processing Unit)** is the main processing component of a server. It executes instructions, performs calculations and controls processing operations.

- **CPU Core:** A physical processing unit inside the CPU. Each core can execute instructions independently.
- **Hardware Thread:** A logical execution context supported by a CPU core. Technologies such as Intel Hyper-Threading and AMD SMT allow one core to support multiple hardware threads.
- **CPU Socket:** The physical and electrical interface on the motherboard where a processor is installed. A single-socket server has one processor socket; a multi-socket server supports two or more processors.
- **Cache:** High-speed memory inside or close to the CPU. It stores frequently used instructions and data so the CPU can access them faster than retrieving them from RAM.

### Cache levels

| Cache | Main characteristic |
|---|---|
| L1 | Smallest and generally fastest; commonly located within a core |
| L2 | Larger than L1 and usually slower; commonly dedicated to a core, depending on the design |
| L3 | Larger than L1 and L2; commonly shared among multiple CPU cores |

**Example:** A CPU with 4 physical cores and 8 hardware threads can expose 8 logical processors to the operating system.

---

## Q4. Explain the basic role of RAM and ROM in a server.

**RAM (Random Access Memory)**
- Acts as the server's temporary working memory.
- Stores the operating system, programs and data currently being used.
- Is volatile: its contents are normally lost when power is removed.

**ROM (Read Only Memory)**
- Refers to non-volatile memory used to retain instructions or firmware-related information.
- Retains its contents without power.
- Supports the initial operations required to start and initialize the system.

**Main difference:** RAM is used as working memory while the server is running; ROM refers to non-volatile storage for persistent instructions. In modern servers, firmware is commonly stored in flash memory rather than literal read-only ROM.

---

## Q5. What is BIOS? What is the difference between BIOS and UEFI?

**BIOS (Basic Input/Output System)** is traditional system firmware responsible for initializing server hardware, performing POST and starting the boot process.

**UEFI (Unified Extensible Firmware Interface)** is the modern firmware interface that provides more advanced hardware initialization and boot capabilities.

| Legacy BIOS | UEFI |
|---|---|
| Traditional firmware interface | Modern firmware interface |
| Commonly uses legacy boot code | Loads EFI boot applications |
| Commonly associated with MBR booting | Commonly used with GPT booting |
| More limited preboot environment | Supports a richer preboot environment |
| Does not provide UEFI Secure Boot | Supports Secure Boot |

UEFI commonly loads a boot application from the EFI System Partition (ESP).

**Important:** BIOS/UEFI are firmware boot interfaces; MBR/GPT are disk partitioning schemes. They are related, but they are not the same thing.

---

## Q6. What is POST? Explain its role during server startup.

**POST (Power-On Self-Test)** is a set of hardware initialization and diagnostic operations performed by system firmware during server startup.

It checks whether important hardware components can be initialized correctly, such as:
- CPU
- RAM
- Motherboard
- Storage devices
- PCIe devices

If a critical component fails, the server may stop during startup and report an error message, diagnostic indicator or POST code. The exact POST-code meanings depend on the server manufacturer and model.

---

## Q7. What is a BMC? Explain its responsibilities and how it differs from BIOS/UEFI.

**BMC (Baseboard Management Controller)** is a dedicated management controller embedded in the server motherboard. It provides out-of-band management, allowing supported hardware-monitoring and management operations independently of the host operating system.

Its main responsibilities include:
- Monitoring hardware health, such as temperature, fan speed, voltage and PSU status.
- Recording hardware events in the System Event Log (SEL).
- Providing remote console access.
- Reporting hardware inventory and sensor information.
- Performing supported server power operations.

### BMC vs BIOS/UEFI

| BMC | BIOS/UEFI |
|---|---|
| Dedicated hardware management controller | System firmware used to initialize the host platform and start booting |
| Provides out-of-band monitoring and management | Performs hardware initialization and POST, then selects and starts the boot process |
| Can operate independently of the host OS | Executes during host startup before the operating system |
| Can remain accessible when the host is off, provided standby power and management connectivity are available | Runs as part of the host platform's startup process |

**Main difference:** BMC manages and monitors server hardware; BIOS/UEFI initializes the host hardware and starts the operating-system boot process.

---

## Q8. What is a Backplane? Explain Drive Bays and Server Storage Connectivity.

**Drive bays** are physical slots in a server where HDDs or SSDs are installed. They allow drives to be inserted, removed and replaced.

A **backplane** is a circuit board located behind the drive bays. It provides electrical and data connectivity between the installed drives and the server's storage controller or host interface.

Typical storage paths:

**SAS/SATA:**

```text
SAS/SATA Drive → Drive Bay → Backplane → SAS/SATA Cable → RAID Controller or HBA → PCIe → Host
```

**NVMe:**

```text
NVMe SSD → Drive Bay → NVMe Backplane → PCIe Connection → CPU Root Port or PCIe Switch → Host
```

The key difference is that SAS/SATA drives use their respective storage interfaces, while NVMe SSDs communicate through PCIe. The backplane must support the drive interface used by the server.

**Important:** A backplane provides drive connectivity; it is not automatically a RAID controller.

---

## Q9. What is a PSU? Explain AC and DC power and the purpose of redundant PSUs.

**PSU (Power Supply Unit)** supplies electrical power to the server. It converts incoming AC power into regulated DC outputs required by the motherboard, CPU, memory, storage and other components.

- **AC (Alternating Current):** Current periodically changes direction. It is supplied by the electrical power source.
- **DC (Direct Current):** Current flows in one direction. Server electronic components use regulated DC power.

Typical power path:

```text
AC Power Source → PSU → AC-to-DC Conversion → Regulated DC Outputs → Server Components
```

**Redundant PSUs** provide power-supply fault tolerance. In a supported redundant configuration, the server can continue operating if one PSU fails, provided the remaining PSU or PSUs can support the server's load. Connecting redundant PSUs to separate power sources can also reduce the risk of a single feed failure.

---

## Q10. What is Firmware? Explain the difference between Firmware, Software and Device Drivers.

**Firmware** is low-level code stored in non-volatile memory associated with a hardware component. It controls or implements the internal operation of that device.

- **Firmware:** Controls the internal behavior of a hardware device. Examples include BIOS/UEFI, BMC, SSD, NIC and RAID-controller firmware.
- **Software:** Programs and applications that run on the host system to perform tasks.
- **Device Driver:** Operating-system software that enables the OS to communicate with and control a hardware device.

| Firmware | Software | Device Driver |
|---|---|---|
| Stored in device-associated non-volatile memory | Usually stored on system storage | Installed and run within the OS |
| Controls device behavior | Performs system or application tasks | Enables OS-to-device communication |

**Example:** An SSD uses its firmware to manage internal operations. Linux uses an NVMe driver to communicate with the SSD, while applications access storage through the operating system.

---

## Q11. What is CPLD? Explain its role in server hardware.

**CPLD (Complex Programmable Logic Device)** is a programmable logic device installed on the server motherboard. It performs low-level platform control and logic functions.

Depending on the server design, it may help manage:
- Power-control signals and hardware sequencing.
- Reset signals.
- Sensor-related control.
- Board-level monitoring and coordination of platform control signals.

A CPLD is part of the server's hardware-control architecture. Unlike the BMC, which is a management controller running management firmware, the CPLD implements programmed logic for platform-level control.

# PRIORITY 2 — IMPORTANT

## Q1. What BIOS Configurations are commonly available in servers? What is CMOS and what is the role of a CMOS Battery?

Common BIOS/UEFI configuration options in a server include:

- **Boot order / boot priority:** Selects which device the server attempts to boot from first.
- **Date and time:** Sets the system clock.
- **Hardware configuration:** Enables, disables or configures supported onboard devices and interfaces.
- **Virtualization settings:** Enables CPU virtualization features when supported and required.
- **Storage mode:** Configures supported drive/controller modes, such as RAID, non-RAID or AHCI, depending on the platform.
- **Management configuration:** Displays or configures platform management information, such as the BMC network settings, where supported.
- **Boot mode and security:** Selects Legacy BIOS or UEFI boot mode and may provide Secure Boot settings.

The available options vary by server model and firmware.

**CMOS** traditionally refers to the memory and circuitry associated with retaining certain system configuration information. The **CMOS battery** provides backup power for the real-time clock and supported configuration-retention circuitry when the server is disconnected from main power.

A weak battery may cause the system date and time to reset or generate RTC-related warnings. Modern servers may store most firmware settings in non-volatile memory, so battery failure does not necessarily erase every BIOS/UEFI setting.

---

## Q2. What is IPMI? Explain its role in BMC-based management.

**IPMI (Intelligent Platform Management Interface)** is a standardized interface and protocol used to monitor and manage server hardware.

The **BMC** is the management controller on the server. IPMI provides a standard way for management tools to communicate with that BMC.

Using IPMI, an engineer can perform supported operations such as:
- Check chassis and power status.
- Read hardware sensor values, such as temperature, fan speed and voltage.
- Read the System Event Log (SEL).
- Perform supported server power operations.
- Retrieve BMC information and supported network configuration.

Remember:
- **BMC:** Management controller.
- **IPMI:** Management interface/protocol.
- **ipmitool:** Command-line utility used to access IPMI functionality.

---

## Q3. What is ipmitool? Explain its purpose and common operations.

`ipmitool` is a command-line utility used to communicate with an IPMI-enabled BMC. It can be used locally from the host or remotely over the BMC management network.

Common commands include:

| Operation | Command |
|---|---|
| Check chassis status | `ipmitool chassis status` |
| Check server power status | `ipmitool chassis power status` |
| Power on the server | `ipmitool chassis power on` |
| Power off the server | `ipmitool chassis power off` |
| View sensor readings | `ipmitool sensor list` |
| View sensor data records | `ipmitool sdr list` |
| View System Event Log | `ipmitool sel list` |
| Check BMC information | `ipmitool mc info` |
| Reset the BMC | `ipmitool mc reset cold` |
| View BMC LAN configuration | `ipmitool lan print 1` |

For remote access, a common form is:

```bash
ipmitool -I lanplus -H <BMC_IP> -U <USERNAME> -a chassis status
```

`-I lanplus` selects the IPMI LAN Plus interface, `-H` specifies the BMC address, `-U` specifies the username, and `-a` prompts for the password.

**Caution:** Power-off and power-cycle operations can interrupt the host operating system and running workloads. BMC reset can temporarily interrupt management access. Use them only when authorized. The LAN channel number may differ by platform; confirm it before changing network settings.

---

## Q4. What is Redfish? Explain its purpose and main HTTP Methods.

**Redfish** is a RESTful API standard for managing and monitoring servers and data-center hardware. It uses HTTP/HTTPS for communication and JSON-formatted data.

Through Redfish, management tools can retrieve hardware inventory and health information, monitor sensors, perform supported power operations and manage system resources.

Main HTTP methods used with Redfish include:

| HTTP Method | Purpose |
|---|---|
| `GET` | Retrieves information about a resource. |
| `POST` | Creates a resource or invokes an action. |
| `PUT` | Replaces or updates a resource representation. |
| `PATCH` | Updates selected fields of an existing resource. |
| `DELETE` | Removes a resource, where supported. |

Redfish requests and responses commonly exchange data in JSON format. Tools such as `curl` and Postman can be used to send requests to the BMC's Redfish interface.

---

## Q5. What is CPLD Firmware? Why might it need to be updated?

A **CPLD (Complex Programmable Logic Device)** contains programmed logic that performs platform-level control functions on the server motherboard. The **CPLD firmware** is the programming image that defines that logic.

Depending on the server design, CPLD logic may be involved in power-control signals, hardware sequencing, reset signals and sensor-related control.

CPLD firmware may need to be updated to correct defects in platform logic, improve hardware compatibility or implement vendor-provided fixes to control behavior.

The update must use the correct image and procedure for the server model. It may require a hard reboot or power cycle; the exact requirement depends on the platform. Your handwritten notes specifically flag a hard reboot after a CPLD firmware update.

---

## Q6. What is DediProg? Explain hardware SPI Programmer-based firmware programming.

**DediProg** is a manufacturer of flash-memory programming tools, including programmers used to read and program supported SPI flash chips. In server hardware, a programmer may be used to program an accessible SPI flash device that stores BIOS/UEFI firmware or another supported platform firmware image.

A typical hardware SPI programming workflow is:

1. Identify the SPI flash chip and confirm its part number, voltage and programmer compatibility.
2. Obtain the correct firmware image for the exact server or motherboard model.
3. Prepare the board and flash chip according to the manufacturer's procedure.
4. Connect the programmer using the supported ISP header, clip or adapter, observing the correct pin orientation and voltage.
5. Read and save the existing chip contents as a backup, where possible.
6. Erase and program the chip with the approved image.
7. Verify the programmed contents, then follow the platform procedure to reassemble and test the server.

**Important:** In-circuit programming must follow the board and chip manufacturer's instructions. Incorrect voltage, pinout or circuit isolation can damage the board or cause electrical contention. DediProg does not program every firmware component; confirm that the target is a supported SPI flash device. Do not assume a CPLD uses SPI, because its programming interface depends on the device and platform.

---

## Q7. Explain DIMM Types, ECC Memory and DDR3, DDR4 and DDR5.

**DIMM (Dual Inline Memory Module)** is the physical memory module installed in the server motherboard's memory slots. Important characteristics include capacity, data rate, memory generation, ECC support and registered or unbuffered design.

**Common DIMM types:**

- **UDIMM (Unbuffered DIMM):** Does not use a register to buffer command and address signals. Used in supported systems with simpler memory configurations.
- **RDIMM (Registered DIMM):** Uses a register to buffer command and address signals, reducing the electrical load on the memory controller. Common in enterprise servers.
- **LRDIMM (Load-Reduced DIMM):** Uses additional memory buffering to reduce electrical loading and support higher-capacity configurations on compatible platforms.

RDIMM and LRDIMM generally cannot be mixed in the same memory configuration. The CPU and motherboard must support the installed DIMM type.

**ECC (Error-Correcting Code) memory** adds extra check information that allows the memory system to detect and correct certain memory errors. It improves data integrity and reliability and is commonly used in enterprise servers. The exact correction and reporting capability depends on the platform's ECC implementation.

**DDR (Double Data Rate)** generations improve memory data rate, bandwidth and power efficiency. Representative starting values from the notes are:

| Feature | DDR3 | DDR4 | DDR5 |
|---|---:|---:|---:|
| Representative starting data rate | 800 MT/s | 1600 MT/s | 4800 MT/s |
| Typical operating voltage | 1.5 V | 1.2 V | 1.1 V |

These are representative values, not the complete speed ranges. DDR3, DDR4 and DDR5 are physically and electrically different and are not interchangeable. The supported generation and actual operating speed depend on the CPU, motherboard, DIMM and memory population configuration.


---

## Q8. Explain Server Memory Architecture and NUMA.

Server memory is connected to the CPU through its **integrated memory controller**, **memory channels** and **DIMM slots**. DIMMs are installed in the motherboard slots according to the server manufacturer's supported population order. Correct population affects supported capacity and memory bandwidth.

A simplified multi-socket memory layout is:

```text
CPU Socket 1                         CPU Socket 2
     |                                    |
Memory Controller                  Memory Controller
     |                                    |
  Memory Channels                    Memory Channels
     |                                    |
   DIMM Slots                          DIMM Slots
  (Local RAM)                         (Local RAM)
```

**NUMA (Non-Uniform Memory Access)** is a memory architecture commonly used in multi-socket servers. Each processor is associated with its own local memory, forming NUMA nodes. A processor can generally access its local memory with lower latency than memory attached to another processor; accessing remote memory requires communication across the processor interconnect.

NUMA matters because memory placement can affect access latency and workload performance. Correct DIMM population and NUMA-aware operating-system or application behavior help the server use memory efficiently.

---

## Q9. What are PCIe Generations and Lanes? Explain their importance in servers.

**PCIe (Peripheral Component Interconnect Express)** is a high-speed serial interface used to connect devices such as NVMe SSDs, GPUs, NICs, HBAs and RAID controllers to a server.

**PCIe generations** define the transfer rate per lane. Each newer generation increases the raw transfer rate. The rates below are per lane:

| PCIe Generation | Raw transfer rate per lane |
|---|---:|
| Gen1 | 2.5 GT/s |
| Gen2 | 5 GT/s |
| Gen3 | 8 GT/s |
| Gen4 | 16 GT/s |
| Gen5 | 32 GT/s |
| Gen6 | 64 GT/s |
| Gen7 | 128 GT/s |

**PCIe lane width** describes how many lanes are combined in a link:

- x1 = 1 lane
- x4 = 4 lanes
- x8 = 8 lanes
- x16 = 16 lanes

Each lane has one transmit differential pair and one receive differential pair, allowing simultaneous communication in both directions. More lanes and a higher PCIe generation generally provide more bandwidth.

**Importance in servers:** PCIe generation and lane width determine the available connection bandwidth for devices such as NVMe SSDs, GPUs and network adapters. For example, an NVMe SSD commonly uses a PCIe x4 link, while a GPU may use x16. Actual usable bandwidth is lower than the raw transfer rate because of encoding and protocol overhead.

GT/s means **Giga Transfers per second**; it is not the same unit as GB/s (Gigabytes per second).

---

## Q10. Explain CPU Architecture in more detail, including ALU, Control Unit, Registers and CPU versus GPU.

The **CPU (Central Processing Unit)** is the main processing component of a server. It executes instructions, performs calculations and controls processing operations. Its basic functional components include:

1. **ALU (Arithmetic Logic Unit):** Performs arithmetic operations, such as addition and subtraction, and logical operations, such as comparisons.
2. **Control Unit (CU):** Controls instruction execution and coordinates operations within the CPU, including directing the movement of data between processing components.
3. **Registers:** Very small, fast storage locations inside the CPU. They hold data, instructions, addresses and intermediate results currently needed for processing.

**CPU versus GPU:**

| CPU | GPU |
|---|---|
| Designed for general-purpose processing | Designed for highly parallel processing |
| Usually has fewer, more powerful cores | Usually has many smaller processing units |
| Handles operating-system and varied application instructions | Performs many similar operations simultaneously |
| Suited to sequential and varied workloads | Suited to graphics, AI and scientific workloads |

A server CPU handles general operating-system and application processing. A GPU accelerates workloads that can be divided into many parallel operations.

# PRIORITY 3 — SECONDARY

---

## Q1. What are the different vendor-specific BMC names?

Different server manufacturers provide their own names for the BMC or remote server-management controller:

| Server manufacturer | BMC / management name |
|---|---|
| Dell | iDRAC (Integrated Dell Remote Access Controller) |
| HPE | iLO (Integrated Lights-Out) |
| Cisco | CIMC (Cisco Integrated Management Controller) |
| Lenovo | XClarity Controller |
| Supermicro | BMC / Supermicro BMC |
| Intel | RMM / BMC (as listed in the notes) |
| Inspur | iBMC |
| IBM | IMM (Integrated Management Module) |

These are vendor-specific management names. The exact product name and capabilities can vary with the server model and generation.

---

## Q2. What is the difference between a Microprocessor and a Microcontroller?

**Microprocessor:**
- Primarily contains the CPU processing unit.
- Generally requires external memory and other supporting components.
- Used in general-purpose computing systems such as PCs and servers.

**Microcontroller:**
- Integrates a CPU, RAM, ROM/Flash and I/O interfaces into a single chip.
- Designed for embedded applications and specific control functions.
- Used in appliances, automotive systems and IoT devices.

| Microprocessor | Microcontroller |
|---|---|
| Primarily contains the CPU | Integrates CPU, memory and I/O on one chip |
| Generally needs external supporting components | Many supporting functions are built in |
| Used for general-purpose computing | Used for embedded control applications |

---

## Q3. What is the difference between PCI and PCI-X?

**PCI (Peripheral Component Interconnect):**
- An older parallel expansion bus used to connect devices such as network and storage cards.
- Devices share the bus.

**PCI-X (PCI Extended):**
- An extension of the traditional PCI bus.
- Provides higher bandwidth than earlier PCI implementations.
- Mainly associated with older server platforms.

| PCI | PCI-X |
|---|---|
| Traditional parallel expansion bus | Extended version of the PCI bus |
| Lower bandwidth in earlier implementations | Higher bandwidth than earlier PCI implementations |
| Used in older computer systems | Commonly associated with older servers |

---

