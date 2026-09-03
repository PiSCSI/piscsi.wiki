# Overview

This page summarizes the emulated device supported by PiSCSI, with notes on compatibility and device drivers for various platforms. When emulating devices PiSCSI is working in SCSI Target Mode, but with the FULLSPEC board it also supports SCSI Initiator Mode. The scsidump tool operates in initiator mode.

## Device Types

Device|Key|Supported Platforms|Notes
---|---|---|---
Hard Disk Drive|SCHD|all|
CD/DVD Drive|SCCD|all|The [Apple CD-ROM drivers](https://github.com/piscsi/piscsi/wiki/Drive-Setup#Mounting_CD_ISO_or_MO_images) in combination with PiSCSI is known to lead to incompatibility with particular ISO images
Removable Disk Drive|SCRM|all*|*Functionality may depend on INQUIRY masquerading and proprietary device drivers, f.e. [Iomega Floptical](Iomega-Floptical)
Magneto-Optical Drive|SCMO|NeXT, X68000, Atari ST/TT/Falcon, etc.|
DaynaPORT SCSI/Link|SCDP|Macintosh, Atari ST/TT/Falcon, etc.|Requires [device drivers](Dayna-Port-SCSI-Link)
Host Bridge|SCBR|X68000|Enables ethernet networking and mounting a remote file system. Requires [device drivers](Sharp-X68000)
Host Services|SCHS|Atari ST/TT/Falcon|Enables remote control of the PiSCSI. Requires [device drivers](PiSCSI-Client-Tools)
Printer|SCLP|Atari ST/TT/Falcon|Requires [device drivers](PiSCSI-Client-Tools)
Tape (Streamer)|SCTP|all|

## Image Types

When you attach an image file that uses a supported file ending, the device type will be detected automatically. See the [piscsi manual page](https://piscsi.github.io/piscsi/piscsi.html) for a description of recognized image file types.
