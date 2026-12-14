# Emrox Launcher

Emrox Launcher is my own custom Android home launcher for the **Innioasis Y2**, designed for the Android 4.4 (Developer) firmware.

It features a nostalgic Windows 98-inspired aesthetic, bringing a touch of retro computing to the Innioasis Y2.

## Features

The launcher currently includes:

- Video playback
- Image viewer
- Music playback (Alpha)
- File Manager (Beta)
- Access to Android settings
- Small customization options

## How to Install

### Requirements
- Innioasis Y2 running Android 4.4 (Developer) firmware
- A PC
- ADB (Android Debug Bridge) tools
- USB cable

### Installation Steps

**1.** Flash the Android 4.4 (Developer) firmware onto your device using the official updater.

**2.** Install ADB tools on your PC.

**3.** Download `emroxlauncher.apk` to your PC's Downloads folder.

**4.** Connect your Innioasis Y2 to your PC using a USB cable.

**5.** Open Command Prompt (CMD) in your Downloads folder and enter the following command:

```bash
adb push emroxlauncher.apk /sdcard/Download/emroxlauncher.apk
```

**6.** Once the transfer is complete, run this command to open the APK installer:

```bash
adb shell am start -a android.intent.action.VIEW -d "file:///sdcard/Download/emroxlauncher.apk" -t "application/vnd.android.package-archive"
```

**7.** The package installer should now open on your device. If prompted, allow installation from unknown sources and proceed with the installation.

**8.** Once installed, press the Back button. Your device may ask which home launcher you want to use. Select **Emrox Launcher** and choose **Always**.

That's it! Enjoy your new launcher!

## Additional Information

The ADB commands provided above are also useful for installing other APK files on your Innioasis Y2. Keep them handy if you're interested in experimenting with Android modifications.
