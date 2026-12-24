## **Servers — P1**

### **Q1. What is a Server? How is it different from a Desktop Computer? Explain Rack, Tower and Blade Servers.**

**Answer:**

A physical server is a dedicated hardware system designed to provide computing resources, applications and services to other systems called clients over a network.

Servers are designed for continuous operation, reliability, scalability and centralized management.

The main difference between a Server and a Desktop Computer is that a Server is designed to handle enterprise workloads and support multiple users, applications and services, whereas a Desktop Computer is generally designed for individual use.

Servers can support larger CPU and memory configurations, ECC memory, redundant power supplies and remote hardware management through a BMC.

There are three common types of physical servers based on their form factor.

A **Rack Server** is designed to be installed inside a server rack. It is commonly available in 1U, 2U and 4U sizes and is widely used in data centers.

A **Tower Server** has a standalone, tower-shaped cabinet, similar to a desktop computer. It is commonly used in small offices and environments without dedicated server racks.

A **Blade Server** is a compact server module installed inside a blade enclosure. Multiple blade servers can share enclosure-level resources such as power, cooling and networking. It is commonly used in high-density enterprise environments.

---

### **Q2. Explain the Architecture and Major Physical Components of an Enterprise Server.**

**Answer:**

An Enterprise Server consists of different interconnected hardware components that work together to provide processing, memory, storage, networking, power, cooling and hardware management.

The **Motherboard** is the main platform of the server. It provides electrical and communication connectivity between different components.

The **CPU (Central Processing Unit)** is responsible for executing instructions and performing processing operations. **RAM (Random Access Memory)** temporarily stores the data and instructions that are currently being used by the CPU and operating system.

The **Storage Drives**, such as HDDs and SSDs, provide permanent data storage. These drives are installed inside **Drive Bays** and connected through a **Backplane**, which provides electrical and data connectivity. A **RAID Controller** manages supported RAID configurations, while an **HBA** provides connectivity to supported storage devices.

The server also contains **PCIe Slots**, which allow us to install expansion cards such as Network Interface Cards (NICs), HBAs and RAID Controllers. The **NIC** provides network connectivity between the server and other systems.

The **PSU (Power Supply Unit)** converts incoming AC power into regulated DC power required by the server components. **Fans and Heat Sinks** maintain the server temperature by providing proper cooling and removing heat from the components.

For hardware management, the server contains a **BMC (Baseboard Management Controller)**, which provides independent hardware monitoring and remote management.

Finally, **BIOS/UEFI and CPLD** support platform initialization and low-level hardware control.

All these components work together to ensure that the enterprise server operates reliably and provides the required computing services.

---

### **Q3. Explain CPU Architecture and the functions of the CPU, Cores, Threads, Sockets and Cache.**

**Answer:**

CPU stands for **Central Processing Unit**. It is the main processing component of a server. It executes instructions, performs calculations and controls processing operations.

A CPU consists of multiple **Cores**, which are physical processing units inside the CPU. Each core can execute instructions independently.

A **Thread** is a logical execution context supported by a CPU core. Technologies such as Intel Hyper-Threading and AMD SMT allow a single physical core to support multiple hardware threads.

A **CPU Socket** is the physical and electrical interface on the motherboard where a processor is installed. A single-socket server supports one processor, whereas a multi-socket server supports two or more processors.

**CPU Cache** is a high-speed memory located inside or close to the CPU. It stores frequently used instructions and data so that the CPU can access them faster than retrieving them from RAM.

There are three main levels of CPU cache:

- **L1 Cache:** Smallest and generally fastest cache.
- **L2 Cache:** Larger than L1 and usually slower.
- **L3 Cache:** Larger than L1 and L2 and commonly shared among multiple CPU cores.

For example, a CPU with 4 physical cores and 8 hardware threads can expose 8 logical processors to the operating system.

---

### **Q4. Explain the basic role of RAM and ROM in a server.**

**Answer:**

RAM stands for **Random Access Memory**. It acts as the temporary working memory of a server. It stores the operating system, programs and data that are currently being used by the CPU.

RAM is **volatile memory**, which means its contents are normally lost when the power is turned off.

ROM stands for **Read Only Memory**. It is non-volatile memory used to retain instructions and firmware-related information. It retains its contents even when the power is turned off and supports the initial operations required to start the server.

In modern servers, BIOS/UEFI firmware is commonly stored in flash memory on the motherboard rather than in traditional read-only ROM.

The main difference is that **RAM is used as temporary working memory while the server is running, whereas ROM retains instructions and information even when the power is turned off.**

---

### **Q5. What is BIOS? What is the difference between BIOS and UEFI?**

**Answer:**

