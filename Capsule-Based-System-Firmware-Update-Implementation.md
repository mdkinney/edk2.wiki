Back to [Capsule Based System Firmware Update](Capsule-Based-System-Firmware-Update)

## Implement a `PlatformFlashAccessLib` Instance
-----------------------------------------------

In order for a signed capsule to update the non-volatile storage device that that contains 
the system firmware contents that may be updated, an instance of the `PlatformFlashAccessLib`
must be implemented.  A template of the `PlatformFlashAccessLib` is provided in the 
SignedCapsulePkg in the path `SignedCapsulePkg/Library/PlatformFlashAccessLibNull/PlatformFlashAccessLibNull.inf`.
It is recommended that this new platform specific library instance be placed in a platform 
package in the path `<Your Platform Package>/Library/PlatformFlashAccessLibNull/PlatformFlashAccessLibNull.inf`.
This library class provides a single API to update a portion of the non-volatile storage device.

```
EFI_STATUS
EFIAPI
PerformFlashWrite (
  IN PLATFORM_FIRMWARE_TYPE       FirmwareType,
  IN EFI_PHYSICAL_ADDRESS         FlashAddress,
  IN FLASH_ADDRESS_TYPE           FlashAddressType,
  IN VOID                         *Buffer,
  IN UINTN                        Length
  );
```

## Implement a System Firmware Descriptor PEIM
----------------------------------------------

A PEIM is used to provide a System Firmware Descriptor that provides the current system 
firmware version information.  This information is stored in a RAW section of the PEIM FFS
file.  The PEIM is responsible for reading the RAW section and setting the `VOID*` PCD called `gEfiSignedCapsulePkgTokenSpaceGuid.PcdEdkiiSystemFirmwareImageDescriptor` to the contents of
 the RAW section.  The Firmware Management Protocol for the system firmware uses this PCD to 
determine the current version of the system firmware.

Complete examples of this PEIM can be found at:

* `QuarkPlatformPkg/Feature/Capsule/SystemFirmwareDescriptor`
* `Vlv2TbltDevicePkg/Feature/Capsule/SystemFirmwareDescriptor`

It is recommended that the System Firmware Descriptor PEIM implementation be placed in a platform 
package in the path `<Your Platform Package>/Feature/Capsule/Library/SystemFirmwareDescriptor`.

The System Firmware Descriptor information is implemented in the file `SystemFirmwareDescriptor.aslc`.
The version and string information must be updated for the system firmware update requirements.
The `IMAGE_TYPE_ID_GUID` define must be set to a new GUID value for this platform.  This same
GUID value must be one of the GUID values the platform supports for Capsule Base System Firmware
Updates.  The PCD called `gEfiMdeModulePkgTokenSpaceGuid.PcdSystemFmpCapsuleImageTypeIdGuid` is
set to an array of one or more GUID values for the capsules the platform supports. 

```
#define PACKAGE_VERSION                     0xFFFFFFFF
#define PACKAGE_VERSION_STRING              L""

#define CURRENT_FIRMWARE_VERSION            0x00000002
#define CURRENT_FIRMWARE_VERSION_STRING     L""
#define LOWEST_SUPPORTED_FIRMWARE_VERSION   0x00000001

#define IMAGE_ID                            SIGNATURE_64('_', '_', '_', '_', '_', '_', '_', '_')
#define IMAGE_ID_STRING                     L""

#define IMAGE_TYPE_ID_GUID    {0xe698490d, 0xc1fa, 0x47fd, { 0x86, 0x3, 0x69, 0xcd, 0x67, 0x8c, 0x5c, 0x39} }
```

If the strings are longer than 16 characters, then the following structure must also be 
updated with the maximum size of each string.

```
typedef struct {
  EDKII_SYSTEM_FIRMWARE_IMAGE_DESCRIPTOR  Descriptor;
  // real string data
  CHAR16                                  ImageIdNameStr[16];
  CHAR16                                  VersionNameStr[16];
  CHAR16                                  PackageVersionNameStr[16];
} IMAGE_DESCRIPTOR;
```

## Implement a System Firmware Update Configuration INI File
-----------------------------------------------------------

This file provides the inventory of components in a capsule that is used by the 
Firmware Management Protocol for the system firmware to update one or more components
in the system firmware non-volatile storage device using the `PlatformFlashAccessLib` 
instance implemented in the step above.  

This file is an ASCII text file in an INI file format.  The first section must be called
`[Head]`.  The value of `NumHeadUpdate` must be set to the number of components in the
inventory.  There must be an `UpdateX` statement assigned to a unique name for each component
in the inventory.   The example below shows a `[Head]` section that describes a single component.

```
[Head]
NumOfUpdate = 1
Update0 = MyPlatformFvMain
```

For each `UpdateX` statement, there must be section with the assigned name.  In this example
the unique component name is `MyPlatformFvMain`.  The component section provides the type
of firmware type, address type, the address range from the capsule image to read, and the 
address range of the non-volatile storage device to update using `PlatformFlashAccessLib` 
implemented above.  The example below shows the `[MyPlatformFvMain]` section from the `[Head]` 
example above.

```
[MyPlatformFvMain]
FirmwareType = 0            # SystemFirmware
AddressType = 0             # 0 - relative address, 1 - absolute address.
BaseAddress = 0x00500000    # Base address offset on flash
Length      = 0x001E0000    # Length
ImageOffset = 0x00500000    # Image offset of this SystemFirmware image
FileGuid    = AF9C9EB2-12AD-4D3E-A4D4-96F6C9966215  # PcdEdkiiSystemFirmwareFileGuid
```

Complete examples of System Firmware Update Configuration INI Files can be found the paths
listed below.  These examples build a capsule that may be used for both system firmware 
update and system firmware recovery.

* `QuarkPlatformPkg/Feature/Capsule/SystemFirmwareUpdateConfig/SystemFirmwareUpdateConfig.ini`
* `Vlv2TbltDevicePkg/Feature/Capsule/SystemFirmwareUpdateConfig/SystemFirmwareUpdateConfig.ini`
* `Vlv2TbltDevicePkg/Feature/Capsule/SystemFirmwareUpdateConfig/SystemFirmwareUpdateConfigGcc.ini`

It is recommended that the System Firmware Update Configuration INI file implementation be placed
in a platform package in the path `<Your Platform Package>/Feature/Capsule/Library/SystemFirmwareUpdateConfig`.

Back to [Capsule Based System Firmware Update](Capsule-Based-System-Firmware-Update)