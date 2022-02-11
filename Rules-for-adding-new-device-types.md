Before adding a new device check that none of the existing types is appropriate.

Steps for adding a new device type:

1. Add the device type to the PbDeviceType enum of the protobuf definition.
2. Add code for creating the device type to the DeviceFactory class. The device instance and all devices-specific properties have to be created by this class.
3. Add the device-type specific implementation in new .cpp/.h files.
4. Ensure to initialize the device type with its device type properties.
5. Verify that _rasctl -s_ reports the correct device type properties.
6. Update the manpages.

Devices should inherit from the PrimaryDevice or ModeSenseDevice classes. Only devices backed by image files should inherit from the Disk class. See the implementation of the Host Services (SCHS) for a device implementation with low complexity.