# Obtain/build RaSCSI board

# Install Raspberry Pi OS on a SD card
_It is possible to run RaSCSI with instant-on bare-metal software (without an OS). However, that functionality isn't described here. Refer to_ [[http://retropc.net/gimons/rascsi_bm/index.html]]

Any reasonably modern version of Linux should work, but the functionality has been tested on the Raspberry Pi OS (formerly known as "Raspbian). Download the image from the Raspberry Pi foundation and program it to a blank SD card. (8GB or bigger is probably best)
* https://www.raspberrypi.org/downloads/

You can use the Raspberry Pi Imager software. Or, I used "Rufus"[[https://rufus.ie/]] to program the Raspberry Pi OS image. 

Once you have the Raspberry Pi OS installed, configure the networking. You can use WiFi [[https://www.raspberrypi.org/documentation/configuration/wireless/README.md]] or wired Ethernet [[https://www.raspberrypi.org/documentation/configuration/tcpip/README.md]].

# Clone & build the RaSCSI software
1. Log into the Raspberry Pi. (The default username/password are pi/raspberry. You should change the password as soon as you log in!)
2. Open a terminal window
3. Enter the following commands to clone the Git repository, build the code, and install it.  
>    cd ~  
>    git clone https://github.com/akuker/RASCSI.git  
>    cd ~/RASCSI/src/raspberry  
>    make  
>    # NOTE: make install is not implemented yet!!!  
>    # For now, use the commands:
>    #     sudo cp ~/RASCSI/src/raspberry/rascsi /usr/local/bin
>    #     sudo cp ~/RASCSI/src/raspberry/rasctl /usr/local/bin
>    sudo make install  

# Automatically start the RaSCSI software


[Unit]
Description=Force ens5f5 ethernet interface to 100Mbps
Requires=Network.target
After=Network.target

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/usr/sbin/ethtool -s ens5f5 wol d
ExecStop=/usr/sbin/ethtool -s ens5f5 wol g

[Install]
WantedBy=multi-user.target


