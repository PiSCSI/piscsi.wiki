Before adding a new device type check that none of the existing types is appropriate.

Steps for adding a new device type:

1. Add the device type to the PbDeviceType enum of the protobuf definition in `rascsi_interface.proto`.
2. Add code for creating the device type to the DeviceFactory class in `devices/device_factory.cpp`. The device instance and all devices-specific properties have to be created by this class.
3. Add the device type specific implementation in new .cpp/.h files.
4. Ensure to initialize the device type with its device type properties.
5. Verify that _rasctl -s_ reports the correct device type properties.
6. Update the manpages.

Devices shall be subclasses of PrimaryDevice or ModeSenseDevice. Only devices backed by image files shall be subclasses of the Disk class.
See the implementations of the Host Services (SCHS) and the SCSI Printer (SCLP for a device implementations with low complexity.