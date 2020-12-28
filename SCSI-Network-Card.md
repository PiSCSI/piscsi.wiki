# SCSI Network Card emulation
The aim is to provide network capabilities through SCSI interface emulated by RaSCSI.
This documentation is for developer who would like to contribute to this project.


## Current status
This is not yet ready and still under development.
Packets go through `ras0` tun/tap and are read by RaSCSI service, and are sent to SCSI. I haven't been able to verify the packet arrived on the Mac yet.

## How does it work?
Packets can come from `wlan0` or from localhost, they are sent to a tun/tap virtual interface named `ras0`.
The RaSCSI software connects to `ras0` and reads the packets, then write those packets to the SCSI interface.
On the Mac, the device driver, reads the packets from the SCSI physical port of the Mac and provide them to the System.
Same operation happen in the other direction when packets are sent from the Mac to the SCSI (thanks the driver).
RaSCSI reads the packets from the SCSI emulation and write then to the virtual network interface `ras0`, packets can then travel to the internet through `wlan0`.

```
 
 [  wlan0   ] <---> [   ras0      ] <---> [ RaSCSI + SCSI NIC Emulation ] <---> SCSI <--> [ Mac OS Device Driver ] <-> [ Mac System ]
 [ internet ]       [ tun virtual ]       [ read packets from ras0 and  ]
                    [  interface  ]       [ write them to the SCSI.     ]
                                          [ read the packets from SCSI  ]
                                          [ and write them to ras0.     ]

```

## Tools to debug network
In order to debug how the packets are being transferred these tools can be useful.

```
sudo apt-get install iputils-arping tcpdump
```



# Setup the tun/tap interface
Notice that the IP address is **hardcoded** for now. If this doesn't suits you, please update `devices/ctapdriver.cpp:83`
```
sudo ip tuntap add ras0 mode tap user root
sudo ip link set ras0 up
sudo ifconfig ras0 inet 192.168.0.1/8 up
sudo route add -net 192.168.0.1 netmask 255.255.255.0 dev ras0
```

## make sure that wlan0 is your internet network interface
```
sudo echo 1 >/proc/sys/net/ipv4/ip_forward
sudo iptables -t nat -A POSTROUTING -o wlan0 -j MASQUERADE
```

# Setting up RaSCSI with SCSI Ethernet support
## Checkout the code
You will need to clone the repository, and the switch to the daynaport or nuvolink branch.
```
git checkout daynaport
git pull
```

## Stop any RaSCSI running instance
sudo systemctl stop rascsi

## Compile with debug mode enabled
go to the source folder
```
cd ~/RASCSI/src/raspberry
make clean
make all CONNECT_TYPE=FULLSPEC DEBUG=1
sudo make install CONNECT_TYPE=FULLSPEC DEBUG=1
```

### Start the new version
```
sudo systemctl start rascsi
sudo systemctl status rascsi
```

### attach the NuvoLink or DaynaPort virtual card to RASCSI
```
rasctl -c attach -i 4 -t nuvolink
# or
rasctl -c attach -i 4 -t daynaport
```

# Install NuvoLink or DaynaPort Driver
On the Macintosh you will need to install either the NuvoLink or Daynaport driver:

- [NuvoLink Drivers](https://macintoshgarden.org/apps/nuvolink)
- [DaynaPort Drivers](https://macintoshgarden.org/apps/daynaport-drivers)
- [DaynaPort ISO Disk Image (works with RaSCSI)](http://www.bitsavers.org/pdf/apple/scsi/dayna/daynaPORT/)
- [Both are available here](https://vintageapple.org/macdrivers/network.shtml)


# Debugging
## check the logs
```
tail -f /var/log/rascsi.log
```

## Tools
### arping
```
arping -c 5 -I ras0 D6:90:8C:7A:17:6E
arping -c 5 -I ras0 192.168.0.1
```

### TCP Dump
Filter tcp traffic on the tun/tap interface
```
sudo tcpdump -I ras0 tcp
```


