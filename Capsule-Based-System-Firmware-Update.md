This page provides instructions to add a system firmware update feature using signed capsules,
test the this feature using *test signing keys*, an example of how to generate new
signing keys using OpenSSL command line utilities, and how to test this feature using new
signing keys.

* [Implement Capsule related Platform Components](Capsule-Based-System-Firmware-Update-Implementation)
* Add CAPSULE_ENABLE feature to Platform DSC/FDF Files
* Verify CAPSULE_ENABLE Feature using Test Signing Keys
* How to Generate Signing Keys using OpenSSL Command Line Utilities
* Verify CAPSULE_ENABLE Feature using new Signing Keys

------------------------------------------
# Implement Platform Modules and Libraries
------------------------------------------
## Implement a `PlatformFlashAccessLib` Instance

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

A PEIM is used to provide a System Firmware Descriptor that provides the current system 
firmware version information.  This information is stored in a RAW section of the PEIM FFS
file.  The PEIM is responsible for reading the RAW section and setting the `VOID*` PCD called `PcdEdkiiSystemFirmwareImageDescriptor` to the contents of the RAW section.  The Firmware
Management Protocol for the system firmware uses this PCD to determine the current version of 
the system firmware.

A complete examples of this PEIM can be found at 

`QuarkPlatformPkg/Feature/Capsule/SystemFirmwareDescriptor`
`Vlv2TbltDevicePkg/Feature/Capsule/SystemFirmwareDescriptor`

It is recommended that the System Firmware Descriptor PEIM implementation be placed in a platform 
package in the path `<Your Platform Package>/Feature/Capsule/Library/SystemFirmwareDescriptor`.

The System Firmware Descriptor information is implemented in the file `SystemFirmwareDescriptor.aslc`.
The version and string information must be updated for the system firmware update requirements.

```
#define PACKAGE_VERSION                     0xFFFFFFFF
#define PACKAGE_VERSION_STRING              L""

#define CURRENT_FIRMWARE_VERSION            0x00000002
#define CURRENT_FIRMWARE_VERSION_STRING     L""
#define LOWEST_SUPPORTED_FIRMWARE_VERSION   0x00000001

#define IMAGE_ID                            SIGNATURE_64('_', '_', '_', '_', '_', '_', '_', '_')
#define IMAGE_ID_STRING                     L""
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
implemented above.  The example below shows the '[MyPlatformFvMain]` section from the `[Head]` 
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

`QuarkPlatformPkg/Feature/Capsule/SystemFirmwareUpdateConfig/SystemFirmwareUpdateConfig.ini`
`Vlv2TbltDevicePkg/Feature/Capsule/SystemFirmwareUpdateConfig/SystemFirmwareUpdateConfig.ini`
`Vlv2TbltDevicePkg/Feature/Capsule/SystemFirmwareUpdateConfig/SystemFirmwareUpdateConfigGcc.ini`

It is recommended that the System Firmware Update Configuration INI file implementation be placed
in a platform package in the path `<Your Platform Package>/Feature/Capsule/Library/SystemFirmwareUpdateConfig`.

------------------------------------------------------
# Add CAPSULE_ENABLE feature to Platform DSC/FDF Files
------------------------------------------------------

## Add `CAPSULE_ENABLE` to the `[Defines]` section of Platform DSC
```
  #
  # Used to enable/disable capsule update features.  The default is FALSE for disabled.
  # Add -D CAPSULE_ENABLE to the build command line to enable capsule update features.
  # The build process generates a capsule update image along with the UEFI application 
  # CapsuleApp.efi.  These 2 files must be transferred to storage media to in order for 
  # a user to boot to UEFI Shell and use CapsuleApp.efi to submit the signed capsule.
  # Once the system is rebooted, the signed capsule is authenticated and the firmware is
  # update with the new system firmware version.
  #
  DEFINE CAPSULE_ENABLE = FALSE
```

## Update Library Class to Library Instance Mappings in Platform DSC

Make sure the following library mappings are in the `[LibraryClasses]` section.  The path to 
the `PlatformFlashAccessLib` must be updated to match the path to the implementation provided
in the previous step.  These library mappings are required to support building the modules that
provide the Firmware Management Protocol for the system firmware, the UEFI application to test
capsule-based firmware update, along with the modules that authenticate a signed system firmware 
update capsule

```
[LibraryClasses]
  OpensslLib|CryptoPkg/Library/OpensslLib/OpensslLib.inf
  IntrinsicLib|CryptoPkg/Library/IntrinsicLib/IntrinsicLib.inf
  BaseCryptLib|CryptoPkg/Library/BaseCryptLib/BaseCryptLib.inf
!if $(CAPSULE_ENABLE)
  CapsuleLib|MdeModulePkg/Library/DxeCapsuleLibFmp/DxeCapsuleLib.inf
!else
  CapsuleLib|MdeModulePkg/Library/DxeCapsuleLibNull/DxeCapsuleLibNull.inf
!endif
  EdkiiSystemCapsuleLib|SignedCapsulePkg/Library/EdkiiSystemCapsuleLib/EdkiiSystemCapsuleLib.inf
  FmpAuthenticationLib|MdeModulePkg/Library/FmpAuthenticationLibNull/FmpAuthenticationLibNull.inf
  IniParsingLib|SignedCapsulePkg/Library/IniParsingLib/IniParsingLib.inf
  PlatformFlashAccessLib|<Your Platform Package>/Feature/Capsule/Library/PlatformFlashAccessLib/PlatformFlashAccessLibDxe.inf
```

Make sure the following library mappings are in the `[LibraryClasses.common.DXE_RUNTIME_DRIVER]` 

```
[LibraryClasses.common.DXE_RUNTIME_DRIVER]
!if $(CAPSULE_ENABLE)
  CapsuleLib|MdeModulePkg/Library/DxeCapsuleLibFmp/DxeRuntimeCapsuleLib.inf
!endif
```

## Update PCD sections in Platform DSC

```
[PcdsDynamicExDefault.common.DEFAULT]
!if $(CAPSULE_ENABLE)
  gEfiSignedCapsulePkgTokenSpaceGuid.PcdEdkiiSystemFirmwareImageDescriptor|{0x0}|VOID*|0x100
  gEfiMdeModulePkgTokenSpaceGuid.PcdSystemFmpCapsuleImageTypeIdGuid|{0xc0, 0x20, 0xaf, 0x62, 0x16, 0x70, 0x4a, 0x42, 0x9b, 0xf8, 0x9c, 0xcc, 0x86, 0x58, 0x40, 0x90}
!endif
```

## Add System Firmware Descriptor to Platform DSC PEI Components

**NOTE: This example below uses a PEI CPU architecture of IA32.  Replace IA32 with PEI CPU Architecture**

```
[Components.IA32]
!if $(CAPSULE_ENABLE)
  # FMP image descriptor
  <Your Platform Package>/Feature/Capsule/SystemFirmwareDescriptor/SystemFirmwareDescriptor.inf
!endif
```

-------------------------------------------------------
# Verify CAPSULE_ENABLE Feature using Test Signing Keys
-------------------------------------------------------

---------------------------------------------------------
# How to use OpenSSL to Generate Production Signing Keys
---------------------------------------------------------

-------------------------------------------------------------
# Verify CAPSULE_ENABLE Feature using Production Signing Keys
-------------------------------------------------------------

* What is the feature?
* How does the feature work?  What components/services are involved?  Picture.
* How to add feature to a platform
* How to verify that the feature works
