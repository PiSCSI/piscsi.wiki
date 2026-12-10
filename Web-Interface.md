# Setup PiSCSI Web Interface

***Note:*** The PiSCSI Web Interface has no user authentication mechanism, so make sure to run it only in a private network.

These instructions assume you've worked through the [[Setup Instructions]] and [[Drive Setup]] articles. If you have not done so already, visit those pages first, as there are dependencies in this article that rely on those instructions being completed already.

## Install dependencies for the web interface

For baseline functionality of the Web Interface, install the following packages:

```sh
sudo apt install genisoimage unar dosfstools groff man2html
```

If you want the ability to create HFS (Classic Mac OS) volumes, do:

```sh
./easyinstall.sh --run-choice=7
```

This compiles and installs hfdisk and hfsutils, as well as old Mac hard disk drivers.

## Install PiSCSI Web Interface

The preferred way to install the software is via the Debian deb binary packages distributed with PiSCSI releases.

Go to the release page for the latest version and download Debian deb packages for your RPi model.
As an example, the v26.08.01 release version:

| Hardware | PiSCSI Package |
| --- | --- |
| 64 bit ARM (RPi 2 v1.2 and later) | `piscsi-web_26.8.1-1_arm64.deb` |
| 32 bit ARMv7 (RPi 2 v1.1) | `piscsi-web_26.8.1-1+armv7_armhf.deb` |
| 32 bit ARMv6 with hard float (1st gen Zero and Zero W) | `piscsi-web_26.8.1-1+armv6_armhf.deb` |

Using the 64 bit ARM package, for instance:

```sh
sudo dpkg -i piscsi-web_26.8.1-1_arm64.deb
```

If dpkg tells you a required package is missing, install said package with apt and try again.

## Using the Web Control Interface

Using the web interface is pretty straight forward. The next steps help you find the IP address of your Raspberry Pi, and provide some screenshots on what it should look like.

**1.** First we to determine the IP address of the Raspberry Pi using `ip addr show`. The output of `ip addr show` will look different depending on your Raspberry Pi model, and if you're using a wired or wireless network connection. In this example we are using a Raspberry Pi Zero W, with a wireless interface but no wired interface. The name of the wireless interface is wlan0, and you are looking for the `inet` value.

```sh
pi@piscsi:~ $ ip addr show
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
2: wlan0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
    link/ether b8:27:eb:24:ff:c2 brd ff:ff:ff:ff:ff:ff
    inet 10.0.0.185/24 brd 10.0.0.255 scope global dynamic noprefixroute wlan0
       valid_lft 149455sec preferred_lft 127855sec
    inet6 2601:602:8d80:5560::cf50/128 scope global dynamic noprefixroute
       valid_lft 581444sec preferred_lft 581444sec
    inet6 2601:602:8d80:5560:6c4c:e42:8c89:b7af/64 scope global dynamic mngtmpaddr noprefixroute
       valid_lft 299sec preferred_lft 299sec
    inet6 fe80::baa1:881a:aa:cbca/64 scope link
       valid_lft forever preferred_lft forever
```

In our example, the IPv4 IP address of the Pi is 10.0.0.185

**2.** In a web browser, use the IP address you just found like this `http://<YOUR IP>`. In our example above, the IP is 10.0.0.185, so we would enter `http://10.0.0.185` into our web browser.

![piscsi address](images/rascsi_address_211001.png)

**3.** You've arrived!  From here, you can insert/eject CD-ROM images, upload new disk images to the Raspberry Pi, or create new blank hard disk images. It should look similar to the following screenshot:

![piscsi ui example](images/rascsi_ui_example_211001.png)

## Using the web interface directly from your Mac

If your Mac has a network connection, and can communicate with your Raspberry Pi, you can manage PiSCSI from that computer.

The functionality of the web interface has been tested with the following "vintage" web browsers. The formatting doesn't look as good as a modern browser, but its still fully usable!

* Netscape 3.x
* Netscape 4.8.x
* MacWeb 2.0

![piscsi ui vintage](images/rascsi_ui_vintage_211001.png)
