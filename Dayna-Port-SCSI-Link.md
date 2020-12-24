# DaynaPort SCSI/Link
## Links:
- Tiny SCSI Hackaday project - https://hackaday.io/project/18974/logs?sort=oldest
- Tiny SCSI source code - https://bitbucket.org/tinyscsi/tinyscsiemulator/src/master/
- Dayna Port Pictures, software & docs - http://www.bitsavers.org/pdf/apple/scsi/dayna/daynaPORT/
- Users guide: https://www.apple.asimov.net/documentation/macintosh/DaynaPORT_Pocket_SCSI_Link_Users_Guide_Sep95.pdf
- Drivers: https://vintageapple.org/macdrivers/network.shtml
- Pictures of the inside of the device: https://goughlui.com/2013/07/28/tech-flashback-daynaport-scsilink-t/
- Archive.org Drivers: https://web.archive.org/web/19961102041429/http://www.dayna.com/Dayna/techsup/drivers.html

## Atari Links:
- "FreeMint" Driver Implementation: https://github.com/freemint/freemint/tree/master/sys/sockets/xif/daynaport
- Setup instructions: https://sites.google.com/site/probehouse/networking-the-atari/networking-the-atari-st

## Models/variants
https://web.archive.org/web/19961102041639/http://www.dayna.com/Dayna/techsup/troubleshooting/scsitrouble.html

- DP0800	DaynaPORT SCSI/Link - BNC & AUI - Desktop
- DP0801	DaynaPORT SCSI/Link-T - 10BASE-T & AUI - Desktop
- DP0802	DaynaPORT SCSI/Link-3 -	10BASE-T, BNC & AUI - Desktop - https://web.archive.org/web/19961102041354/http://www.dayna.com/Dayna/specsheets/scsilink3.html
- DP0810	DaynaPORT SCSI/Link PB - BNC & AUI - PowerBooks
- DP0811	DaynaPORT SCSI/Link-T PB - 10BASE-T & AUI - PowerBooks
- DP0812	DaynaPORT SCSI/Link-3 PB - 10BASE-T, BNC & AUI - PowerBooks - https://web.archive.org/web/19961102041354/http://www.dayna.com/Dayna/specsheets/scsilink3.html
- DP0901	Pocket SCSI/Link-T - 10BASE-T - Desktop & PowerBooks - https://web.archive.org/web/19961102041346/http://www.dayna.com/Dayna/specsheets/pktscsi.html
- DP0902	Packet SCSI/Link-M - 10BASE-T & BNC - Desktop & PowerBooks - https://web.archive.org/web/19961102041346/http://www.dayna.com/Dayna/specsheets/pktscsi.html

# Farallon EtherMac SCSI
- Pictures: http://pictures.kyozou.com/pictures.aspx?id=0&prdet=6313459
- "made for Farallon by Dayna and is identical to the DaynaPORT DP0801"

# Farallon EtherMac MicroSCSI
- archived support page: https://web.archive.org/web/19980524084211/http://www.farallon.com:80/support/faqs/en/scsifaq.html
- Looks to be the same thing as a DaynaPort SCSI/Link-T (https://68kmla.org/forums/topic/29592-farallon-ethermac-adapter/)

# Sonic miniSCSI
- BSD Driver: http://members.iinet.net.au/~eyaleb/microSCSI/if_ssce.c
- According to forum post (https://www.applefritter.com/node/4959), this version should support OpenTransport

# Cabletron Systems EA419
From the BSD driver comments:
 * This is a weird device! It doesn't conform to the scsi spec in much
 * at all. About the only standard command supported is inquiry. Most
 * commands are 6 bytes long, but the recv data is only 1 byte.  Data
 * must be received by periodically polling the device with the recv
 * command.

- Ebay link: https://www.ebay.com/itm/Cabletron-Systems-EA419-SCSI-To-10Base-T-Adapter-With-Lanview/313320139796?hash=item48f355ec14:g:79EAAOSw4gRfwaOs


# Other interesting devices:
## USB XpressSCSI
USB 2.0 to SCSI adapter
- http://www.psism.com/usbxpressscsi.htm
