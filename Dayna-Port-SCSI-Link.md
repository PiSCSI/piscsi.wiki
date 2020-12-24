# DaynaPort SCSI/Link
Links:
- Tiny SCSI Hackaday project - https://hackaday.io/project/18974/logs?sort=oldest
- Tiny SCSI source code - https://bitbucket.org/tinyscsi/tinyscsiemulator/src/master/
- Dayna Port Pictures, software & docs - http://www.bitsavers.org/pdf/apple/scsi/dayna/daynaPORT/
- Users guide: https://www.apple.asimov.net/documentation/macintosh/DaynaPORT_Pocket_SCSI_Link_Users_Guide_Sep95.pdf
- Drivers: https://vintageapple.org/macdrivers/network.shtml
- Pictures of the inside of the device: https://goughlui.com/2013/07/28/tech-flashback-daynaport-scsilink-t/

Atari Links:
- "FreeMint" Driver Implementation: https://github.com/freemint/freemint/tree/master/sys/sockets/xif/daynaport
- Setup instructions: https://sites.google.com/site/probehouse/networking-the-atari/networking-the-atari-st

# Farallon EtherMac MicroSCSI
- archived support page: https://web.archive.org/web/19980524084211/http://www.farallon.com:80/support/faqs/en/scsifaq.html
- Looks to be the same thing as a DaynaPort SCSI/Link-T (https://68kmla.org/forums/topic/29592-farallon-ethermac-adapter/)

# Sonic miniSCSI
- BSD Driver: http://members.iinet.net.au/~eyaleb/microSCSI/if_ssce.c
- According to forum post (https://www.applefritter.com/node/4959), this version should support OpenTransport

# Cabletron
From the BSD driver comments:
 * This is a weird device! It doesn't conform to the scsi spec in much
 * at all. About the only standard command supported is inquiry. Most
 * commands are 6 bytes long, but the recv data is only 1 byte.  Data
 * must be received by periodically polling the device with the recv
 * command.


# Other interesting devices:
## USB XpressSCSI
USB 2.0 to SCSI adapter
- http://www.psism.com/usbxpressscsi.htm
