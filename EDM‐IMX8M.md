## Product information
[EDM-IMX8M](https://www.technexion.com/products/system-on-modules/edm/edm-modules/detail/EDM-IMX8M)

[Prepare toolchain for ARM64](Prepare-toolchain-for-ARM64)


## Set up boot jumpers for different boot modes
### EDM-IMX8M(SOM) with EDM-WIZARD(Baseboard)

### Refer boot mode table on EDM-WIZARD
![edm-imx8m-wizard_boot-mode.png](images/boot_mode/edm-imx8m-wizard_boot-mode.png)
### Boot from serial download (01100110)
![edm-imx8m-wizard_serial_download.png](images/boot_mode/edm-imx8m-wizard_serial_download.png)
### Boot from eMMC of CPU module (01100101)
![edm-imx8m-wizard_emmc.png](images/boot_mode/edm-imx8m-wizard_emmc.png)
### Boot from SD of baseboard (10111001)
 Need rework EDM-IMX8M SDIO part and plug-in CLIX-SD onto EDM-WIZARD board
 ![edm-imx8m-wizard_sd.png](images/boot_mode/edm-imx8m-wizard_sd.png)


## Compile u-boot

| Supported u-boot branch| Instructions| 
| ------------- |:-------------:|
| [tn-imx_v2018.03_4.14.98_2.0.0_ga-stable](https://github.com/TechNexion/u-boot-tn-imx/tree/tn-imx_v2018.03_4.14.98_2.0.0_ga-stable)| [here](pico_imx8mq_uboot_v2018.03_4.14.98_2.0.0_ga)|


## Compile linux kernel

| Supported kernel branch| Instructions| 
| ------------- |:-------------:|
| [tn-imx_4.14.98_2.0.0_ga-stable](https://github.com/TechNexion/linux-tn-imx/tree/tn-imx_4.14.98_2.0.0_ga-stable)| [here](pico_imx8mq_kernel_imx_4.14.98_2.0.0_ga)|

### The QCA wifi driver is an out-of-tree driver:

For QCA9377-3 SDIO interface, please use the driver below:   
* [TechNexion qcacld-2.0 tn-CNSS.LEA.NRT_3.0](https://github.com/TechNexion/qcacld-2.0/tree/tn-CNSS.LEA.NRT_3.0)

## Build Yocto for EDM-IMX8M
* [Yocto 2.4 Rocko](https://github.com/TechNexion/edm-yocto-bsp/tree/rocko_4.9.y_GA)
* [Yocto 2.5 Sumo](https://github.com/TechNexion/tn-imx-yocto-manifest/tree/sumo_4.14.y_GA-stable)

## How to use i.mx mfgtool to flash u-boot/kernel/yocto image into on-board eMMC:
[Use mfgtool "uuu" to flash eMMC](Use-mfgtool-%22uuu%22-to-flash-eMMC)

[Use mfgtool to flash eMMC (legacy way) ](Use-mfgtool-to-flash-eMMC)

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
