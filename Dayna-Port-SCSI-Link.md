# DaynaPort SCSI/Link
The current working copy of the DaynaPort SCSI Link command set is available here: [DaynaPort Command Set](./Dayna-Port-Command-Set).

<a href="images/DaynaPort_1.jpg"><img src="images/DaynaPort_1.jpg" alt="DaynaPort Image 1" width="200"></a>
<a href="images/DaynaPort_2.jpg"><img src="images/DaynaPort_2.jpg" alt="DaynaPort Image 2" width="200"></a>
<a href="images/DaynaPort_3.jpg"><img src="images/DaynaPort_3.jpg" alt="DaynaPort Image 3" width="200"></a>
<a href="images/DaynaPort_4.jpg"><img src="images/DaynaPort_4.jpg" alt="DaynaPort Image 4" width="200"></a>

The Farralon EtherMac is probably [identical to the DaynaPort SCSI/Link-T](https://68kmla.org/forums/topic/29592-farallon-ethermac-adapter/)

# **PRELIMINARY** setup and usage instructions
Some notes:
- All of the code for this is on the `daynaport` branch. Use the following instructions to download/build this branch:
```
cd ~  
git clone https://github.com/akuker/RASCSI.git  
cd ~/RASCSI
git checkout daynaport
cd ~/RASCSI/src/raspberrypi 
make all CONNECT_TYPE=FULLSPEC DEBUG=1
# If you already have the RaSCSI service running, you'll need to run:
sudo systemctl stop rascsi
sudo make install CONNECT_TYPE=FULLSPEC DEBUG=1
# You may also need to run the following command to re-load the daemon configuration. (Linux will warn you if you do)
sudo systemctl daemon-reload
sudo systemctl start rascsi
sudo apt-get install bridge-utils
./setup_bridge.sh
rasctl -c attach -i 3 -t daynaport
```
- After you start the RaSCSI service, **but BEFORE YOU POWER ON THE MAC**, you need to run the src/raspberrypi/setup_bridge.sh script. You should see a 'rascsi_bridge' get created. Example output below
  - During startup, the Mac will 'enable' the interface, which causes RaSCSI to attach the ras0 device to the bridge.

```
pi@rascsi:~/RASCSI/src/raspberrypi $ ./setup_bridge.sh 
Bridge config:
bridge name	bridge id		STP enabled	interfaces
rascsi_bridge		8000.dca6321c4e69	no		eth0
pi@rascsi:~/RASCSI/src/raspberrypi $ 
```

- After the Mac powers on, you should see ras0 listed under the interfaces when you run 'brctl show' on Linux
  - If you need to manually add ras0 to the bridge, you can do so with the following command:
```
sudo brctl addif rascsi_bridge ras0
```
- The setup_bridge.sh script is hard-coded to use eth0 only. You may modify this to use other wired interfaces. Wifi interfaces may not work.
  - Most wifi routers will prevent multiple MAC addresses from using the same wifi radio. You will likely need to set up NAT on your Raspberry Pi to get this work.
- Only the DEBUG build works. You MUST build with the "DEBUG=1" appended to your make command. 
- SCSIProbe can see that something is there, but only returns it as a dot. SCSIProbe doesn't understand the Inquiry response
(The real Daynaport is the same way)
- To create one at startup, just use the filename "daynaport"... so "rascsi -ID3 daynaport"
- Right now, its hard coded to use a specific MAC address. Only use one of these on any network at a time (for now)

# Links:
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

# Models/variants
https://web.archive.org/web/19961102041639/http://www.dayna.com/Dayna/techsup/troubleshooting/scsitrouble.html

- DP0800	DaynaPORT SCSI/Link - BNC & AUI - Desktop
- DP0801	DaynaPORT SCSI/Link-T - 10BASE-T & AUI - Desktop
- DP0802	[DaynaPORT SCSI/Link-3 -	10BASE-T, BNC & AUI - Desktop](https://web.archive.org/web/19961102041354/http://www.dayna.com/Dayna/specsheets/scsilink3.html)
- DP0810	DaynaPORT SCSI/Link PB - BNC & AUI - PowerBooks
- DP0811	DaynaPORT SCSI/Link-T PB - 10BASE-T & AUI - PowerBooks
- DP0812	[DaynaPORT SCSI/Link-3 PB - 10BASE-T, BNC & AUI - PowerBooks](https://web.archive.org/web/19961102041354/http://www.dayna.com/Dayna/specsheets/scsilink3.html)
- DP0901	[Pocket SCSI/Link-T - 10BASE-T - Desktop & PowerBooks](https://web.archive.org/web/19961102041346/http://www.dayna.com/Dayna/specsheets/pktscsi.html)
- DP0902	[Packet SCSI/Link-M - 10BASE-T & BNC - Desktop & PowerBooks](https://web.archive.org/web/19961102041346/http://www.dayna.com/Dayna/specsheets/pktscsi.html)

