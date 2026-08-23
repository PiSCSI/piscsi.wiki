# Compatibility

The original RaSCSI project was developed by GIMONS using the SCSI controller code of the [X68000](https://en.wikipedia.org/wiki/X68000) emulator XM6 TypeG as reference, and tested on a X68000 PRO with internal SASI and a genuine SCSI board, internal X68030 SCSI, and XVI Compact internal SCSI. It has been demonstrated working also with Mach-2.

Other users have reported it working on a first gen X68000, ACE, EXPERT, XVI, PRO2, SUPER, etc. It is safe to say that it has been proven working well on the X68000 platform. The SCSI interface of a SUPER or later is recommended. Multiple SCSI interfaces in one system work well too.

PiSCSI has inherited the general feature set of RaSCSI, and should be usable for mass storage device emulation on the X68000. However, in the December 2025 release the so-called *Host Bridge* device was removed due to bitrot. It was likely not functional for years before that. Therefore, the X68000 network interface and remote file system features are no longer available. We no longer distribute the X68000 Human68k native utilities and drivers either.

If these features are important to you, we recommend you checking out the original [RaSCSI project](https://github.com/RaSCSI/RaSCSI).
