<div align="center">

![Embedded Linux Handbook](assets/embedded-linux-handbook.svg)

**Board bring-up · Bootloader · BSP · Kernel internals · Device drivers · Debugging**

[Start here](#start-here) · [Engineering roadmap](#engineering-roadmap) · [Topic index](#topic-index) · [Debugging lab](#debugging-lab) · [Related repositories](#related-repositories)

</div>

## About

A structured engineering reference for learning and investigating embedded Linux systems, from hardware initialization and boot flow to the kernel, peripheral drivers and system-level validation.

Designed for embedded software engineers, Linux device-driver developers, BSP engineers and anyone exploring how hardware and software interact. The repository contains technical notes, diagrams, code examples and troubleshooting references; individual examples may target different boards and kernel versions.

## Start here

| I want to… | Recommended starting point |
| :--- | :--- |
| Bring up a new Linux board | [Board bring-up guide](01-board-bringup/01_Custom_Linux_Board_Bringup/README.md) → [Bootloader](02-bootloader/) → [BSP](03-board-support-package/README.md) |
| Learn Linux kernel fundamentals | [Memory management](06-memory-management/) → [Kernel threads and synchronization](07-kernel-concurrency/README.md) → [Interrupts](08-interrupt-subsystem/README.md) |
| Write or debug a driver | [Driver fundamentals](04-device-drivers/README.md) → [Device tree](05-device-tree/) → [I²C probe troubleshooting](04-device-drivers/06_I2C_Driver/00_I2C_Protocol/03_Failure_During_Probe.md) |
| Explore multimedia | [DRM/KMS graphics](04-device-drivers/03_Peripheral/01_DisplayInternal/03_DRM_KMS_GraphicStack/README.md) → [Camera subsystems](14-camera-subsystems/README.md) |
| Diagnose a system failure | [Debug tool selection](11-kernel-debugging/00_Tool_Selection_Guide.md) → [Kernel debugging overview](11-kernel-debugging/01_Kernel_Debug_Overview.md) |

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

Topics are organized with consistent, numbered directory names. Use the links below to navigate the current structure.

### 01 — Platform bring-up & integration

| Track | Contents |
| :--- | :--- |
| [Board bring-up](01-board-bringup/) | Hardware checklists, bootloader, kernel, root filesystem and peripheral bring-up |
| [U-Boot & bootloader](02-bootloader/) | Boot flow, images, bootloader concepts and boot-time optimization |
| [Board support package](03-board-support-package/) | BSP topics, compilation and integration workflows |
| [Device tree](05-device-tree/) | Hardware description, parsing and device discovery |
| [Toolchains & build systems](10-build-toolchain/) | Buildroot and embedded project lifecycle |

### 02 — Kernel internals

| Track | Contents |
| :--- | :--- |
| [Memory management](06-memory-management/) | ARM64 architecture, allocation, memory APIs and debugging |
| [Kernel threads & synchronization](07-kernel-concurrency/) | Thread execution, synchronization and concurrency |
| [Interrupt subsystem](08-interrupt-subsystem/) | IRQ handling, GIC, ARM64 interrupts and interrupt internals |
| [System interfaces](09-kernel-interfaces/) | Sysfs and wait queues |
| [Linux security](12-linux-security/) | Security subsystems, LSM, memory protection and filesystem integrity |

### 03 — Device drivers & subsystems

| Track | Contents |
| :--- | :--- |
| [Device drivers](04-device-drivers/) | Character, network, platform, GPIO and I²C driver material |
| [Communication protocols](13-communication-protocols/) | J1939 and Modbus |
| [Camera subsystems](14-camera-subsystems/) | V4L2, media framework, MIPI CSI-2, ISP and camera debugging |

Explore the driver stack:

- [Character drivers](04-device-drivers/01_CharDriver/) · [Network drivers](04-device-drivers/02_NetworkDriver/) · [Platform drivers](04-device-drivers/04_Platform/)
- [GPIO](04-device-drivers/05_GPIODriver/) · [I²C](04-device-drivers/06_I2C_Driver/) · [SPI](04-device-drivers/03_Peripheral/07_SPI_Driver/)
- [Display internals](04-device-drivers/03_Peripheral/01_DisplayInternal/) · [DRM/KMS](04-device-drivers/03_Peripheral/01_DisplayInternal/03_DRM_KMS_GraphicStack/) · [MIPI DSI](04-device-drivers/03_Peripheral/01_DisplayInternal/04_MIPI_DSI_HostController/)

### 04 — Debugging & real-time systems

| Track | Contents |
| :--- | :--- |
| [Linux kernel debugging](11-kernel-debugging/) | JTAG, kdump, RAM dumps, kernel crashes and crash utility |
| [Real-time operating systems](15-real-time-systems/) | QNX, Zephyr and RTOS architecture |
| [Exploration & practice](16-experiments/) | Driver initialization, probe behavior, system calls and technical questions |

## Debugging lab

### Case study: I²C device fails during bring-up

When an I²C peripheral stays silent, first establish whether Linux reached the driver's probe function. This helps narrow the failure to device creation, driver matching, dependency initialization or a transaction on the bus.

1. [Protocol notes](04-device-drivers/06_I2C_Driver/00_I2C_Protocol/01_I2C_Protocol.Md) — address, direction and acknowledgement bits.
2. [Boot-time failures](04-device-drivers/06_I2C_Driver/00_I2C_Protocol/02_Failure_During_Bootup.md) — device missing during startup.
3. [Probe failures](04-device-drivers/06_I2C_Driver/00_I2C_Protocol/03_Failure_During_Probe.md) — driver starts initialization but cannot finish.

<details>
<summary><b>I²C byte-read timing diagram</b></summary>

![I²C byte read timing diagram](04-device-drivers/06_I2C_Driver/00_I2C_Protocol/00_I2C_Read_Byte.png)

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
