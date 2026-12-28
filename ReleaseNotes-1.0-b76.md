# AiKON4iLINK 1.0-b76

I’ve improved restore failure reporting by preserving more original native and transport evidence in the shared diagnostic pipeline. The reports distinguish host-side transfer completion from device acknowledgments and retain unknown native codes without mapping them to proprietary Apple restore errors.

During workshop testing, an iPhone 6 Plus completed DFU Erase Restore. A dedicated iPhone 6s Recovery Erase attempt failed and produced detailed native transport diagnostics. These are the reported results for those specific attempts; they do not qualify other devices, firmware builds or restore modes.

DFU Strict Retain remains blocked. Restore compatibility continues to depend on the exact device, firmware, native protocol and Apple signing authorization. Erase Restore removes all data from the selected device.

This is a Universal macOS 13 or later application for Intel and Apple silicon. The release is ad hoc signed and is not notarized. Verify the SHA-256 checksums before installation.
