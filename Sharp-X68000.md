# Introduction

The original RaSCSI project was developed by GIMONS using the SCSI controller code of the [X68000](https://en.wikipedia.org/wiki/X68000) emulator XM6 TypeG as reference. Before being forked, it was thoroughly tested on a range of X68000 models and SCSI interfaces. See this discussion on [Japanese home PC compatibility](https://github.com/PiSCSI/piscsi/wiki/Compatibility#japanese-home-pcs) for more information.

## OS Support

Human68k 3.02 is recommended to use the full range of features, because the network interface and remote file system features are provided by the Human68k device drivers. However, SCSI storage devices will work well on NetBSD and other operating systems.

## X68000 Features

PiSCSI implements a virtual SCSI device called the Host Bridge in order to bridge the Raspberry Pi host system and the X68000. When used together with special Human68k device drivers, a number of features are enabled:

- RASDRV.SYS – Remote file system driver
- RASETHER.SYS – Ethernet driver

The Host Bridge is also used by:

- RASCTL.X – PiSCSI remote control app

You can either build them from C source code or use the binaries distributed on the RASDRIVER.XDF and RASDRIVER.HDS hard disk images. For convenience, it is recommended to mount these image directly with PiSCSI to easily get the drivers as well as other support programs on to your X68000 system.

The source code and binaries can be retrieved from the parent [RaSCSI project](https://github.com/RaSCSI/RaSCSI).

### Ethernet driver

Provides equivalent networking functionality of a Neptune-X Ethernet adapter, which is an Ethernet box that's connected over the SCSI bus. It uses a TAP device on the Raspberry Pi to translate network traffic. Similar to Ether+.

It was developed while referencing Shi-MAD's ether_ne.sys ver0.03 +M01 +1 +L12 driver which itself is a modified version of the ether_ne.sys driver for the ISA bus bridge Ethernet adapter Neptune-X.

It is also possible to use the original Neptune-X driver with the PiSCSI Host Bridge.

### Host File System driver

Provides a similar functionality as WindrvXM, which is the de-facto standard for file sharing between host and X68000 emulators. This makes it possible to mount the Raspberry Pi file system as a remote drive by connecting the X68000 to the host using a Host Bridge device.

You can attach the Host Bridge device to PiSCSI just like any other device, either by passing 'bridge' as the file parameter, or using the 'scbr' device type.

### RASCTL.X

Similarly to `scsictl` for PiSCSI on the host side, a utility has been implemented as a Human68k executable called RASCTL.X which enables you to attach, detach, change media, set protection flags, stop piscsi, and shut down the Raspberry Pi from the X68000 system.

## Network Connection

The Ethernet driver (RASETHER.SYS) attaches to the Bridge device to send and receive packets.

In the following example, the TAP interface on the Raspberry Pi is assigned IP address 192.168.68.1, while the X68000 is configured with 192.168.68.3.

(At the time of writing, it is unclear if DHCP is an option.)

### Configure the X68000

RASETHER.SYS is simply a retooled version of the Neptune-X driver, so the usage is exactly the same. You need to configure the X68000 environment for network access, for which there are instructions elsewhere on the Web.

Below are configuration fragments you can integrate with your Human68k CONFIG.SYS and AUTOEXEC.BAT.

#### CONFIG.SYS

```cfg
  PROCESS    = 3 10 10
  DEVICE    = \NETWORK\RASETHER.SYS
```

#### AUTOEXEC.BAT

```cfg
  SET SYSROOT=A:/NETWORK/
  SET temp=A:\
  SET tmp=A:\
  SET HOME=A:/NETWORK/ETC/
  SET HOST=X68000
  XIP.X
  IFCONFIG.X lp0 up
  IFCONFIG.X en0 192.168.68.3 netmask 255.255.255.0 up
  INETDCONF.X +router 192.168.68.1 -rip
  INETDCONF.X
```

### Supported options

The following options can be passed to the driver.

```txt
-tx [x is a number] : Specify a trap where x is a number between 0 and 6. 
                      However, if the specified trap number is in use, 
                      it will autodetect another available number starting at 0.

-n                  : Don't use trap with the API
```

Extended options for RASETHER

```txt
-px [x is a number] : Receive packet polling interval. 1 is default.
                      1 means a polling interval of about 16ms.
                      Max setting is 8. Each increment adds about 16ms to the interval.

-ix [x is a number] : The interrupt approach that polling will use.
                      Default is 0 which uses MFP FPIP interrupt (V-DISP).
                      1 means Timer-A interrupt.
```

### Configure the Raspberry Pi

TODO

## Host Filesystem Integration

PiSCSI provides similar functionality to Windrv and WindrvXM that are commonly used with X68000 emulators XM6/XM6 Kai/TypeG. Using the RASDRV.SYS driver you can mount and access the Raspberry Pi file system from your X68000 and carry out any file operations.

Registering the device driver is simple. F.e. add this to latter part of CONFIG.SYS:

```cfg
DEVICE    = \SYS\RASDRV.SYS
```

By default, the Raspberry Pi's root directory gets mounted. When the device driver gets loaded, it will indicate which drive is getting mounted. To mount other directories aside from root, specify the the file system path. For instance, to mount /home/pi and /home/pi/data :

```cfg
DEVICE    = \SYS\RASDRV.SYS /home/pi/app /home/pi/data
```

By specifying multiple directories, each of them gets mounted as a separate drive.

If you're using SUSIE, please configure RASDRV.SYS to be loaded before SUSIE. It has been reported that it does not get detected if loaded afterwards.

For other options, refer to the documentation for WindrvXM.

## Supported Disk Images

The X68000 can use generic SCSI hard drive images, MO and CD-ROM images, which are documented elsewhere on this wiki. It also uses SASI images which is an older protocol standard.

Disk images with the '.hdf' file ending that were created by the X68000 emulator XM6 TypeG can be mounted by RaSCSI and used on a real X68000.

### SASI Disk Drives

SASI images use the 'hdf' file extension. Recommended image sizes are 10,441,728 bytes, 20,748,288 bytes, or 41,496,576 bytes (corresponding to 10MB / 20MB / 40MB hard drives). You can also mount images between 10M to 512MB in size, as long as they are multiples of 256 bytes.

### SCSI Magneto-Optical (MO) Disks

MOS file format (extension '.mos'). On the X68000 platform, the MO image size should be one of the following 4 types.

- 128MB type (127,398,912 bytes)
- 230MB type (228,518,400 bytes)
- 540MB type (533,248,000 bytes)
- 640MB type (635,600,896 bytes)

128MB, 230MB, 540MB should use a block size of 512 bytes, and 640MB should use 2048 bytes.

Note that on other platforms, the size / block size of MO drives are not limited to these values.

### SCSI CD-ROM

ISO file format (extension '.iso', ISO9660 standard). Mode 1 (2048 bytes/sector) supports both files that store only data and files that are recorded in RAW format.

### Disk Image Creation

PiSCSI share a heritage with the X68000 emulator known as XM6 TypeG. As such, you can use the disk image creation functionality under the "Tools" menu of XM6 TypeG. In addition, by following the file format specifications outlined elsewhere, you can create an empty image file with a command like this:

```sh
dd if=/dev/zero of=HARDDISK.HDS bs=512 count=204800
```

Or use the disk image creation facility of the PiSCSI Web Interface.

## Miscellaneous Remarks

- The X68000 can use all SCSI IDs 0-7 freely. However, normally when the computer itself is the initiator, it gets assigned one of the SCSI IDs, so in reality only up to 7 devices can be connected.
- It is possible to boot the X68000 system from a PiSCSI drive.
- Performance tests by DSKBENCH suggests that R/W performance is at least at par with a physical drive (at least SCSI1.)

## Acknowledgements

The information on this page is in part derived from the RaSCSI documentation by GIMONS. A special thanks to him for the hard work, research, and testing that went into the creation of RaSCSI!
