1.  Download Android Debug Bridge (adb) [here](https://developer.android.com/studio/releases/platform-tools).
2.  When properly installed, running the `adb version` command would yield the following results:
3.  Follow the guide [here](https://developer.android.com/studio/command-line/adb) to connect your device to your computer.
4.  Run `adb shell pm list packages` to get a list of packages on your device.
5.  Run the following command to uninstall the package:
    `adb shell pm uninstall --user 0 com.package.name`