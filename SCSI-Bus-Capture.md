This page is intended for developers only. Its no use to anyone else.

# Checkout and build scsimon
Right now, scsimon isn't included in the master branch. When [#7](/akuker/RASCSI/issues/7) is fixed, this page should be updated. I'm assuming scsimon will be merged into master before that issue is closed.

```
cd ~
git clone https://github.com/akuker/RASCSI.git
cd ~/RASCSI
git checkout scsimon
cd ~/RASCSI/src/raspberrypi/
# If this is a new Raspberry Pi OS install, you'll need to run this command:
sudo apt install libspdlog-dev
make all
```
== Special RaSCSI 1.5/1.6 modification ==
If you're using a RaSCSI version 1.5 or 1.6, you will need to make the following modification to your board. This will force all of the transceivers into a RECEIVE-ONLY mode.
<img src="images/rascsi_logo2_scaled.png">

<img src="images/rascsi_logo2_scaled.png" width="48">

<img src="./images/scsimon_mods.png" alt="Girl in a jacket" width="50" height="60"> 

<img src="./images/scsimon_mods.png" width="100"/>

Note: This tool hasn't been tested with RaSCSI board version 2.x.


= Capture data =



= Reviewing data =

