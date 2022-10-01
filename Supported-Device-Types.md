# Overview
This page summarizes the emulated device supported by RaSCSI, with notes on compatibility and device drivers for various platforms.

# Device Types
Device|Code|Supported Platforms|Notes
---|---|---|---
Hard Disk Drive|SCHD|all|
CD/DVD Drive|SCCD|all|The [Apple CD-ROM drivers](https://github.com/akuker/RASCSI/wiki/Drive-Setup#Mounting_CD_ISO_or_MO_images) are known to be picky about ISO images they will recognize
Removable Disk Drive|SCRM|all*|May depend on INQUIRY masquerading and proprietary device drivers, f.e. [Iomega Floptical](Iomega-Floptical)
Magneto-Optical Drive|SCMO|NeXT, X68000, etc.|
DaynaPORT SCSI/Link|SCDP|Macintosh, Atari ST|Requires [device drivers](Dayna-Port-SCSI-Link)
Host Bridge|SCBR|X68000|Enables ethernet networking and mounting a remote file system. Requires [device drivers](https://github.com/rdmark/RASCSI-X68k/wiki)
Host Services|SCHS|Atari ST|Enables remote control of the RaSCSI. Requires [device drivers](RaSCSI-Client-Tools)
Printer|SCLP|Atari ST|Requires [device drivers](RaSCSI-Client-Tools)
