[Back to EDK II Features](https://github.com/mdkinney/edk2/wiki#edk-ii-features)

This page describes the UEFI Capsule ("capsule") feature, along with common use cases. The [UEFI Specification](http://www.uefi.org) and the [PI Specification](http://www.uefi.org) provide details on the services, tables, and variables associated with the use of capsules to support firmware update and recovery.  These include:
* [UEFI] `UpdateCapsule()` and `QueryCapsuleCapabilities()` Runtime Services
* [UEFI] _OsIndicationsSupported_ and _OsIndications_ UEFI Variables 
  + Support for `EFI_OS_INDICATIONS_FILE_CAPSULE_DELIVERY_SUPPORTED` is **not** implemented.
* [UEFI] _CapsuleNNNN_ Capsule Report Variables
* [UEFI] Firmware Management Protocol (FMP)
* [UEFI] EFI System Resource Table (ESRT)
* [PI] Recovery Module PPI
* [PI] Device Recovery Module PPI
* [PI] Recovery Block I/O PPI and Recovery Block I/O 2 PPI
* [PI] Boot to the Recovery Mode PPI

EDK II provides an implementation of capsule-based firmware update and firmware recovery features that can detect if a firmware update or a recovery image delivered via UEFI Capsule has been modified.  It can also verify that the capsule applies to the platform that receives the capsule, and verifies that a firmware update does not violate any of the platforms's firmware rollback rules. The EDK II implementation of firmware update and recovery makes use of [OpenSSL](https://www.openssl.org/) command line utilities to sign firmware update capsules and firmware recovery images.  It also uses the OpenSSL libraries to authenticate firmware update capsules and firmware recovery images before they are used.  The EDK II implementation of capsule-based firmware update and firmware recovery provides **test signing keys** that may be used during firmware development and debug.  If the EDK II implementation of capsule-based firmware update and recovery is used to build a production firmware images, production firmware updates, or production recovery images, then the product owner must create and manage their **production signing keys**.

# Common Capsule Use Cases

* [Using a Signed Capsule to Perform a System Firmware Update](Capsule-Based-System-Firmware-Update)
* [Using a Signed Capsule to Perform a Device Firmware Update](Capsule-Based-Device-Firmware-Update)
* [Using a Capsule to perform a CPU Microcode Update](Capsule-Based-CPU-Microcode-Update)
* [Using a Signed Capsule as a System Firmware Recovery Image](Capsule-Based-System-Recovery-Image)

[Back to EDK II Features](https://github.com/mdkinney/edk2/wiki#edk-ii-features)
