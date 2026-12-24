<div align="center">

![Embedded Linux Handbook — Boot to Kernel](assets/embedded-linux-handbook.svg)

**Board bring-up · Bootloader · BSP · Kernel internals · Device drivers · Debugging**

[Start here](#start-here) · [Engineering roadmap](#engineering-roadmap) · [Topic index](#topic-index) · [Debugging lab](#debugging-lab) · [Related repositories](#related-repositories)

</div>

## About

A structured engineering reference for learning and investigating embedded Linux systems, from hardware initialization and boot flow to the kernel, peripheral drivers and system-level validation.

Designed for embedded software engineers, Linux device-driver developers, BSP engineers and anyone exploring how hardware and software interact. The repository contains technical notes, diagrams, code examples and troubleshooting references; individual examples may target different boards and kernel versions.

## Start here

| I want to… | Recommended starting point |
| :--- | :--- |
| Bring up a new Linux board | [Board bring-up guide](01_BoardBringup/01_Custom_Linux_Board_Bringup/README.md) → [Bootloader](02_UBoot/) → [BSP](03_BSP/README.md) |
| Learn Linux kernel fundamentals | [Memory management](06_MemoryManagement/) → [Kernel threads and synchronization](07_KernelThread/README.md) → [Interrupts](08_Interrupt/README.md) |
| Write or debug a driver | [Driver fundamentals](04_Drivers/README.md) → [Device tree](05_DeviceTree/) → [I²C probe troubleshooting](04_Drivers/06_I2C_Driver/00_I2C_Protocol/03_Failure_During_Probe.md) |
| Explore multimedia | [DRM/KMS graphics](04_Drivers/03_Peripheral/01_DisplayInternal/03_DRM_KMS_GraphicStack/README.md) → [Camera subsystems](14_Camera_Subsystems/README.md) |
| Diagnose a system failure | [Debug tool selection](11_Linux_Kernel_Debug/00_Tool_Selection_Guide.md) → [Kernel debugging overview](11_Linux_Kernel_Debug/01_Kernel_Debug_Overview.md) |

## Engineering roadmap

```mermaid
flowchart TD
    A["Hardware / SoC"] --> B["Boot ROM & bootloader"]
    B --> C["Linux kernel initialization"]
    C --> D["Device tree & driver model"]
    D --> E["Device drivers"]
    C --> F["Memory, scheduling & interrupts"]
    E --> G["Display, camera & peripherals"]
    F --> H["Userspace & system services"]
    G --> H
    H --> I["System validation & troubleshooting"]
```

## Topic index

The existing directory structure is retained so bookmarks, internal links and clone paths remain stable.

### 01 — Platform bring-up & integration

| Track | Contents |
| :--- | :--- |
| [Board bring-up](01_BoardBringup/) | Hardware checklists, bootloader, kernel, root filesystem and peripheral bring-up |
| [U-Boot & bootloader](02_UBoot/) | Boot flow, images, bootloader concepts and boot-time optimization |
| [Board support package](03_BSP/) | BSP topics, compilation and integration workflows |
| [Device tree](05_DeviceTree/) | Hardware description, parsing and device discovery |
| [Toolchains & build systems](10_ToolChain/) | Buildroot and embedded project lifecycle |

### 02 — Kernel internals

| Track | Contents |
| :--- | :--- |
| [Memory management](06_MemoryManagement/) | ARM64 architecture, allocation, memory APIs and debugging |
| [Kernel threads & synchronization](07_KernelThread/) | Thread execution, synchronization and concurrency |
| [Interrupt subsystem](08_Interrupt/) | IRQ handling, GIC, ARM64 interrupts and interrupt internals |
| [System interfaces](09_SysFiles/) | Sysfs and wait queues |
| [Linux security](12_LinuxSecurity/) | Security subsystems, LSM, memory protection and filesystem integrity |

### 03 — Device drivers & subsystems

| Track | Contents |
| :--- | :--- |
| [Device drivers](04_Drivers/) | Character, network, platform, GPIO and I²C driver material |
| [Communication protocols](13_Protocols/) | J1939 and Modbus |
| [Camera subsystems](14_Camera_Subsystems/) | V4L2, media framework, MIPI CSI-2, ISP and camera debugging |

Explore the driver stack:

- [Character drivers](04_Drivers/01_CharDriver/) · [Network drivers](04_Drivers/02_NetworkDriver/) · [Platform drivers](04_Drivers/04_Platform/)
- [GPIO](04_Drivers/05_GPIODriver/) · [I²C](04_Drivers/06_I2C_Driver/) · [SPI](04_Drivers/03_Peripheral/07_SPI_Driver/)
- [Display internals](04_Drivers/03_Peripheral/01_DisplayInternal/) · [DRM/KMS](04_Drivers/03_Peripheral/01_DisplayInternal/03_DRM_KMS_GraphicStack/) · [MIPI DSI](04_Drivers/03_Peripheral/01_DisplayInternal/04_MIPI_DSI_HostController/)

### 04 — Debugging & real-time systems

| Track | Contents |
| :--- | :--- |
| [Linux kernel debugging](11_Linux_Kernel_Debug/) | JTAG, kdump, RAM dumps, kernel crashes and crash utility |
| [Real-time operating systems](15_RTOS/) | QNX, Zephyr and RTOS architecture |
| [Exploration & practice](Explore/) | Driver initialization, probe behavior, system calls and technical questions |

## Debugging lab

### Case study: I²C device fails during bring-up

When an I²C peripheral stays silent, first establish whether Linux reached the driver's probe function. This helps narrow the failure to device creation, driver matching, dependency initialization or a transaction on the bus.

1. [Protocol notes](04_Drivers/06_I2C_Driver/00_I2C_Protocol/01_I2C_Protocol.Md) — address, direction and acknowledgement bits.
2. [Boot-time failures](04_Drivers/06_I2C_Driver/00_I2C_Protocol/02_Failure_During_Bootup.md) — device missing during startup.
3. [Probe failures](04_Drivers/06_I2C_Driver/00_I2C_Protocol/03_Failure_During_Probe.md) — driver starts initialization but cannot finish.

<details>
<summary><b>I²C byte-read timing diagram</b></summary>

![I²C byte read timing diagram](04_Drivers/06_I2C_Driver/00_I2C_Protocol/00_I2C_Read_Byte.png)

</details>

| Observation | Check next |
| :--- | :--- |
| No device appears on the expected adapter | Controller registration, device tree status and bus numbering |
| Device exists but probe never runs | Compatible string, driver match table and module availability |
| Probe returns `-EPROBE_DEFER` | Dependencies such as regulators, clocks and GPIO providers |
| Address receives no ACK | Power, reset state, address configuration and bus waveform |

## Reference workflow

- Establish the target board, kernel version and toolchain before using examples.
- Follow boot logs and subsystem boundaries to isolate the first unexpected behavior.
- Confirm assumptions against the relevant public hardware and upstream Linux documentation.
- Build and validate experiments on a suitable test environment before using them on a production target.

## Related repositories

| Repository | Focus |
| :--- | :--- |
| [Silicon Decoded](https://github.com/nilprajapati97/silicon-decoded) | CPU architecture, instruction decoding, scheduling and low-level systems design |
| [Byte Lab](https://github.com/nilprajapati97/byte-lab) | C, modern C++, Linux systems programming and networking |
| [Anil Prajapati](https://github.com/nilprajapati97) | Engineering profile and public portfolio |

---

<div align="center">

**Understand the hardware. Trace the software. Debug with evidence.**

Maintained by [Anil Prajapati](https://github.com/nilprajapati97)

</div>
