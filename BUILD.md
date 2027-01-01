# Windows build, align, sign and install

Run from the directory containing `OCB_decoded`. Install Java, Apktool, Android SDK Build-Tools and ADB first.

## Build
```cmd
java -jar apktool.jar b OCB_decoded -o OCB-debug-unsigned.apk
```

## Zipalign (before signing)
```cmd
C:\Android\sdk\build-tools\37.0.0\zipalign.exe -f -v 4 OCB-debug-unsigned.apk OCB-debug-aligned.apk
```

For Android 11+ targets, `resources.arsc` must remain uncompressed and 4-byte aligned.

## Sign
Use your own keystore; never commit private keys or passwords.
```cmd
C:\Android\sdk\build-tools\37.0.0\apksigner.bat sign --ks C:\path\to\your.keystore --ks-key-alias YOUR_ALIAS --out OCB-debug-signed.apk OCB-debug-aligned.apk
```

Optional standard debug keystore (if present):
```cmd
C:\Android\sdk\build-tools\37.0.0\apksigner.bat sign --ks "%USERPROFILE%\.android\debug.keystore" --ks-key-alias androiddebugkey --ks-pass pass:android --key-pass pass:android --out OCB-debug-signed.apk OCB-debug-aligned.apk
```

## Verify
```cmd
C:\Android\sdk\build-tools\37.0.0\apksigner.bat verify --verbose --print-certs OCB-debug-signed.apk
```

## Install
```cmd
adb install -r OCB-debug-signed.apk
```

If `INSTALL_FAILED_UPDATE_INCOMPATIBLE` occurs, the installed app may be signed with a different key; uninstalling it can erase app data. If `resources.arsc` alignment fails, zipalign the unsigned APK again and then sign the aligned output. Never modify an APK after signing.

A local debug signature is not an official vendor signature. Keep the package ID/version consistent with the intended installation path. This OTP-free build should be treated as a test build unless another access-control mechanism is implemented.