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

## Complete feature table

**Legend:** ✅ works (confirmed on this exact release) · 🟡 worked on earlier development builds, not re-checked on this zip · ⚪ not tested · ❌ broken · ➖ not present on this device

| Area | Feature | Status | Notes |
|---|---|---|---|
| **Basics** | Boot | ✅ | Boots to the Lineage setup wizard and launcher |
| | Display and brightness | ✅ | 1080×2160 |
| | Touchscreen | ✅ | Used to finish the setup wizard |
| | SELinux | ✅ | Enforcing |
| | Google apps (stock MindTheGapps) | ❌ | Needs EROFS, which the 4.9 kernel lacks. Do not flash it |
| **Connectivity** | Wi-Fi | ✅ | Connects and has internet |
| | Wi-Fi hotspot | ⚪ | |
| | Wi-Fi Direct | ⚪ | Reported by the system, not tested |
| | Bluetooth | 🟡 | |
| | Bluetooth LE | ⚪ | |
| | Mobile data (4G) | ✅ | Tested on Jio |
| | NFC | ➖ | The system does not report NFC on this unit |
| | GPS / location | ⚪ | Reported by the system, not tested |
| | USB file transfer (MTP) | ✅ | Seen by the computer as a Google (MTP) device |
| | USB debugging (adb) | ✅ | Off by default, enable it in Developer options |
| | USB OTG / host | ⚪ | Reported by the system, not tested |
| **Calls and SIM** | Calls on VoLTE-only carriers | ❌ | VoLTE does not register (for example Jio) |
| | SMS on VoLTE-only carriers | ❌ | Same cause as above |
| | Calls and SMS on other carriers | ⚪ | |
| | VoLTE | ❌ | Works on the stock ROM, not here |
| | VoWiFi | ⚪ | |
| | Dual SIM (slot 2) | ⚪ | Slot 2 was empty during testing |
| **Audio** | Headphone jack audio | 🟡 | |
| | Bluetooth audio | 🟡 | |
| | Loudspeaker | ❌ | Dead on the test unit, probably a hardware fault |
| | Earpiece | ❌ | Dead on the test unit, probably a hardware fault |
| | Microphone | ⚪ | |
| | FM radio | ⚪ | App is included, hardware untested |
| | Vibration | ⚪ | |
| **Camera** | Rear camera photos | ✅ | Preview works. Reports full camera capability level |
| | Front camera | ⚪ | |
| | Flash and autofocus | ⚪ | Reported by the system, not tested |
| | Video recording | ⚪ | |
| **Security** | Fingerprint sensor | 🟡 | |
| | Lock screen | 🟡 | |
| **Sensors** | Accelerometer, gyroscope (BMI160) | ⚪ | Detected by the system, not tested in use |
| | Magnetometer (AK09918) | ⚪ | Detected by the system, not tested in use |
| | Proximity and light (EPL259x) | ⚪ | Detected by the system, not tested in use |
| | Step counter and detector | ⚪ | Detected by the system, not tested in use |
| **Power** | Charging | ✅ | Charging is detected over USB |
| | Fast charging | ⚪ | |
| | Battery life and sleep behaviour | ⚪ | |

Hardware on the test unit: moto g(6) XT1925-13, 4 GB RAM (3.6 GB usable), Qualcomm SDM450.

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
