
## Product information
[PICO-IMX8MM](https://www.technexion.com/products/system-on-modules/pico/pico-compute-modules/detail/PICO-IMX8M-MINI)

## Set up boot jumpers for different boot modes
### PICO-IMX8MM(SOM) with PICO-PI-IMX8M(Baseboard) 
<img src="https://d15z4ngi7vchau.cloudfront.net/media/catalog/product/p/i/picopiimx8mmini-web_2_1.jpg" width="200">

|Boot from serial download|Boot from eMMC of CPU module|Boot from SD of baseboard|
|---|---|---|
|<img src="https://raw.githubusercontent.com/wiki/TechNexion/u-boot-tn-imx/images/boot_mode/pico-imx8m-pi_serial_download.png" width="250">|<img src="https://raw.githubusercontent.com/wiki/TechNexion/u-boot-tn-imx/images/boot_mode/pico-imx8m-pi_emmc.png" width="250">|<img src="https://raw.githubusercontent.com/wiki/TechNexion/u-boot-tn-imx/images/boot_mode/pico-imx8m-pi_sd.png" width="250">|

### PICO-IMX8MM(SOM) with PICO-WIZARD(Baseboard) 
<img src="https://d15z4ngi7vchau.cloudfront.net/media/catalog/product/p/i/pico-wizard-imx8m.png" width="200">

|Boot from serial download|Boot from eMMC of CPU module|Boot from SD of baseboard|
|---|---|---|
|<img src="https://raw.githubusercontent.com/wiki/TechNexion/u-boot-tn-imx/images/boot_mode/pico-imx8m-wizard_serial_download.png" width="250">|<img src="https://raw.githubusercontent.com/wiki/TechNexion/u-boot-tn-imx/images/boot_mode/pico-imx8m-wizard_emmc.png" width="250">|<img src="https://raw.githubusercontent.com/wiki/TechNexion/u-boot-tn-imx/images/boot_mode/pico-imx8m-wizard_sd.png" width="250">|


## Prepare toolchain for i.MX8

[Prepare toolchain for ARM64](https://www.technexion.com/support/knowledgebase/preparing-a-toolchain-for-building-arm-binaries-on-x86-hosts/)


## Compile u-boot
| Supported u-boot branch| Instructions| 
| ------------- |:-------------:|
| [tn-imx_v2018.03_4.14.98_2.0.0_ga-stable](https://github.com/TechNexion/u-boot-tn-imx/tree/tn-imx_v2018.03_4.14.98_2.0.0_ga-stable)| [here](imx8mm_uboot_v2018.03_4.14.98_2.0.0_ga)|

## Compile linux kernel
| Supported kernel branch| Instructions| 
| ------------- |:-------------:|
| [tn-imx_4.14.98_2.0.0_ga-stable](https://github.com/TechNexion/linux-tn-imx/tree/tn-imx_4.14.98_2.0.0_ga-stable)| [here](imx8mm_kernel_imx_4.14.98_2.0.0_ga)|

## The QCA wifi driver is an out-of-tree driver:

For QCA9377-3 SDIO interface, please use the driver below:   
* [TechNexion qcacld-2.0 tn-CNSS.LEA.NRT_3.0](https://github.com/TechNexion/qcacld-2.0/tree/tn-CNSS.LEA.NRT_3.0)

## Build Yocto for PICO-IMX8MM
* [Yocto 2.5 Sumo](https://github.com/TechNexion/tn-imx-yocto-manifest/tree/sumo_4.14.y_GA-stable)

## Use i.mx mfgtool "uuu" to flash yocto image into on-board eMMC:
[Use mfgtool "uuu" to flash eMMC](Use-mfgtool-%22uuu%22-to-flash-eMMC)

## Use u-boot UMS to update kernel and resize partition
[Use UMS to Update kernel and resize partition](Use-UMS-to-Update-kernel-and-resize-partition)

## Run FreeRTOS on Cortex-M4
[Run FreeRTOS on Cortex-M4](https://github.com/TechNexion/freertos-tn/blob/freertos_2.5.x_imx8/README.md)

## Change display settings
[Change default display to 5-inch MIPI-DSI panel for i.mx8mm](imx8mm-change-display-mipi-dsi)

## Test functions in Yocto 2.5
* [QCA9377 WIFI](Test-WIFI-under-Yocto)
* [QCA9377 BT](Test-BT-under-Yocto)
* [OV5645 MIPI-CSI2 camera](Test-OV5645-MIPI-CSI2-camera-for-i.mx8)   
* [Video playback with HW decoder](Video-playback-with-HW-decoder-for-i.mx8)
* [TechNexion VoiceHat](https://github.com/TechNexion/tfa98xx/wiki)