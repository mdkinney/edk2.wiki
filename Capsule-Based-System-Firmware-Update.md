This page provides instructions to add a system firmware update feature using signed capsules.

# Implement Platform Modules and Libraries

* Implement a PlatformFlashAccessLib Instance

In order for a signed capsule to update the non-volatile storage device that that contains 
the system firmware contents that may be updated, an instance of the `PlatformFlashAccessLib`
must be implemented.  A template of the `PlatformFlashAccessLib` is provided in the 
SignedCapsulePkg in the path `SignedCapsulePkg/Library/PlatformFlashAccessLibNull/PlatformFlashAccessLibNull.inf`.
It is recommended that this new platform specific library instance be placed in a platform 
package in the path `<Your Platform Package>/Library/PlatformFlashAccessLibNull/PlatformFlashAccessLibNull.inf`

# Add CAPSULE_ENABLE feature to Platform DSC/FDF Files

* Add `CAPSULE_ENABLE` to the `[Defines]` section of Platform DSC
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

* Update Library Class to Library Instance Mappings in Platform DSC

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

* Update PCD sections in Platform DSC

```
[PcdsDynamicExDefault.common.DEFAULT]
!if $(CAPSULE_ENABLE)
  gEfiSignedCapsulePkgTokenSpaceGuid.PcdEdkiiSystemFirmwareImageDescriptor|{0x0}|VOID*|0x100
  gEfiMdeModulePkgTokenSpaceGuid.PcdSystemFmpCapsuleImageTypeIdGuid|{0xc0, 0x20, 0xaf, 0x62, 0x16, 0x70, 0x4a, 0x42, 0x9b, 0xf8, 0x9c, 0xcc, 0x86, 0x58, 0x40, 0x90}
!endif
```

* Add System Firmware Descriptor to Platform DSC PEI Components

!if $(CAPSULE_ENABLE)
  # FMP image descriptor
  <Your Platform Package>/Feature/Capsule/SystemFirmwareDescriptor/SystemFirmwareDescriptor.inf
!endif


# Verify CAPSULE_ENABLE Feature using Test Signing Keys

# How to use OpenSSL to Generate Production Signing Keys

# Verify CAPSULE_ENABLE Feature using Production Signing Keys

* What is the feature?
* How does the feature work?  What components/services are involved?  Picture.
* How to add feature to a platform
* How to verify that the feature works
