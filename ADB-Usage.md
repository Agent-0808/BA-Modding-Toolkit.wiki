# Connecting to Android Devices via ADB

[简体中文](../ADB使用方法)

> This guide explains how to connect to an Android phone directly via ADB and use the game resources on the device, so you no longer need to manually copy the Android folder from your phone to your PC.
>
> The **Mod Update** feature is used as an example below; the same steps apply to other features (such as Batch Update).

ADB (Android Debug Bridge) is an official Android debugging tool provided by Google, freely available on the [Android developer website](https://developer.android.com/studio/releases/platform-tools) and widely used by Android developers and users around the world.

ADB allows your PC to communicate directly with Android devices with elevated file access privileges: the program can read bundle resources from the game directory on your phone, and push updated files back to their original location on the device, with no need to manually copy or organize files — saving you the trouble of transferring the Android folder back and forth.

## 1. Preparation (Phone)

ADB communicates with Android devices via USB. Before starting, make sure **Developer options** is enabled and **USB debugging** is turned on:

1. Go to `Settings → About phone` and tap `Build number` 7 times to unlock Developer options;
2. Go back to `Settings → System → Developer options` (the location may vary by device) and enable `USB debugging`;
3. Connect your phone to the PC with a USB cable. When the popup appears on the phone, allow USB debugging (it is recommended to check "Always allow").

## 2. Download and Configure ADB (PC)

1. Download `android-platform-tools` from the official [Android Platform-Tools download page](https://developer.android.com/studio/releases/platform-tools) (you can also click the download guide link in `Settings → ADB Settings` in the program);
2. Extract the archive to any location;
3. Open `Settings → ADB Settings` in the program and enter the full path to `adb.exe` in `ADB Path`
   (if adb has been added to the system PATH environment variable, you can simply enter `adb`);
4. Click the `Detect` button. When "ADB detected successfully" appears, the configuration is complete.

## 3. Connect the Device

1. Keep the phone connected to the PC via USB;
2. In `Settings → ADB Settings → Device Selection`, click `Refresh`. The program will list the connected devices along with their status;
3. Device status meanings:
   - **Device ready**: connected and ready to use;
   - **Device unauthorized**: allow the USB debugging authorization popup on your phone, then refresh again;
   - **Device offline / not connected**: check the cable and driver, then refresh again.

## 4. Switch the File Source

1. Open `Settings → Path Settings` and set `File Source` to:
   - `Android Global (ADB)`, or
   - `Android Japan (ADB)`;
2. If switching shows "ADB device not connected", the device is not connected or not authorized yet — complete the previous steps first;
3. (Optional) The program uses the default game resource directories automatically:
   - Global: `/storage/emulated/0/Android/data/com.nexon.bluearchive/files/PUB/Resource/`
   - Japan: `/storage/emulated/0/Android/data/com.Yostar JP.BlueArchive/files/`
   If the directory on your device is different, use the browse button next to `Android (Global) Directory` / `Android (Japan) Directory` to select the resource directory on the device in the **ADB directory selector**.

## 5. Using It in Mod Update

1. Go to the `Mod Update` tab and drop in the Mod files to be updated or ported, just like in local mode;
2. After selecting the modified file, the program will automatically search for the corresponding original bundle file **on the phone**;
   - The search scope (Global) covers the `GameData/Android/` and `Preload/Android/` directories (`AssetBundles/` for the Japan server);
   - You can also click the `Browse File...` button to open the **ADB file selector** and browse/select files on the device directly;
3. The found original files are **pulled to the local cache** via ADB before comparison. The first pull takes a while to complete; subsequent uses of the same files will hit the cache directly and run faster;
4. After the update is done, perform the replace operation. The program will show a confirmation dialog listing the files to be pushed to the phone; once confirmed, they are pushed back to their original paths on the device automatically.

## 6. ADB Cache Management

- Bundle files pulled from the device are stored in a local cache directory (by default `Addons/adb_cache` under the program directory, changeable in `Settings → ADB Settings → Cache Path`);
- The cache panel shows the current cache size; click `Clear Cache` to delete all cached files at once;
- After the game updates its resources, or if you have modified files on the device manually, it is recommended to clear the cache to make sure comparisons are based on the latest files.

## 7. Notes

- Keep the phone connected to the PC via USB throughout the process; do not disconnect the device or let the screen lock interrupt debugging during a push;
- It is recommended to perform the replace operation with the game client **closed**, as the game may occupy bundle files and cause the push to fail;
- Restart the game client after pushing to see the updated results;
- ADB mode also supports Batch Update and other features; once the file source is switched, all tabs automatically use the resources on the device.
