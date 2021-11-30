Frequently Asked Questions about RaSCSI.

= My RaSCSI is running very hot -- is this normal? =

The four SN74LS641-1 transceiver ICs that drive the SCSI bus on the RaSCSI are known to run hot. These chips are [rated for 70°C](https://68kmla.org/bb/index.php?threads/rascsi-development-thread.6868/page-25#post-426873) so as long as they are kept below this temperature they should be fine. Some users have [attached heatsinks](https://github.com/akuker/RASCSI/issues/484#issuecomment-980522338) to their RaSCSIs as a precaution, but this is not mandatory.

= What is 68kmla? =

[https://68kmla.org/forums/ 68kmla] is the “68k Mac Liberation Army”. Its a group of vintage Mac (and Apple) enthusiasts who talk about nerdy stuff on the forum. This development started as [https://68kmla.org/bb/index.php?threads/rascsi-development-thread.6868/ part of a forum thread]. This RaSCSI project has grown far beyond the original 68k MLA community though.

= Who is XReyRobert? =

XReyRobert was the first one to check in the RaSCSI source code into GitHub. It appears that he isn't actively working on RaSCSI. Even though this repo shows as a fork from XReyRobert, this one is based on a newer version of RaSCSI and has a TON of updates. 