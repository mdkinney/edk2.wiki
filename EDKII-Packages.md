Within our [EDK II](http://www.tianocore.org/edk2/) project, there are various 
packages (each sub-directory).  To discuss an issue with a package, or to 
[[contribute|Code Contributions]] a code change, please consult with the package
maintainer on the relevant [[edk2-devel]] email list.

The package maintainers are documented in the
[Maintainers.txt](https://raw.githubusercontent.com/tianocore/edk2/master/Maintainers.txt)
file in the root of the EDK II tree.

# EDK II Packages
The following is the list of EDK II packages and links to pages that provide an
overview of each package.

* [ArmPkg](https://github.com/tianocore/edk2/tree/master/ArmPkg)
* [ArmPlatformPkg](https://github.com/tianocore/edk2/tree/master/ArmPlatformPkg)
* [ArmVirtPkg](https://github.com/tianocore/edk2/tree/master/ArmVirtPkg)
* [CryptoPkg](https://github.com/tianocore/edk2/tree/master/CryptoPkg)
* [DynamicTablesPkg](https://github.com/tianocore/edk2/tree/master/DynamicTablesPkg)
* [EmbeddedPkg](https://github.com/tianocore/edk2/tree/master/EmbeddedPkg)
* [EmulatorPkg](https://github.com/tianocore/edk2/tree/master/EmulatorPkg)
* [FatPkg](https://github.com/tianocore/edk2/tree/master/FatPkg)
* [FmpDevicePkg](https://github.com/tianocore/edk2/tree/master/FmpDevicePkg)
* [IntelFsp2Pkg](https://github.com/tianocore/edk2/tree/master/IntelFsp2Pkg)
* [IntelFsp2WrapperPkg](https://github.com/tianocore/edk2/tree/master/IntelFsp2WrapperPkg)
* [MdeModulePkg](https://github.com/tianocore/edk2/tree/master/MdeModulePkg)
* [MdePkg](https://github.com/tianocore/edk2/tree/master/MdePkg)
* [NetworkPkg](https://github.com/tianocore/edk2/tree/master/NetworkPkg)
* [OvmfPkg](https://github.com/tianocore/edk2/tree/master/OvmfPkg)
* [PcAtChipsetPkg](https://github.com/tianocore/edk2/tree/master/PcAtChipsetPkg)
* [SecurityPkg](https://github.com/tianocore/edk2/tree/master/SecurityPkg)
* [ShellPkg](https://github.com/tianocore/edk2/tree/master/ShellPkg)
* [SignedCapsulePkg](https://github.com/tianocore/edk2/tree/master/SignedCapsulePkg)
* [SourceLevelDebugPkg](https://github.com/tianocore/edk2/tree/master/SourceLevelDebugPkg)
* [StandaloneMmPkg](https://github.com/tianocore/edk2/tree/master/StandaloneMmPkg)
* [UefiCpuPkg](https://github.com/tianocore/edk2/tree/master/UefiCpuPkg)
* [UefiPayloadPkg](https://github.com/tianocore/edk2/tree/master/UefiPayloadPkg)

## EDK II Package Categories
Packages can be grouped into different categories.  It is recommended to not 
mix content from multiple categories into a single package.  The only exception
to this recommendation are PlatformPackages  and Board packages that are
allowed to provide content from all categories.

* Common Packages
* CPU Packages
* Chipset/Silicon Packages
* Feature Packages
* Driver Packages
* Platform Packages
* Board Packages

## EDK II Package Dependency Rules

The following package dependency rules must be followed.  This maximizes the
reuse of packages and also allows packages to be distributed using the format
described in the [Distribution Package Specification](https://uefi.org/sites/default/files/resources/Dist_Package_Spec_1_1.pdf)

* Packages must never be nested.
* Packages must never form circular dependencies.
* A package is allowed to depend on itself.
* Common Packages are not allowed to depend on CPU Packages, Chipset/Silicon
  Packages, Feature Packages, Driver Packages, Platform Packages, or Board
  Packages.  Common packages are only allowed to depend on other Common Packages.
* CPU Packages are not allowed to depend on Chipset/Silicon Packages, Feature
  Packages, Driver Packages, Platform Packages, or Board Packages.  CPU Packages
  are only allowed to depend on Common Packages and other CPU Packages.
* Chipset/Silicon Packages are not allowed to depend on Feature Packages, Driver
  Packages, Platform Packages, or Board Packages.  Chipset/Silicon Packages
  are only allowed to depend on Common Packages, CPU Packages, and other 
  Chipset/Silicon Packages.
* Feature Packages are not allowed to depend on other Feature Packages, Driver
  Packages, Platform Packages, or Board Packages.  Feature Packages are only
  allowed to depend on Common Packages, CPU Packages, and Chipset/Silicon
  Packages.
* Driver Packages are not allowed to depend on CPU Packages, Chipset/Silicon,
  Feature Packages, Platform Packages, or Board Packages.  Diver Packages are
  only allowed to depend on Common Packages and other Driver Packages.
* Platform Packages are not allowed to depend on Board Packages.  
* Board Packages have no restrictions and can depend on all types of packages.

The figure below shows a summary of the EDK II Package Dependency rules showing
the allowed dependencies.

![PackageDependencyRules](http://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/wiki/mdkinney/edk2/plantuml/PackageDependencyRules.puml)

## EDK II Package Dependency Graphs

**EDK II Packages**
![EDK II Packages](./images/edk2.svg)

**EDK II Packages skipping Platform Packages**
![EDK II Packages](./images/edk2-SkipPlatforms.svg)

**EDK II Packages skipping Platform Packages and ARM Packages**
![EDK II Packages](./images/edk2-SkipPlatformsAndArm.svg)

**edk2-platforms Packages hiding unresolved packages**
![EDK II Packages](./images/edk2-platforms-HideUnresolved2.svg)

**edk2-platforms Packages with binary packages hiding unresolved packages**
![EDK II Packages](./images/edk2-platforms-AddBinariesHideUnresolved.svg)

**All packages from edk2, edk2-platforms, edk2-non-osi, and FSP**
![EDK II Packages](./images/all.svg)

# EDK II Features
The following is a list of major EDK II features and links to pages that provide 
an overview of the feature and how to integrate the feature into an EDK II build.

* [Capsule Based Firmware Update and Firmware Recovery](Capsule-Based-Firmware-Update-and-Firmware-Recovery)
