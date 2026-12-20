<div align="center">

# Boot to Kernel

**Embedded Linux** · Board bring-up · U-Boot · Device drivers

[Boot to Kernel](https://github.com/nilprajapati97/02_Boot2Kernel) · [Design Decode](https://github.com/nilprajapati97/01_DesignDecode) · [Systems Programming](https://github.com/nilprajapati97/11_Class_Training)

</div>

---

## Follow a board from reset to a working driver

Start with the bootloader configuration. Then follow the handoff to Linux and explore how a driver connects to hardware and handles events.

| Stage | Read | Explore |
| --- | --- | --- |
| 01 · Board bring-up | [Selecting a defconfig](01_BoardBringup/00_Custom_Board_Bringup_Template/01_UBootSelection/03_Defconfig.md) | [Minimal board file](01_BoardBringup/00_Custom_Board_Bringup_Template/01_MinimalBoardFileForUBoot.md) |
| 02 · Bootloader | [How U-Boot works](02_UBoot/00_Uboot/01_How_U-Boot_Works.md) | [Linker scripts](02_UBoot/03_Bootloader/03_LinkerScripts.md) |
| 03 · Device drivers | [Platform drivers](04_Drivers/04_Platform/01_PlatformDriver.md) | [GPIO driver in C](04_Drivers/05_GPIODriver/driver.c) |
| 04 · Interrupts | [UART and GIC](08_Interrupt/05_GIC/03_FullUart_GICInterface.md) | [Interrupt handler example](08_Interrupt/01_Interrupt_Programming/driver.c) |
| 05 · Concurrency | [Memory barriers](07_KernelThread/Kernel_Synchronization/09_Memory_Barriers.md) | [Read-copy-update](07_KernelThread/Kernel_Synchronization/07_RCU.md) |

## Debugging a board

- **I²C device missing?** Start with the [I²C debugging guide](04_Drivers/06_I2C_Driver/01_I2C_UART/03_DebugI2CDriver.md).
- **Too much work in an interrupt handler?** Review [bottom halves](08_Interrupt/00_Concepts/07_Bottom_Halves.md) to decide which work can be deferred.
- **Bringing up a camera?** Open the [camera subsystem guide](14_Camera_Subsystems/README.md).

## Get the examples

```bash
git clone https://github.com/nilprajapati97/02_Boot2Kernel.git
cd 02_Boot2Kernel
```

Choose one topic at a time. Before building a driver, check the target board, kernel version and configuration for that example.
