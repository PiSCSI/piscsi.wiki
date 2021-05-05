# FAQ

### What is this raSCSI thing? Why would I want one?

This is a SCSI emulator that is built on the Raspberry Pi Ultra Low Cost Computer platform. It will mount virtual CD-ROM's and Hard Drives directly into your sampler using the SCSI port on the back.

* Easy to use with a web-based admin interface
* Low cost ($60 for a basic setup, $150 for a high-end setup)
* Use wifi to transfer and back up files
* Effectively a CD-ROM jukebox that can manage dozens of ISO images without SD card swapping
* Create and mount hard drive images

If you get comfort from the clicking and clacking and whirring of old SCSI devices then the raSCSI isn't for you.  If you enjoy the thrill of wondering whether or not your Zip cartridge will save your sample editing session, we don't judge.

If you want to learn more about the best mass storage solution for vintage samplers then you should read on.

### Where do I buy one?


https://www.tindie.com/products/landogriffin/rascsi-macintosh-version/

### What else will I need?

**1 - A Raspberry Pi Host Computer**

The Zero +WH (with Wifi and Headers) works well or if you want more power the 4B models provide a performance boost. If you're planning on hooking up more USB storage or use Gigabit Ethernet for very fast transfer speeds, choose any 4B that fits your budget.  

