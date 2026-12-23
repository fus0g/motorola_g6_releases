# LineageOS 24 (Android 17) for the Moto G6 (ali)

**We got Android 17 on the G6 before 2027, the best Christmas gift ever 🎄**

An unofficial LineageOS 24 build for the Moto G6 (`ali`) running a 4.9 kernel. **Yes, this is real, and it is not a prank.**

> ⚠️ **Alpha 1. Not intended for daily use.** Tested only on a 4 GB / 64 GB XT1925-13 (retin) unit.

## Screenshots
<p>
<img src="screenshots/01-home.png" width="240"> <img src="screenshots/06-app-drawer.png" width="240"> <img src="screenshots/03-settings.png" width="240">
</p>
<p>
<img src="screenshots/04-about-android-kernel.png" width="240"> <img src="screenshots/05-android-version-details.png" width="240">
</p>

Android 17, LineageOS 24.0, kernel 4.9.337-perf+ on a Moto G6.

## Download
Get the latest build from the [Releases page](https://github.com/fus0g/motorola_g6_releases/releases).

## Status
**Works:** boot, Wi-Fi, camera, fingerprint and lock screen, Bluetooth, headphone and Bluetooth audio, Jio 4G mobile data.
**Does not work:** calls and SMS on VoLTE-only carriers (for example Jio), and the standard MindTheGapps package (Play services needs EROFS, which the 4.9 kernel lacks).
**Not tested:** dual SIM, GPS, sensors, video recording, hotspot, VoWiFi, NFC, FM radio, USB OTG, battery behaviour.
See the release notes for the full list and the install steps.

## Source
- Device tree: https://github.com/fus0g/android_device_motorola_ali (`lineage-24.2`)
- Vendor blobs: https://github.com/fus0g/android_vendor_motorola_ali (`lineage-24.2`)
- Kernel: https://github.com/fus0g/android_kernel_motorola_sdm450 (`lineage-24.2`)
- LineageOS manifest: https://github.com/LineageOS/android (`lineage-24.2`)

## Disclaimer
I am not responsible for any damage to your device, bricked phones, lost data, or anything else that happens because you flashed this. You do it at your own risk.

## Feedback
Bugs, questions, random suggestions: [open an issue](https://github.com/fus0g/motorola_g6_releases/issues/new/choose). Every kind is welcome.

## Support
If you like this work, you can buy me a coffee:

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/prabhatproxy)
