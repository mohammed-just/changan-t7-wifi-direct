# Fix Wi-Fi Direct not working on a Changan Allwinner T7 head unit (Android 9)

Changan's Allwinner T7 head units seem to come with Wi-Fi Direct disabled, for reasons only Changan knows. The hardware and Android both support it, but one line in a config file turns it off:

```
p2p_disabled=1
```

Because of that, apps such as [Open Headunit](https://github.com/andreknieriem/open-headunit) cannot create a Wi-Fi Direct group. Every attempt fails, usually with a `BUSY` error in the app's log.

This guide shows how to check for that line, change it to `0`, and undo the change.

> **Does your head unit reboot when Wi-Fi Direct starts?** That is a different problem, and this fix is not for it. See [If your head unit reboots](#if-your-head-unit-reboots).

## Tested on

| | |
|---|---|
| Head unit | Changan, Allwinner T7 |
| Firmware (`ro.build.id`) | `T7.C2.11` |
| Android | 9 (SDK 28) |
| Wi-Fi driver | Qualcomm, `nf3201_qcom` |

**I have confirmed the fix on this car only.** Other units can have different firmware or a different Wi-Fi chip, so do the check in step 2 first. If your result differs, change nothing.

## Before you start

- You need a computer with [adb](https://developer.android.com/tools/releases/platform-tools), a working ADB connection to the head unit, and root through `adb root`. This guide does not cover enabling ADB.
- Park the car and keep the head unit powered until you finish.
- You do this at your own risk. The steps change one file on the data partition. They do not flash anything or modify the system partition.
- **Do not post the whole config file online.** It can contain Wi-Fi Direct network names and passwords.

## 1. Connect as root

On the computer:

```
adb devices
adb root
adb shell
```

`adb devices` should list only your head unit. If you use ADB over Wi-Fi, you may need to run `adb connect` again after `adb root`.

If you see `adbd cannot run as root in production builds`, stop here. This method will not work on your firmware as it is.

Run everything from here on inside the `adb shell` window. Confirm that you are root and check the firmware:

```sh
id -u
getprop ro.build.id
```

The first command must print `0`.

## 2. Check whether you have this problem

```sh
CONF=/data/vendor/wifi/wpa/p2p_supplicant.conf
ls -l $CONF
grep -n '^p2p_disabled=' $CONF
```

| Result | Meaning |
|---|---|
| `p2p_disabled=1` | You have this problem. Continue to step 3. |
| `p2p_disabled=0` | Wi-Fi Direct is already allowed. Your problem is something else, so stop here. |
| The file exists, but `grep` prints nothing | Also allowed, because `0` is the default. Stop here. |
| `No such file or directory` | Your unit is set up differently. Stop here. |

## 3. Back up the file

```sh
BAK=/data/local/tmp/wifi-direct-backup
mkdir -p $BAK
chmod 700 $BAK
cp $CONF $BAK/p2p_supplicant.conf.orig
sha256sum $CONF $BAK/p2p_supplicant.conf.orig
```

The two long hashes must be identical. If they are not, stop.

Do this step only once. Running it again after the fix would replace your original backup.

## 4. Change the line

Prepare the new version in a separate file first:

```sh
sed 's/^p2p_disabled=1$/p2p_disabled=0/' $CONF > $BAK/new.conf
grep -c . $CONF $BAK/new.conf
grep -n '^p2p_disabled=' $BAK/new.conf
```

Both files must have the same number of lines, and the last command must show `p2p_disabled=0`. If so, write it:

```sh
cat $BAK/new.conf > $CONF
grep -n '^p2p_disabled=' $CONF
ls -lZ $CONF
```

Use `cat ... >` as shown, not `mv` or `adb push`. It keeps the file's owner, permissions and SELinux label, which the Wi-Fi service needs. On my car the owner is `wifi wifi` and the mode is `-rw-rw----`.

## 5. Load the new setting

```sh
/vendor/bin/wpa_cli -g@android:wpa_wlan0 interface_remove p2p0
```

It should print `OK`. Android then adds `p2p0` back with the new setting. On my car the normal Wi-Fi connection stayed up.

If the command is missing or fails, reboot the head unit instead. That should also load the setting, but I have not tested it as a replacement for this step.

## 6. Test it

Open the app that uses Wi-Fi Direct and start its wireless mode. While it is running:

```sh
dumpsys wifip2p | grep curState
```

| State | Meaning |
|---|---|
| `GroupCreatedState` | Working: a Wi-Fi Direct group is active. |
| `InactiveState` | Wi-Fi Direct is on, but there is no group yet. |
| `P2pDisabledState` | Normal when no app is using Wi-Fi Direct. If an app is trying to use it, the fix has not taken effect. Reboot and test again. |

On my car, creating a group failed on all 8 tries before the fix and worked on the first try after it. Wi-Fi Direct also stayed enabled after a reboot.

The `p2p_disabled` line may disappear from the file later. That is fine: the Wi-Fi service rewrites the file and leaves out default values.

## Using it with Open Headunit

In Open Headunit, go to **Settings > Wireless Connection > Wireless Mode**. **Native** mode can use Wi-Fi Direct or the head unit's hotspot.

**Native mode may still not connect after this fix.** It also needs Bluetooth to start the connection. On my firmware, the Bluetooth library separately blocks the wireless Android Auto service. Native mode connected over Wi-Fi Direct only after I patched that library as well, which is a different fix and is not covered here. If your group is created but the phone never joins, this may be why.

Wi-Fi Direct can also be slow on these units. If it is, try the hotspot option.

## If your head unit reboots

Some CS55 Plus / UNI-S owners report that the head unit reboots when an app uses Wi-Fi Direct ([#374](https://github.com/andreknieriem/open-headunit/issues/374), [#453](https://github.com/andreknieriem/open-headunit/issues/453), [#1421](https://github.com/andreknieriem/open-headunit/issues/1421)). In the log posted in #453, the group was created successfully before the reboot, so Wi-Fi Direct was not disabled on that unit.

If this happens to you, including after this fix, stop using Wi-Fi Direct. In Open Headunit, set **Network transport** to **Hotspot**. That solved it for the owner in #1421. If you applied this fix, you can also undo it with the steps below.

## Undo the change

In a root `adb shell`:

```sh
CONF=/data/vendor/wifi/wpa/p2p_supplicant.conf
BAK=/data/local/tmp/wifi-direct-backup
ls -l $BAK/p2p_supplicant.conf.orig
```

If the backup is listed and is not 0 bytes:

```sh
cat $BAK/p2p_supplicant.conf.orig > $CONF
/vendor/bin/wpa_cli -g@android:wpa_wlan0 interface_remove p2p0
```

I have not needed to undo it on my car, so these undo steps are untested.

## Why it happens

With `p2p_disabled=1`, Android's Wi-Fi service (`wpa_supplicant`) never starts its Wi-Fi Direct part. Android still reports that Wi-Fi Direct is supported, but every attempt to create a group fails. The log repeats this message:

```
Failed to get ISupplicantIface 1
```

The vendor's own template, `/vendor/etc/wifi/wpa_supplicant.conf`, has `p2p_disabled=0`. I do not know why the file actually in use has `1`.

## Report your result

If you try this, please open an issue with:

- car model and year
- whether you had changed anything on the head unit before
- output of `getprop ro.build.id`
- what step 2 showed
- whether step 6 reached `GroupCreatedState`

Please leave out Wi-Fi names, passwords, MAC addresses, serial numbers and your VIN.
