```
Client/Server architecture with well-defined remote interface (based on Google Protocol Buffers)
rasctl also runs on an Intel Linux and can connect to the RaSCSI server on the Raspberry Pi
Device files (/dev/*) can be used as image files
Renaming and copying of image files
Removable media drive support
Support of DVD images
Support of up to 32 SCSI LUNs (Logical Units)
Configurable default folder for image files
Configurable device identifier (vendor, product, revision)
Implementation of numerous additional SCSI commands
Improved compatibility with the current SCSI standard
Support for reserved device IDs, typically used for the SCSI initiator ID
More flexible handling of device capacities
Configurable sector sizes, depending on the device (256, 512, 1024, 2048, 4096 bytes)
Support for CD-ROM drives with 512 bytes per sector
Improved WLAN support for the Daynaport network adapter
Improved command validation and error analysis
Detailed information on RaSCSI server properties
Configurable RaSCSI server port
More concise error messages
Improved logging and configurable log level
Fixed issues with Linux-68k
Support for 64 bit Raspberry Pi OS and Ubuntu
Extensive code cleanup, improved object-oriented approaches
```



## What's Changed
* Add Daynaport SCSI/Link Functionality by @akuker in https://github.com/akuker/RASCSI/pull/76
* Revert "Add Daynaport SCSI/Link Functionality" by @akuker in https://github.com/akuker/RASCSI/pull/78
* DaynaPort web & Saved config by @erichelgeson in https://github.com/akuker/RASCSI/pull/77
* OLED screen update + setup by @erichelgeson in https://github.com/akuker/RASCSI/pull/83
* Stay on currently checked out branch for easy intall by @erichelgeson in https://github.com/akuker/RASCSI/pull/84
* Fix CD support on DaynaPort branch by @quentinmit in https://github.com/akuker/RASCSI/pull/88
* FIxing code and comment alignment by @phrax0 in https://github.com/akuker/RASCSI/pull/86
* Update controllers by @phrax0 in https://github.com/akuker/RASCSI/pull/85
* Daynaport improvements by @quentinmit in https://github.com/akuker/RASCSI/pull/93
* Rascsi checkout by @akuker in https://github.com/akuker/RASCSI/pull/102
* Web and easy install updates. by @erichelgeson in https://github.com/akuker/RASCSI/pull/103
* Add DaynaPort Functionality into the Development branch by @akuker in https://github.com/akuker/RASCSI/pull/96
* Stdout buffering fix by @phrax0 in https://github.com/akuker/RASCSI/pull/106
* Merge Hw 2p4 to develop by @akuker in https://github.com/akuker/RASCSI/pull/109
* Fixed typos in the manpages by @uweseimet in https://github.com/akuker/RASCSI/pull/110
* Fixes for gcc 10.3.0 by @uweseimet in https://github.com/akuker/RASCSI/pull/112
* Use exception for unsupported LUN handling, reduces duplicate code by @uweseimet in https://github.com/akuker/RASCSI/pull/111
* Update version of pillow by @akuker in https://github.com/akuker/RASCSI/pull/113
* Segmentation fault fix for missing unit 0 by @uweseimet in https://github.com/akuker/RASCSI/pull/115
* Removed unused code, added some translations by @uweseimet in https://github.com/akuker/RASCSI/pull/114
* Added EXTRA_FLAGS to Makefile and fixed typo by @uweseimet in https://github.com/akuker/RASCSI/pull/118
* SCSI command dispatcher update, reduction of circular dependencies by @uweseimet in https://github.com/akuker/RASCSI/pull/117
* Option for setting the log level at rascsi startup, improved device file support by @uweseimet in https://github.com/akuker/RASCSI/pull/121
* Removed meaningless assertions, minor code locality cleanup by @uweseimet in https://github.com/akuker/RASCSI/pull/122
* Removed useless assertions by @uweseimet in https://github.com/akuker/RASCSI/pull/125
* Changed scsi_command enum base type; the dispatcher can use enum again by @uweseimet in https://github.com/akuker/RASCSI/pull/128
* Cplusplus level update to c++-17 by @uweseimet in https://github.com/akuker/RASCSI/pull/127
* Support for providing sense data for REQUEST SENSE by @uweseimet in https://github.com/akuker/RASCSI/pull/120
* Removed image size check. There is no such limit for SCSI drives. by @uweseimet in https://github.com/akuker/RASCSI/pull/130
* Daynaport: Fixed potential buffer overflow and removed INQUIRY excess bytes by @uweseimet in https://github.com/akuker/RASCSI/pull/123
* protobuf-based rasctl/rascsi command interface by @uweseimet in https://github.com/akuker/RASCSI/pull/129
* Remove extraneous carriage return by @akuker in https://github.com/akuker/RASCSI/pull/135
* Allow rasctl to connect from a different host by @uweseimet in https://github.com/akuker/RASCSI/pull/134
* Feature baremetal removal by @uweseimet in https://github.com/akuker/RASCSI/pull/140
* Added Devices message to protobuf interface by @uweseimet in https://github.com/akuker/RASCSI/pull/141
* Made port selectable by @uweseimet in https://github.com/akuker/RASCSI/pull/145
* Removed unused code in Makefile by @uweseimet in https://github.com/akuker/RASCSI/pull/147
* Feature device list by @uweseimet in https://github.com/akuker/RASCSI/pull/146
* fd needs to be initialized in order to compile by @akuker in https://github.com/akuker/RASCSI/pull/150
* Disk ID handling improvements by @uweseimet in https://github.com/akuker/RASCSI/pull/149
* FASTCALL/INLINE removal by @uweseimet in https://github.com/akuker/RASCSI/pull/151
* Re-added lost code by @uweseimet in https://github.com/akuker/RASCSI/pull/152
* Create new test cases for checking that the user can specify the TCP Port number by @akuker in https://github.com/akuker/RASCSI/pull/154
* fix bridge-utils missing from dev by @erichelgeson in https://github.com/akuker/RASCSI/pull/157
* Speed up web uploads and various fixes by @erichelgeson in https://github.com/akuker/RASCSI/pull/158
* Feature serialization improvements by @uweseimet in https://github.com/akuker/RASCSI/pull/159
* Feature testing improvement for X86 platforms by @uweseimet in https://github.com/akuker/RASCSI/pull/164
* Reject duplicate image files by @uweseimet in https://github.com/akuker/RASCSI/pull/162
* Feature server information by @uweseimet in https://github.com/akuker/RASCSI/pull/163
* Manpage updates by @uweseimet in https://github.com/akuker/RASCSI/pull/165
* PbDevice returns information on whether a device is removable by @uweseimet in https://github.com/akuker/RASCSI/pull/167
* Delete extraneous files by @akuker in https://github.com/akuker/RASCSI/pull/171
* Feature extended server information by @uweseimet in https://github.com/akuker/RASCSI/pull/169
* Use existing ioexception for Disk::Open() error handling by @uweseimet in https://github.com/akuker/RASCSI/pull/175
* Added PbDevices to PbServerInfo for client convenience by @uweseimet in https://github.com/akuker/RASCSI/pull/176
* Feature explicit device type (rascsi) by @uweseimet in https://github.com/akuker/RASCSI/pull/177
* Refactoring, device handling extensions, additional settings, improved error handling, 64 bit OS support, fixed issues by @uweseimet in https://github.com/akuker/RASCSI/pull/184
* Fix for issue#197 by @rdmark in https://github.com/akuker/RASCSI/pull/205
* Fix for issue#199 by @rdmark in https://github.com/akuker/RASCSI/pull/206
* Fix issue where pi thinks it should use ipv6 localhost by @erichelgeson in https://github.com/akuker/RASCSI/pull/209
* Make the RASCSI web app into a proper mobile web app (sorta) by @dburr in https://github.com/akuker/RASCSI/pull/230
* Configurable block size, controller/device cleanup, dispatchers per device, bridge setup by @uweseimet in https://github.com/akuker/RASCSI/pull/203
* Move to protobuf for the webapp, major overhaul to easyinstall.sh, code comment translations by @rdmark in https://github.com/akuker/RASCSI/pull/229
* rascsi support for creating/deleting/renaming image files in the default image folder by @uweseimet in https://github.com/akuker/RASCSI/pull/240
* Added INFO_IMAGE_FILES and INFO_NETWORK_INTERFACES by @uweseimet in https://github.com/akuker/RASCSI/pull/243
* protobuf interface cleanup by @uweseimet in https://github.com/akuker/RASCSI/pull/244
* Disk image profile management using a sidecar config file by @rdmark in https://github.com/akuker/RASCSI/pull/242
* RaSCSI logo favicons by @rdmark in https://github.com/akuker/RASCSI/pull/237
* Update nginx-default.conf by @No0ne in https://github.com/akuker/RASCSI/pull/241
* Remove redundant docs that are represented in wiki and manpages by @rdmark in https://github.com/akuker/RASCSI/pull/254
* Issues 245 & 247, improved symlink handling by @uweseimet in https://github.com/akuker/RASCSI/pull/252
* protobuf interface returns assumed device type by @uweseimet in https://github.com/akuker/RASCSI/pull/259
* Manage scsi id reservations on the rascsi backend; Store drive size instead of blocks; sundry minor fixes by @rdmark in https://github.com/akuker/RASCSI/pull/246
* Remove translated website pdf file by @rdmark in https://github.com/akuker/RASCSI/pull/261
* Fix the file upload functionality by @rdmark in https://github.com/akuker/RASCSI/pull/250
* X68000 rasctl code and docs, from RaSCSI 1.52 by GIMONS by @rdmark in https://github.com/akuker/RASCSI/pull/255
* Update Pillow version to 8.3.2 by @akuker in https://github.com/akuker/RASCSI/pull/267
* Have current log level selected by default in dropdown by @rdmark in https://github.com/akuker/RASCSI/pull/268
* Feature attach suggestion by @rdmark in https://github.com/akuker/RASCSI/pull/260
* SCSIMON immediately dies and doesn't collect any data by @akuker in https://github.com/akuker/RASCSI/pull/271
* MAPPING_INFO command, returning the mapping of extensions to types by @uweseimet in https://github.com/akuker/RASCSI/pull/275
* Update hard drive image formats in Web UI by @rdmark in https://github.com/akuker/RASCSI/pull/276
* Back up rascsi.service before installing new one by @rdmark in https://github.com/akuker/RASCSI/pull/273
* Issue 278: fix ModeSense(6) and ModeSense(10) by @nsafran1217 in https://github.com/akuker/RASCSI/pull/280
* Improve MO support by removing capacity restrictions by @uweseimet in https://github.com/akuker/RASCSI/pull/284
* Fix DEC vendor strings by @rdmark in https://github.com/akuker/RASCSI/pull/285
* Fix attaching removable devices in the Web UI by @rdmark in https://github.com/akuker/RASCSI/pull/282
* Hidden help text for each section by @rdmark in https://github.com/akuker/RASCSI/pull/281
* Webui cleanup by @rdmark in https://github.com/akuker/RASCSI/pull/286
* Fixed issue with protected devices/media, added IMAGE_FILE_INFO command by @uweseimet in https://github.com/akuker/RASCSI/pull/288
* Set SASI product name to SASI HD by @uweseimet in https://github.com/akuker/RASCSI/pull/291
* Link to directory is not a valid image file by @uweseimet in https://github.com/akuker/RASCSI/pull/292
* Translate source code in x68k by @rdmark in https://github.com/akuker/RASCSI/pull/289
* Fixed compile time issues by @uweseimet in https://github.com/akuker/RASCSI/pull/294
* manpages for rasdump and sasidump by @rdmark in https://github.com/akuker/RASCSI/pull/295
* Query rascsi for the supported file endings to be used in the Web UI by @rdmark in https://github.com/akuker/RASCSI/pull/293
* Feature show drive properties in webui by @rdmark in https://github.com/akuker/RASCSI/pull/290
* Reserved IDs should only have an effect on ATTACH by @uweseimet in https://github.com/akuker/RASCSI/pull/298
* Cleanup rascsi-web mocking for current develop by @rdmark in https://github.com/akuker/RASCSI/pull/301
* Feature config dir by @rdmark in https://github.com/akuker/RASCSI/pull/299
* Feature image padding by @rdmark in https://github.com/akuker/RASCSI/pull/269
* Fix calls to list_files() by @rdmark in https://github.com/akuker/RASCSI/pull/303
* Github action to create a raspberry pi image by @akuker in https://github.com/akuker/RASCSI/pull/302
* Feature interface granularity by @uweseimet in https://github.com/akuker/RASCSI/pull/304
* Sector size must be set before Open() by @uweseimet in https://github.com/akuker/RASCSI/pull/307
* Fix script errors in easyinstall.sh by @karrots in https://github.com/akuker/RASCSI/pull/297
* Removed ISO CD block size check, optionally set r/o status when copying a file by @uweseimet in https://github.com/akuker/RASCSI/pull/311
* Updated/Removed CD-ROM size checks by @uweseimet in https://github.com/akuker/RASCSI/pull/315
* Fix block size handling (512 bytes) for CDs by @uweseimet in https://github.com/akuker/RASCSI/pull/316
* Support for multiple SCSI LUNs by @uweseimet in https://github.com/akuker/RASCSI/pull/318
* File size filtering update by @uweseimet in https://github.com/akuker/RASCSI/pull/320
* Inquire the server about current image dir by @rdmark in https://github.com/akuker/RASCSI/pull/313
* Detach all devices when shutting down/restarting by @rdmark in https://github.com/akuker/RASCSI/pull/323
* Show image size under DEVICE INFO by @rdmark in https://github.com/akuker/RASCSI/pull/314
* Remove image padding by @rdmark in https://github.com/akuker/RASCSI/pull/312
* Add client side image size validation by @rdmark in https://github.com/akuker/RASCSI/pull/322
* Easyinstall fixups by @rdmark in https://github.com/akuker/RASCSI/pull/305
* Client side textfield input validation by @rdmark in https://github.com/akuker/RASCSI/pull/324
* Better file name pattern for properties files by @rdmark in https://github.com/akuker/RASCSI/pull/325
* Disable the rpi build for develop and master by @akuker in https://github.com/akuker/RASCSI/pull/330
* Issue 319, detach all devices on SIGKILL/SIGTERM by @uweseimet in https://github.com/akuker/RASCSI/pull/328
* Config saving/loading validation by @rdmark in https://github.com/akuker/RASCSI/pull/331
* Update handling for CD properties creation, and deletion by @rdmark in https://github.com/akuker/RASCSI/pull/326
* Fix image dir paths that was broken by refactoring by @rdmark in https://github.com/akuker/RASCSI/pull/329
* Hide controls when appropriate by @rdmark in https://github.com/akuker/RASCSI/pull/327
* More form validation by @rdmark in https://github.com/akuker/RASCSI/pull/332
* Added SHUT_DOWN command, split rascsi.cpp by @uweseimet in https://github.com/akuker/RASCSI/pull/334
* Script for installing Netatalk by @rdmark in https://github.com/akuker/RASCSI/pull/336
* Graceful shutdown of rascsi in the systemd service by @rdmark in https://github.com/akuker/RASCSI/pull/338
* Fix small capacity calculation (drives < 1 MB) by @uweseimet in https://github.com/akuker/RASCSI/pull/346
* Feature afpshare in rascsi-web by @rdmark in https://github.com/akuker/RASCSI/pull/333
* Tweak help text and disk status message in Web UI by @rdmark in https://github.com/akuker/RASCSI/pull/337
* Restart monitor_rascsi from the Web UI by @rdmark in https://github.com/akuker/RASCSI/pull/341
* OLED Screen: Inquire device status over the protobuf interface by @rdmark in https://github.com/akuker/RASCSI/pull/349
* OLED Monitor: use venv and leverage start script in systemd service by @rdmark in https://github.com/akuker/RASCSI/pull/347
* Script for installing OLED Screen software by @rdmark in https://github.com/akuker/RASCSI/pull/348
* Remove legacy device status logging by @rdmark in https://github.com/akuker/RASCSI/pull/355

## New Contributors
* @quentinmit made their first contribution in https://github.com/akuker/RASCSI/pull/88
* @phrax0 made their first contribution in https://github.com/akuker/RASCSI/pull/86
* @dburr made their first contribution in https://github.com/akuker/RASCSI/pull/230
* @No0ne made their first contribution in https://github.com/akuker/RASCSI/pull/241
* @nsafran1217 made their first contribution in https://github.com/akuker/RASCSI/pull/280
* @karrots made their first contribution in https://github.com/akuker/RASCSI/pull/297

**Full Changelog**: https://github.com/akuker/RASCSI/compare/v20.12.0...v21.10.01