Check out the [raSCSI compatibility page](https://github.com/akuker/RASCSI/wiki/Compatibility) if you are thinking of using an older 1/2/3 Raspberry Pi.

Current Raspberry Pi computers are found on the [RaPi project's product page](https://www.raspberrypi.org/products/).

**2 - USB Power Supply**

This is sold separately, you can include this when you purchase the Raspberry Pi or you can use a USB cable that you already own.  Make sure the connector matches the specific Raspberry Pi you will be using.

**3 - Micro-SD card**

As fast and as large as you are comfortable buying, minimum recommended is 16GB.

**4 - SCSI cable**

Check the tables below to see which cable you need for your sampler(s).  The raSCSI needs DB25 on one end and the appropriate connector for your sampler on the other.

**5 - Keyboard, Mouse, Monitor for setup**

To set up the device you will need a micro-HDMI cable, monitor, and USB keyboard and mouse.  Once it's set up you can put all those away.

### Is a case available?

We are actively working to get a groovy 3d printed case designed.  Sitting exposed on your desktop won't damage the raSCSI, just don't lick it by mistakte.

### Can I mount it inside the sampler?

Sure, but it will probably be better to keep it outside where it can stay fully ventilated.  This is healthy for both the raSCSI and your sampler.

### What SD card should I buy?

A CD-ROM image will have a maximum size of 650MB but most are in the 200-300MB range.  If you want to store 100 CD-ROM images on the Raspberry Pi and a dozen virtual hard drives then a 64 GB SD card will give you room to spare.  A 32 GB card will give you a comfortable amount of space, and 128GB or more will let you store a vast amount of content.

Remember that there is an awesome web admin interface that lets you transfer files directly onto the Raspberry Pi, so it's very easy to swap out CD-ROM images if you have a very large library stored on another computer somewhere.  You could also hook up an external USB 3.0 hard drive if you bought the Raspberry Pi 4B and use that as your raSCSI image library location.

It should also be noted that over the years of using SD cards in samplers that generic cards seem to have higher failure rates than name-brand cards. Also be aware that counterfeit name-brand SD cards are more common than you might think on auction sites.  Generally speaking, you get what you pay for.

### Can I connect multiple samplers at once?


### Can I connect my old Zip/Jaz/Hard Drive/CD-ROM at the same time?


### How is this different from a SCSI2SD? What about the BlueSCSI?

### How is this different from a Gotek (or Lotharek or Nalbanov) emulator?

### Should I buy the kit or preassembled version?

# Setup



# Troubleshooting



# Compatibility
The tables below show the testing status for all known samplers with SCSI.  It is usually a good idea to update a sampler to the final firmware version as most manufacturers improved SCSI compatibility and performance significantly using these updates.

### Akai S/Z

Model|Version|Connector|Max HD Size|Status
---|---|---|---|---
S950|ver|-|-|Not tested
S1000/S1000PB|ver|-|-|Not tested
S1100|ver|-|-|Not tested
S2800/S3000/S3200/CD3000|ver|-|-|Not tested
S3000XL/S3200XL/CD3000XL|ver|-|-|Not tested
S2000|ver|-|-|Not tested
S5000/S6000|ver|-|-|Not tested
Z4/Z8|ver|-|-|Not tested

### Akai MPC
Model|Version|Connector|Max HD Size|Status
---|---|---|---|---
MPC60/MPC60 mk2|ver|-|-|Not tested
MPC3000|ver|-|-|Not tested
MPC2000|ver|-|-|Not tested
MPC2000XL|ver|-|-|Not tested

### e-mu
Model|Version|Connector|Max HD Size|Status
---|---|---|---|---
Emulator III|ver|DB25|-|Not tested
Emulator IIIXS/XP|ver|CN50|-|Not tested
Emulator IV Classic|3.00b|CN50|-|Not tested
Emulator IV Classic|4.62|CN50|-|Working
Emulator IV Ultra|4.7|CN50|-|Working
Emax|ver|Plus 1.0|DB25|-|Not tested
Emax II|2.14|DB25|-|Not tested
ESI-32/ESI-4000/ESI-2000|3.02|CN50|Working

### Ensoniq
Model|Version|Connector|Max HD Size|Status
---|---|---|---|---
EPS 16+|ver|-|-|Not tested
ASR 10/88|ver|-|-|Not tested
ASR-X/ASR-X Pro|ver|-|-|Not tested

### Fairlight
Model|Version|Connector|Max HD Size|Status
---|---|---|---|---
CMI|ver|-|-|Not tested


### Kurzweil
Model|Version|Connector|Max HD Size|Status
---|---|---|---|---
K2000|ver|-|-|Not tested
K2500|ver|-|-|Not tested
K2600/K2661|ver|-|-|Not tested

### Peavey
Model|Version|Connector|Max HD Size|Status
---|---|---|---|---
SP/SP Plus/SXII|ver|-|-|Not tested


### Roland
Model|Version|Connector|Max HD Size|Status
---|---|---|---|---
S-550|ver|-|-|Not tested
W-30|ver|-|-|Not tested
S-750/S-770|ver|-|-|Not tested
S-760|ver|-|-|Not tested
SP-700|ver|-|-|Not tested
DJ-70mk2|ver|-|-|Not tested
XV-5080|ver|-|-|Not tested

### Synclavier
Model|Version|Connector|Max HD Size|Status
---|---|---|---|---
Synclavier|ver|-|-|Not tested


### Yamaha
Model|Version|Connector|Max HD Size|Status
---|---|---|---|---
A3000|ver|-|-|Not tested
A4000/A5000|ver|-|-|Not tested
EX5|ver|-|-|Not tested


# Performance Tests

## e-mu Tests

-|Configuration
---|---
Sampler|e-mu E-Synth Ultra (EOS 4.7)
Sample Library|e-mu Formula 4000 Analog Odyssey
Raspberry Pi|4B 8GB, Pi Zero
SD Card|Sandisk Ultra 32GB

Device|Analog Odyssey (32MB)|Vintage Combo (16MB)|Moog Synths (8MB)
---|---|---|---
raSCSI (4B 8GB)|0:31|0:17|0:09
raSCSI (pi Zero)|0:33|0:19|0:09
SCSI2SD 5.5|0:58|0:31|0:16
SCSI2SD 6.0|0:26|0:15|0:08

-|Configuration
---|---
Sampler|e-mu E-Synth Classic (EOS 4.62)
Sample Library|e-mu Formula 4000 Analog Odyssey
Raspberry Pi|4B 8GB
SD Card|Sandisk Ultra 32GB

Device|Analog Odyssey (32MB)|Vintage Combo (16MB)|Moog Synths (8MB)
---|---|---|---
raSCSI|0:50|0:30|0:16
SCSI2SD 5.5|1:10|0:41|0:21
SCSI2SD 6.0|0:51|0:32|0:16

-|Configuration
---|---
Sampler|e-mu ESI-4000 Turbo (v 3.02)
Sample Library|e-mu Formula 4000 Analog Odyssey
Raspberry Pi|4B 8GB
SD Card|Sandisk Ultra 32GB

Device|Analog Odyssey (32MB)|Vintage Combo (16MB)|Moog Synths (8MB)
---|---|---|---
raSCSI|1:40|0:53|0:27
SCSI2SD 5.5|1:39|0:53|0:27
SCSI2SD 6.0|1:39|0:53|0:27