BIOS stands for **Basic Input/Output System**. It is traditional system firmware responsible for initializing server hardware, performing POST (Power-On Self-Test), detecting hardware components and starting the operating system boot process.

UEFI stands for **Unified Extensible Firmware Interface**. It is a modern firmware interface that provides more advanced hardware initialization and boot capabilities compared to traditional BIOS.

The main differences between BIOS and UEFI are:

1. **Boot Method:** Legacy BIOS loads the initial bootloader code from the MBR (Master Boot Record), whereas UEFI loads an EFI boot application from the EFI System Partition (ESP).

2. **Partition Scheme:** BIOS is commonly associated with MBR partitioning, whereas UEFI is commonly used with GPT partitioning.

3. **Boot Configuration:** Traditional BIOS systems commonly maintain configuration settings in battery-backed CMOS memory, whereas UEFI maintains boot entries and configuration information using non-volatile NVRAM variables.

4. **Secure Boot:** Traditional BIOS does not support UEFI Secure Boot, whereas UEFI supports Secure Boot to verify trusted boot applications before executing them.

5. **Pre-Boot Environment:** BIOS provides a more limited pre-boot environment, whereas UEFI provides a richer environment with additional firmware-level capabilities.

Both BIOS and UEFI firmware are stored in non-volatile memory, commonly flash memory on the motherboard. The CMOS battery helps maintain the real-time clock and traditional battery-backed settings; it does not store the BIOS firmware itself.

**In simple terms**, both BIOS and UEFI initialize the server hardware and start the operating system boot process, but UEFI provides a more modern and advanced boot mechanism.

---

### **Q6. What is POST? Explain its role during server startup.**

**Answer:**

POST stands for **Power-On Self-Test**. It is a set of hardware initialization and diagnostic operations performed by BIOS/UEFI firmware during server startup.

When the server is powered on, BIOS/UEFI begins initializing the hardware. As part of this process, POST checks whether important hardware components can be initialized and are functioning correctly.

Some of the important components checked during POST include CPU, RAM, motherboard, storage devices and PCIe devices.

If a critical hardware failure is detected, the server may stop during startup and display an error message, diagnostic indicator or POST code. These POST codes help identify hardware-related problems, and their meanings depend on the server manufacturer and model.

If the required checks are successful, the firmware continues the boot process by moving towards boot-device selection.

**In simple terms**, POST checks whether the essential server hardware is ready for the operating system boot process to continue.

**Important distinction:** POST is part of the BIOS/UEFI hardware initialization process. It is not something that happens only after all hardware initialization is completed.

---

### **Q7. What is a BMC? Explain its responsibilities and how it differs from BIOS/UEFI.**

**Answer:**

BMC stands for **Baseboard Management Controller**. It is a dedicated management controller embedded in the server motherboard. It provides **Out-of-Band Management**, which allows us to monitor and manage server hardware independently of the host operating system.

The BMC has its own firmware and can operate independently of the main server operating system. It can remain accessible even when the host operating system is not booting or the server is powered off, provided AC power, standby power and management network connectivity are available.

The main responsibilities of a BMC include:

1. **Hardware Monitoring:** It monitors server hardware health, including CPU temperature, fan speed, voltage and PSU status.

2. **System Event Log (SEL):** It records hardware-related events and errors, which help engineers identify and troubleshoot server problems.

3. **Remote Console Access:** It provides remote console access on supported server platforms, allowing administrators to access the server remotely.

4. **Hardware Inventory:** It provides information about installed hardware components such as CPU, memory, storage and other devices.

5. **Power Management:** It allows administrators to perform remote power operations such as powering ON, powering OFF and restarting the server.

The main difference between **BMC and BIOS/UEFI** is that the BMC is responsible for independent hardware monitoring and remote management, whereas BIOS/UEFI is responsible for initializing server hardware, performing POST and starting the operating system boot process.

**For example**, suppose a server's operating system is not booting. We can still access its BMC remotely, open the remote console, check hardware sensors, examine the System Event Log and investigate the problem without depending on the operating system.

**In simple terms**, BIOS/UEFI prepares the server to boot, whereas the BMC allows us to monitor and manage server hardware remotely, even when the operating system is unavailable.

---

### **Q8. What is a Backplane? Explain Drive Bays and Server Storage Connectivity.**

**Answer:**

**Drive Bays** are physical slots in a server where HDDs or SSDs are installed. They allow drives to be inserted, removed and replaced.

A **Backplane** is a circuit board located behind the drive bays. It provides electrical and data connectivity between the installed drives and the server's storage controller or host interface.

The storage connectivity depends on the type of drive used.

For **SAS/SATA drives**, the connectivity path is:

