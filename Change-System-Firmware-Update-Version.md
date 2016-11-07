Back to [Capsule Based System Firmware Update](Capsule-Based-System-Firmware-Update)

One of the more common tasks is to update the system firmware version so the next time
a system firmware update capsule is built with new features or bug fixes, it has a new
version value, version string, and potentially prevents rolling back to earlier firmware
versions.  This version information is implemented in the `.aslc` file associated with the
System Firmware Descriptor PEIM.  The implementation of this PEIM is covered 
[here](https:Capsule-Based-System-Firmware-Update-Implementation#system-firmware-descriptor-peim).

Change Version Value and Version String
=======================================
The following is a portion of the `SystemFirmwareDescriptor.aslc` that contains the version
values and strings.

```
#define CURRENT_FIRMWARE_VERSION            0x00000010
#define CURRENT_FIRMWARE_VERSION_STRING     L"Version 0.0.0.16"
#define LOWEST_SUPPORTED_FIRMWARE_VERSION   0x0000000A
```

* **`CURRENT_FIRMWARE_VERSION`** - The hex value (e.g. `0x00000002`) of the firmware in 
the system firmware update capsule.  
* **`CURRENT_FIRMWARE_VERSION_STRING`** - A Unicode string that is the name of the firmware
version in system firmware update capsule.  This Unicode string is only used to display more
detailed version information.
* **`LOWEST_SUPPORTED_FIRMWARE_VERSION`** - A hex value(e.g. `0x00000002`) that is the lowest
`CURRENT_FIRMWARE_VERSION` value that this firmware version allows to be rolled back to.
For example, if the firmware on a platform has a `CURRENT_FIRMWARE_VERSION` of `0x00000010`
and a `LOWEST_SUPPORTED_FIRMWARE_VERSION` of `0x0000000A`, then the current firmware would 
allow system firmware update capsule's with `CURRENT_FIRMWARE_VERSION` values of `0x000000A`
or higher to be installed.

Back to [Capsule Based System Firmware Update](Capsule-Based-System-Firmware-Update)
