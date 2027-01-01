# OTP removal and launcher icon patch

## Smali change
In `OCB_decoded/smali/com/bhlnk/ocb/MainActivity.smali`, replace the entire method `Z(Ljava/lang/Runnable;)V` with:

```smali
.method public final Z(Ljava/lang/Runnable;)V
    .locals 0

    # OTP gate removed: continue with the existing OTA installation flow.
    invoke-interface {p1}, Ljava/lang/Runnable;->run()V

    return-void
.end method
```

Delete the OTP-only synthetic callback files:
- `OCB_decoded/smali/rikka/shizuku/O50.smali`
- `OCB_decoded/smali/rikka/shizuku/V50.smali`

## Launcher icon
Keep `AndroidManifest.xml` application `android:icon` and `android:roundIcon` pointing to `@mipmap/APKTOOL_RENAMED_0x7f0e0001`. Ensure this adaptive icon resource exists at:

`OCB_decoded/res/mipmap-anydpi-v26/APKTOOL_RENAMED_0x7f0e0001.xml`

Its background and foreground resource references are retained from the supplied decoded project. The `v26` qualifier is required for adaptive icons.

## Scope
This removes OTP authentication from the app's OTA-install gate. It does not change payload hash validation, OTA metadata parsing, package compatibility checks, or Update Engine calls. Test carefully before use.