# AiKON4iLINK 1.0-b79

I corrected DFU Retain dispatch so an accepted, device-bound Update plan reaches the matching native worker. Retain stays Update-only and never falls back to Erase. I also aligned Restore Monitor with the worker's journal location, so restore events appear in the monitor.

I manually tested the DFU Retain workflow on an iPhone 6 Plus. Restore compatibility still depends on the selected device, firmware identity, native path and Apple authorization; this test does not establish compatibility for other combinations.

Exit DFU provides model-specific manual restart guidance. The optional Block iTunes Auto-Run setting remains available.

AiKON4iLINK is a Universal macOS 13 or later app. This ad hoc signed release is not notarized. Erase Restore removes all data from the selected device.