```plaintext
     SAS/SATA Drive
            |
         Drive Bay
            |
         Backplane
            |
      SAS/SATA Cable
            |
     RAID Controller
          or HBA
            |
          PCIe
            |
        Host System
```

For **NVMe SSDs**, the connectivity path is:

```plaintext
        NVMe SSD
            |
         Drive Bay
            |
      NVMe Backplane
            |
      PCIe Connection
            |
   CPU Root Port or
      PCIe Switch
            |
        Host System
```

The main difference is that **SAS/SATA drives communicate through their respective storage interfaces using a RAID Controller or HBA, whereas NVMe SSDs communicate through PCIe connectivity.**

The backplane must be designed to support the required drive interface. A SAS/SATA backplane cannot automatically support NVMe drives.

**Important:** A Backplane provides electrical and data connectivity between the drives and the host interface. It is not itself a RAID Controller.

### **Q9. What is a PSU? Explain AC and DC power and the purpose of redundant PSUs.**

**Answer:**

PSU stands for **Power Supply Unit**. It is responsible for supplying electrical power to the server components. It converts the incoming AC power into regulated DC power required by the motherboard, CPU, memory, storage drives and other components.

**AC (Alternating Current)** is the electrical power supplied from the main power source. Its direction periodically changes.

**DC (Direct Current)** is the electrical power that flows in one direction. Server electronic components require regulated DC power to operate.

The power flow in a server is:

```plaintext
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

Enterprise servers commonly use **Redundant PSUs** to provide power-supply fault tolerance. A server may have two or more PSUs working together in a supported redundant configuration.

If one PSU fails, the remaining PSU or PSUs can continue supplying power to the server, provided they have sufficient capacity to handle the server's load.

Connecting redundant PSUs to independent power sources or PDUs also helps reduce the risk of a single power-source failure affecting the entire server.

**For example**, if a server has two redundant PSUs connected to independent power feeds and one PSU fails, the remaining PSU can continue supplying power, provided the configuration supports the server's power requirements.

**In simple terms**, a PSU converts AC power into regulated DC power for the server, while redundant PSUs help keep the server running even if one power supply fails.

### **Q10. What is Firmware? Explain the difference between Firmware, Software and Device Drivers.**

**Answer:**

Firmware is low-level code stored in non-volatile memory associated with a hardware component. It controls and manages the internal operations of that hardware device.

Examples of firmware include BIOS/UEFI firmware, BMC firmware, SSD firmware, NIC firmware and RAID Controller firmware.

**Software** refers to programs and applications that run on a computer to perform different tasks.

A **Device Driver** is software that allows the operating system to communicate with and control a hardware device.

The main differences are:

- **Firmware:** Stored in non-volatile memory associated with the hardware and controls the device's internal operations.
- **Software:** Runs on the computer to perform different tasks.
- **Device Driver:** Runs within the operating system and enables communication between the operating system and hardware devices.

**For example**, an SSD uses its firmware to manage internal operations. Linux uses an NVMe device driver to communicate with the SSD, while applications access the storage through the operating system.

**In simple terms**, firmware manages the internal operations of hardware, software performs different tasks, and device drivers allow the operating system to communicate with hardware.

### **Q11. What is CPLD? Explain its role in server hardware.**

**Answer:**

CPLD stands for **Complex Programmable Logic Device**. It is a programmable logic device installed on the server motherboard. It performs low-level hardware control and logic functions.

The main responsibilities of a CPLD depend on the server design. It can help manage:

1. **Power Sequencing:** It controls or coordinates the sequence in which different hardware components receive power. It ensures that the required power signals are enabled in the correct order.
2. **Reset Control:** It manages and coordinates hardware reset signals. It helps release components from their reset state when the required conditions are satisfied.
3. **Power Status Monitoring:** It monitors supported power-related signals, such as Power Good signals, to check whether the required power supplies are stable.
4. **Board-Level Control:** It handles different hardware control signals and, depending on the server design, may support error reporting, sensor-related control and other motherboard functions.

The CPLD works as part of the server's low-level hardware-control architecture. It coordinates these operations using programmed logic rather than functioning as a general-purpose operating system or management controller.

The main difference between a **BMC and CPLD** is that the BMC is a dedicated management controller that runs its own firmware and provides remote hardware monitoring and management, whereas the CPLD implements programmed logic for platform-level hardware control, such as power sequencing and reset signals.

**For example**, when a server is powered on, the CPLD may help enable the required power rails in the correct sequence, monitor power status signals and coordinate the release of hardware reset signals when the required conditions are met.

**In simple terms**, the BMC manages and monitors the server, whereas the CPLD handles low-level hardware-control operations such as power sequencing and reset management.

---
