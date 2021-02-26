
## Product information
[EDM-G-IMX8MM](https://www.technexion.com/products/system-on-modules/edm-g/edm-g-compute-modules/detail/EDM-G-IMX8M-PLUS)

## Set up boot jumpers for different boot modes
### EDM-G-IMX8MP(SOM) with WB-EDM-G(Baseboard) 
<img src="https://www.technexion.com/wp-content/uploads/2021/02/wb-edm-g-imx8m-plus-top.png" width="200">

|Boot from serial download|Boot from eMMC of CPU module|Boot from SD of baseboard|
|---|---|---|
|<img src="https://raw.githubusercontent.com/wiki/TechNexion/u-boot-tn-imx/images/boot_mode/edm-g-imx8mp-wb_serial_download.png" width="250">|<img src="https://raw.githubusercontent.com/wiki/TechNexion/u-boot-tn-imx/images/boot_mode/edm-g-imx8mp-wb_emmc.png" width="250">|<img src="https://raw.githubusercontent.com/wiki/TechNexion/u-boot-tn-imx/images/boot_mode/edm-g-imx8mp-wb_sd.png" width="250">|


## Prepare toolchain for i.MX8

[Prepare toolchain for ARM64](https://www.technexion.com/support/knowledgebase/preparing-a-toolchain-for-building-arm-binaries-on-x86-hosts/)


## Compile u-boot
| Supported u-boot branch| Instructions| 
| ------------- |:-------------:|
| [tn-imx_v2020.04_5.4.70_2.3.0-next](https://github.com/TechNexion/u-boot-tn-imx/tree/tn-imx_v2020.04_5.4.70_2.3.0-next)| [here](imx8mm_uboot_v2018.03_4.14.98_2.0.0_ga)|

## Compile linux kernel
| Supported kernel branch| Instructions| 
| ------------- |:-------------:|
| [tn-imx_5.4.70_2.3.0-next](https://github.com/TechNexion/linux-tn-imx/tree/tn-imx_5.4.70_2.3.0-next)| [here](imx8mm_kernel_imx_4.14.98_2.0.0_ga)|

## The QCA wifi driver is an out-of-tree driver:

For QCA9377-3 SDIO interface, please use the driver below:   
* [TechNexion qcacld-2.0 tn-CNSS.LEA.NRT_3.0](https://github.com/TechNexion/qcacld-2.0/tree/tn-CNSS.LEA.NRT_3.0)

## Build Yocto for EDM-G-IMX8MP
* [Yocto 3.0 Zeus](https://github.com/TechNexion/tn-imx-yocto-manifest/tree/zeus_5.4.y-next)

## Use i.mx mfgtool "uuu" to flash yocto image into on-board eMMC:
[Use mfgtool "uuu" to flash eMMC](Use-mfgtool-%22uuu%22-to-flash-eMMC)

## Use u-boot UMS to update kernel and resize partition
[Use UMS to Update kernel and resize partition](Use-UMS-to-Update-kernel-and-resize-partition)

## Run FreeRTOS on Cortex-M4
[Run FreeRTOS on Cortex-M4](https://github.com/TechNexion/freertos-tn/blob/freertos_2.5.x_imx8/README.md)

## Change the extended device
[Use DTBO to change the extended device for i.mx8mm](Use-DTBO-to-change-extension-device)

## Test functions in Yocto 3.0
* [QCA9377 WIFI](Test-WIFI-under-Yocto)
* [QCA9377 BT](Test-BT-under-Yocto)
* [OV5645 MIPI-CSI2 camera](Test-OV5645-MIPI-CSI2-camera-for-i.mx8)   
* [Video playback with HW decoder](Video-playback-with-HW-decoder-for-i.mx8)