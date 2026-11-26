# Install

1. Download `SimpleSSH-<version>-x64.msi` from the [latest release](https://github.com/egrisdev/SimpleSSH/releases/latest).
2. Run it. Windows may show a SmartScreen warning because the installer is not code-signed; choose **More info → Run anyway**.
3. Start **SimpleSSH** from the Start menu.

Nothing else needs installing. The app needs the Microsoft Edge **WebView2 Runtime**, which Windows 11 and current Windows 10 already have; if it is missing, the app tells you where to get it.

## Update

Install the newer `.msi` over the old one. Your connections are kept.

## Uninstall

*Settings → Apps → SimpleSSH → Uninstall*. This removes the program but keeps your connections in `%APPDATA%\SimpleSSH`. Delete that folder by hand if you want them gone.

## Install without clicking

```
msiexec /i SimpleSSH-<version>-x64.msi /qn
```
