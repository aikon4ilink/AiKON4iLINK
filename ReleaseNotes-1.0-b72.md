# AiKON4iLINK 1.0-b72

I’ve updated the native restore engine integration, including restore-plan binding and nonce request handling, and corrected the Build 72 packaged worker and integrity checks.

On an iPhone 6 Plus (iPhone7,1), running iOS 12.5.8 build 16H88, successful Erase restores were reported in Normal, Recovery and DFU start modes. A completed DFU Erase journal was available locally and preserved. These results apply to this device, firmware and the three reported modes; they do not qualify other devices or firmware.

DFU Strict Retain remains blocked. Restore compatibility still depends on the exact device, firmware, native protocol and Apple signing authorization. Back up data before Erase Restore; it removes device data.

This is a Universal macOS 13 or later application for Intel and Apple silicon. The release is ad hoc signed and is not notarized. Verify the SHA-256 checksums before installation.
