# Installation

## How to allow running pyMINFLUX on Windows 

Windows may not allow pyMINFLUX to run directly on Windows, because pyMINFLUX.exe is not digitally signed.

<p align="center">
    <img src="./img/windows_defender_one.png" width="500px" alt="Windows protected your PC: Microsoft Defender SmartScreen prevented an unrecognized app from starting. Running this app may put your PC at risk">
</p>

By clicking on "More info", you will be given the option to **"Run anyway"**. 

<p align="center">
    <img src="./img/windows_defender_two.png" width="500px" alt="Run anyway.">
</p>

After you have clicked on this button once, pyMINFLUX will be allowed to start with no more complaints.

## How to allow running pyMINFLUX.app on macOS (*a.k.a.* how to remove pyMINFLUX.app from macOS's quarantine)

Recent version of macOS may prevent pyMINFLUX.app from running with following error:

<p align="center">
    <img src="./img/macos_quarantine.png" width="400px" alt="yMINFLUX.app is damaged and can't be opened. You should move it to the Bin.">
</p>

This confusing message indicates that we are not *known* developers.

If this happens, please do the following:

* Move pyMINFLUX.app to `/Applications`.
* Check whether the app has been quarantined by macOS:
```bash
$ xattr -l /Applications/pyMINFLUX.app
com.apple.provenance:
com.apple.quarantine: 0183;671bc177;Safari;6F20...
``` 
* If `xattr -l` returns a `com.apple.quarantine` string, then pyMINFLUX.app is indeed prevented from running by the operating system .
* To remove the app from quarantine, run the following command:
```bash
$ xattr -d com.apple.quarantine /Applications/pyMINFLUX.app
```
* Run `xattr -l` again to confirm that the quarantine attribute has been removed:
```bash
$ xattr -l /Applications/pyMINFLUX.app
com.apple.provenance:
```
* Double-click the pyMINFLUX.app icon in Applications: the app should now start successfully!