# LineageOS 24 (Android 17) for the Moto G6 (ali)

**We got Android 17 on the G6 before 2027, the best Christmas gift ever 🎄**

An unofficial LineageOS 24 build for the Moto G6 (`ali`) running a 4.9 kernel. **Yes, this is real, and it is not a prank.** A phone from 2018 is now running an Android from 2026, and it is just as surprised as you are.

> ⚠️ **Alpha 1. Not intended for daily use.** Tested only on a 4 GB / 64 GB XT1925-13 (retin) unit. If yours is a different one, you are a brave volunteer.

## Screenshots
<p>
<img src="screenshots/01-home.png" width="240"> <img src="screenshots/06-app-drawer.png" width="240"> <img src="screenshots/03-settings.png" width="240">
</p>
<p>
<img src="screenshots/04-about-android-kernel.png" width="240"> <img src="screenshots/05-android-version-details.png" width="240">
</p>

Android 17, LineageOS 24.0, kernel 4.9.337-perf+ on a Moto G6. Yes, that kernel number is correct, and no, it is not a typo.

## Download
Get the latest build from the [Releases page](https://github.com/fus0g/motorola_g6_releases/releases).

## Status
**Confirmed on this release:** boots (the bar was low, and we cleared it), Wi-Fi, mobile data on 4G (tested on Jio), camera (the first preview was black because the tester lives in a cave).
**Worked on earlier development builds, not re-checked on this exact zip:** fingerprint and lock screen, Bluetooth, headphone and Bluetooth audio.
**Does not work:** calls and SMS on VoLTE-only carriers (for example Jio), so your phone can browse the internet but cannot phone anyone, very modern. The standard MindTheGapps package also fails (Play services needs EROFS, which the 4.9 kernel lacks), so enjoy the Google-free life.
**Not tested:** dual SIM, GPS, sensors, video recording, hotspot, VoWiFi, NFC, FM radio, USB OTG, battery behaviour. Consider yourself the QA department.
See the release notes for the full list and the install steps.

## Source
- Device tree: https://github.com/fus0g/android_device_motorola_ali (`lineage-24.2`)
- Vendor blobs: https://github.com/fus0g/android_vendor_motorola_ali (`lineage-24.2`)
- Kernel: https://github.com/fus0g/android_kernel_motorola_sdm450 (`lineage-24.2`)
- LineageOS manifest: https://github.com/LineageOS/android (`lineage-24.2`)

## Disclaimer
I am not responsible for any damage to your device, bricked phones, lost data, or anything else that happens because you flashed this. You do it at your own risk. If your phone turns into a very thin paperweight, that is between you and the paperweight.

## Feedback
Bugs, questions, random suggestions: [open an issue](https://github.com/fus0g/motorola_g6_releases/issues/new/choose). Every kind is welcome, even the ones that just say "hi".

## Support
If you like this work, you can buy me a coffee:

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/prabhatproxy)
