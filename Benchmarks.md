# Overview
Below are some benchmarks comparing the RaSCSI running on different variants of Raspberry Pi's, along with the SCSI2SD version 5 and an original Apple hard drive as a comparison.

# Test results
## Overall Disk scores

## Disk Read Scores

## Disk Write scores



# Test setups
## Common components
Macintosh Quadra 840av
* 68040 Processor at 40MHz
* 128MB RAM
* 1MB VRAM
* Seagate ST3600N 500MB HD w/stock Apple firmware
* Drive cache configured at 128KB
* Norton Disk Doctor - System Info used to measure the results.

## RaSCSI - Raspberry Pi 4
Raspberry Pi 4, Model B
* 1.5GHz ARM Cortex-A72 - Quad core
* 4GB RAM
* Samsung 32GB EVO Plus SD Card
* Raspberry Pi OS - 2020-05-27-raspios-buster-full-armhf
* [https://github.com/akuker/RASCSI-68kmlaver/tree/dual_connector](RaSCSI - akuker version 1.5)

## RaSCSI - Raspbery Pi 2
* 900MHz ARM Cortex 7 - Quad core
* 1GB RAM
* Samsung 32GB EVO Plus SD Card
* Raspberry Pi OS - 2020-05-27-raspios-buster-full-armhf
* [https://github.com/akuker/RASCSI-68kmlaver/tree/dual_connector](RaSCSI - akuker version 1.5)

## RaSCSI - Raspberry Pi Zero
* 1GHz ARM11 - Single core
* 512MB RAM
* Samsung 32GB EVO Plus SD Card
* Raspberry Pi OS - 2020-05-27-raspios-buster-full-armhf
* [https://github.com/akuker/RASCSI-68kmlaver/tree/dual_connector](RaSCSI - akuker version 1.5)

## SCSI2SD
* Version v5.0a
* Firmware version 4.8.04
* Samsung 32GB EVO Plus SD Card

