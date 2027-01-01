# OCB decoded source and maintenance

This repository contains the original OCB APK resources. The complete decoded source project with the OTP-removal and launcher-icon changes is supplied as `OCB_decoded_OTP_REMOVED_ICON_FIXED.zip` in the accompanying project artifact.

## Changes prepared
- Remove the OTP prompt and network-verification gate from `MainActivity.Z(Runnable)` so the existing OTA continuation runs directly.
- Remove OTP-only callback classes `O50.smali` and `V50.smali`.
- Add the adaptive launcher icon XML under `res/mipmap-anydpi-v26/`; retain the manifest `icon` and `roundIcon` references.
- Preserve OTA package/payload verification and Update Engine logic.

> Security: this build has no OTP access control. Do not distribute it as a production updater where OTP is required. Removing OTP does not bypass Android/OPPO payload verification or make an incompatible OTA compatible.

See `BUILD.md` for Windows build, zipalign, signing, verification and installation.