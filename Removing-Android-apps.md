1.  Download Android Debug Bridge (adb) [here](https://developer.android.com/studio/releases/platform-tools).
2.  When properly installed, running the `adb version` command would yield the following results:
![adb version](https://github.com/UndefinedMuki/remove-android-apps/blob/master/img/adb-version.PNG)
3.  Follow the guide [here](https://developer.android.com/studio/command-line/adb) to connect your device to your computer.
4.  Run `adb shell pm list packages` to get a list of packages on your device. See below for more options listing the packages.
5.  Run the following command to uninstall the package:

    **Be careful about the apps you remove. If you're unfamiliar about what a package does - figure it out or don't remove it.**

    `adb shell pm uninstall --user 0 com.package.name`

### adb commands
`adb shell pm list packages -f` See associated files

`adb shell pm list packages -d` Only show disabled packages

`adb shell pm list packages -s` Only show system packages

`adb shell pm list packages -3` Only show third-party packages