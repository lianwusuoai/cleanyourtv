# X96Q (Allwinner H313)

An X96Q streaming box: Allwinner H313, Android 10 (SDK 29), 1 GB RAM, 1280x720 at density 213,
32-bit `armeabi-v7a`, Wi-Fi only. Firmware `X96Q_20251113-1021`, build
`google/walley/eros-p1:10/QP1A.191105.004/eng.yxt-rd.20251113.102001:userdebug/test-keys`.

The ROM reports `ro.product.manufacturer=Google` and device `eros-p1`, the Allwinner "walley"
reference board, so nothing here is branded X96 until you open the stock launcher:
`/system/app/LauncherH313/LauncherH313.apk`, package `com.droidlogic.xlauncher`, a tile grid headed
"Smartbox". There is no tuner and no HDMI input, so the list has no Live TV package to protect and
nothing to keep for an input service.

## The list

`examples/x96q-h313/debloat.txt` is the list: 45 packages, all disabled with `pm disable-user`, none
uninstalled. It takes the vendor app store, the memory cleaner, the vendor accessibility helper, the
"KD Play" / KM Store app store, the RemoteCare remote-support agent, the Allwinner factory and
burn-in tests, log-capture tooling, Google feedback and setup leftovers, AOSP print/media/screensaver
extras and the calendar and contacts providers.

Kept: Play Store and Play Services, the on-screen keyboard, Bluetooth and the remote, the network and
input Settings, the file manager (`com.softwinner.TvdFileManager`), and the display-density helper
`com.android.syslock` (`/system/app/Mdensity`), which owns a boot receiver and the density settings.

```bash
TV_HOST=<tv ip> tools/disable.sh examples/x96q-h313/debloat.txt
```

## Undo

```bash
TV_HOST=<tv ip> tools/restore.sh examples/x96q-h313/debloat.txt com.droidlogic.xlauncher
```

The stock launcher goes back as Home; a package that was already off before this list stays off.

## The Device Owner cannot be disabled

This box ships `com.easycontrol.mdm` as **Device Owner**: a remote-management (kiosk) agent with the
power to install apps and re-enable packages. It is not in the list, because this firmware refuses to
disable it at all:

```
$ pm disable-user --user 0 com.easycontrol.mdm
Security exception: Cannot disable a protected package: com.easycontrol.mdm
$ dpm remove-active-admin com.easycontrol.mdm/com.easycontrol.mdm.receiver.DeviceOwnerReceiver
java.lang.SecurityException: Attempt to remove non-test admin
```

Only a factory reset, or root, removes it. On this unit it stayed enabled across a reboot and did not
re-enable anything the list had disabled, so the rest of the debloat holds. It is kept off Home with
`hidden_apps` in `examples/x96q-h313/config.json`.

## Network ADB is open

The build reports `ro.adb.secure=0`, so port 5555 answers any device on the LAN with a shell and no
"Allow" prompt. Switch USB debugging and Network/ADB debugging off in Developer options when the
session is done, reboot, and check:

```bash
TV_HOST=<tv ip> tools/venv/bin/python -I tools/adb-closed.py <tv ip>
```

## The launcher and the dock

The box was cleaned with the launcher from this repo, which takes Home from `com.droidlogic.xlauncher`
(the list names it too; `launcher/build-and-install.sh` disables it as well once the replacement is
Home, and `tools/disable.sh` skips it until then). `examples/x96q-h313/config.json` is that unit's
dock: Netflix alone in a seven-slot dock, with the two firmware updaters and the Device Owner agent
hidden from Home.

```bash
TV_HOST=<tv ip> tools/theme.sh examples/x96q-h313
```

## After a firmware update

An update reinstalls the stock launcher and brings the listed packages back. Re-open ADB, then:

```bash
TV_HOST=<tv ip> tools/venv/bin/python -I tools/check.py examples/x96q-h313/debloat.txt
TV_HOST=<tv ip> tools/venv/bin/python -I tools/check.py examples/x96q-h313/debloat.txt --fix
```
