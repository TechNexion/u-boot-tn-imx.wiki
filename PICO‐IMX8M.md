## Product information
[PICO-IMX8M](https://www.technexion.com/products/system-on-modules/pico/pico-compute-modules/detail/PICO-IMX8M)
## Set up boot jumpers for different boot modes
### PICO-IMX8M(SOM) with PICO-PI-IMX8M(Baseboard) 
<img src="https://d15z4ngi7vchau.cloudfront.net/media/catalog/product/p/i/picopiimx8m-web.jpg" width="200">

|Boot from serial download|Boot from eMMC of CPU module|Boot from SD of baseboard|
|---|---|---|
|<img src="https://raw.githubusercontent.com/wiki/TechNexion/u-boot-tn-imx/images/boot_mode/pico-imx8m-pi_serial_download.png" width="250">|<img src="https://raw.githubusercontent.com/wiki/TechNexion/u-boot-tn-imx/images/boot_mode/pico-imx8m-pi_emmc.png" width="250">|<img src="https://raw.githubusercontent.com/wiki/TechNexion/u-boot-tn-imx/images/boot_mode/pico-imx8m-pi_sd.png" width="250">|

### PICO-IMX8M(SOM) with PICO-WIZARD(Baseboard) 
<img src="https://d15z4ngi7vchau.cloudfront.net/media/catalog/product/p/i/pico-wizard-imx8m.png" width="200">

|Boot from serial download|Boot from eMMC of CPU module|Boot from SD of baseboard|
|---|---|---|
|<img src="https://raw.githubusercontent.com/wiki/TechNexion/u-boot-tn-imx/images/boot_mode/pico-imx8m-wizard_serial_download.png" width="250">|<img src="https://raw.githubusercontent.com/wiki/TechNexion/u-boot-tn-imx/images/boot_mode/pico-imx8m-wizard_emmc.png" width="250">|<img src="https://raw.githubusercontent.com/wiki/TechNexion/u-boot-tn-imx/images/boot_mode/pico-imx8m-wizard_sd.png" width="250">|

## Impact of i.mx8mq silicon rev 2.1:

**20200722 update:**
```
i.mx8MQ silicon 2.0 is EOL. The new TechNexion i.mx8mq module will come with i.mx8MQ silicon 2.1.
Silicon 2.1 won't support Linux 4.9.51 and 4.9.88 BSP(Yocto 2.4). 
The reason is SPL can't boot on new silicon.
MfgTool v2 is based on Linux 4.9.51 BSP, so it can't apply for silicon 2.1(or newer) anymore.
```
Please change to use `uuu`(universal update utility): 
[Use mfgtool to flash eMMC (can't work on i.mx8mq silicon rev2.1) ](Use-mfgtool-to-flash-eMMC)

`uuu` is compatible with silicon 2.0, 2.1 and newer. 

```
The DDR frequency can not be lower than 667 MTS on i.mx8MQ silicon rev 2.0. So the DDR frequency changes between 3200/667 MTS in linux.
But the DDR frequency can be lower than 667 MTS on i.mx8MQ silicon rev 2.1. So the DDR frequency changes between 3200/400/100 MTS in linux.

Please update u-boot to add DDR train 100/400 MTS support in DDR timing settings: 
https://github.com/TechNexion/u-boot-tn-imx/commit/a5a39eea7f6762352c17a48d130a93f41a5362fd
```
## Prepare toolchain for i.MX8

[Prepare toolchain for ARM64](Prepare-toolchain-for-ARM64)


## Compile u-boot

| Supported u-boot branch| Instructions| 
| ------------- |:-------------:|
| [tn-imx_v2017.03_4.9.88_2.0.0_ga-test (can't work on i.mx8mq silicon rev 2.1)](https://github.com/TechNexion/u-boot-edm/tree/tn-imx_v2017.03_4.9.88_2.0.0_ga-test)| [here](pico_imx8mq_uboot_v2017.03_4.9.88_2.0.0_ga)| 
| [tn-imx_v2018.03_4.14.98_2.0.0_ga-stable](https://github.com/TechNexion/u-boot-tn-imx/tree/tn-imx_v2018.03_4.14.98_2.0.0_ga-stable)| [here](pico_imx8mq_uboot_v2018.03_4.14.98_2.0.0_ga)|


## Compile linux kernel

| Supported kernel branch| Instructions| 
| ------------- |:-------------:|
| [tn-imx_4.9.88_2.0.0_ga-test](https://github.com/TechNexion/linux/tree/tn-imx_4.9.88_2.0.0_ga-test)| [here](pico_imx8mq_kernel_imx_4.9.88_2.0.0_ga)|
| [tn-imx_4.14.98_2.0.0_ga-stable](https://github.com/TechNexion/linux-tn-imx/tree/tn-imx_4.14.98_2.0.0_ga-stable)| [here](pico_imx8mq_kernel_imx_4.14.98_2.0.0_ga)|

### The QCA wifi driver is an out-of-tree driver:

For QCA9377-3 SDIO interface, please use the driver below:   
* [TechNexion qcacld-2.0 tn-CNSS.LEA.NRT_3.0](https://github.com/TechNexion/qcacld-2.0/tree/tn-CNSS.LEA.NRT_3.0)

## Build Yocto for PICO-IMX8M
* [Yocto 2.4 Rocko](https://github.com/TechNexion/edm-yocto-bsp/tree/rocko_4.9.y_GA)
* [Yocto 2.5 Sumo](https://github.com/TechNexion/tn-imx-yocto-manifest/tree/sumo_4.14.y_GA-stable)

## How to use i.mx mfgtool to flash u-boot/kernel/yocto image into on-board eMMC:
[Use mfgtool "uuu" to flash eMMC](Use-mfgtool-%22uuu%22-to-flash-eMMC)

## Use u-boot UMS to update kernel and resize partition
[Use UMS to Update kernel and resize partition](Use-UMS-to-Update-kernel-and-resize-partition)

## Run FreeRTOS on Cortex-M4
[Run FreeRTOS on Cortex-M4](https://github.com/TechNexion/freertos-tn/blob/freertos_2.5.x_imx8/README.md)

## Change display settings
[Change default display to 5-inch MIPI-DSI panel](imx8m-change-display-mipi-dsi)

## Test functions in Yocto 2.5
* [QCA9377 WIFI](Test-WIFI-under-Yocto)
* [QCA9377 BT](Test-BT-under-Yocto)
* [OV5645 MIPI-CSI2 camera](Test-OV5645-MIPI-CSI2-camera-for-i.mx8)   
* [Video playback with HW decoder](Video-playback-with-HW-decoder-for-i.mx8)
* [TechNexion VoiceHat](https://github.com/TechNexion/tfa98xx/wiki)