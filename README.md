<div align="center">

![Boot2Kernel](https://capsule-render.vercel.app/api?type=waving&color=0:0A1A2E,50:1E3A5F,100:00BFFF&height=180&section=header&text=Boot2Kernel&fontSize=48&fontColor=ffffff)

[Boot2Kernel](https://github.com/nilprajapati97/02_Boot2Kernel) · [DesignDecode](https://github.com/nilprajapati97/01_DesignDecode) · [Systems Programming](https://github.com/nilprajapati97/11_Class_Training)

</div>

**Embedded Linux · Device drivers · I²C**

When an I²C peripheral stays silent, the first useful question is whether Linux reached the driver’s probe function. That distinction helps narrow the investigation to device creation, driver matching or a transaction on the bus.

## Follow an I²C transaction

1. [Read the protocol notes](04_Drivers/06_I2C_Driver/00_I2C_Protocol/01_I2C_Protocol.Md) to identify the address, direction and acknowledgement bits.
2. [Investigate boot-time failures](04_Drivers/06_I2C_Driver/00_I2C_Protocol/02_Failure_During_Bootup.md) when the device is missing during startup.
3. [Investigate probe failures](04_Drivers/06_I2C_Driver/00_I2C_Protocol/03_Failure_During_Probe.md) when the driver starts initialization but cannot finish.

![I²C byte read timing diagram](04_Drivers/06_I2C_Driver/00_I2C_Protocol/00_I2C_Read_Byte.png)

## A first debugging pass

| Observation | Check next |
| --- | --- |
| No device appears on the expected adapter | Controller registration, device tree status and bus numbering |
| The device exists but probe never runs | Compatible string, driver match table and module availability |
| Probe returns `-EPROBE_DEFER` | Dependencies such as regulators, clocks and GPIO providers |
| The address receives no ACK | Power, reset state, address configuration and bus waveform |

[Browse the driver notes](04_Drivers/)
