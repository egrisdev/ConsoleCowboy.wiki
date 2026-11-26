# Troubleshooting

**Windows warns when I run the installer.**
The installer is not code-signed. Choose **More info → Run anyway**.

**The app says WebView2 is missing.**
Install the Microsoft Edge WebView2 Runtime from the link the app shows, then start SimpleSSH again.

**"The host key has changed" warning.**
The server is presenting a different identity than the one you trusted. If the server was reinstalled or replaced, that is expected. If not, stop and find out why before connecting.

**SimpleSSH asks for a password it used to remember.**
The saved password could not be read, usually because the connections file came from another Windows account or the Windows password was reset by an administrator. Type it once; **Remember** saves it again.

**A console tab opens a web page instead of the server's screen.**
The controller could not hand out a console session. Common causes: an iLO with only the Standard licence, an iDRAC without an Enterprise or Datacenter licence, or old firmware. The page explains which.

**A web app shows its login page instead of logging in.**
The login was refused, or the account uses two-factor login. SimpleSSH fills the login in once and does not retry, so accounts do not get locked. Type it on the page, or fix the saved password and reconnect.

**A tab says it could not connect.**
Check the address and port, and that the device is reachable from this PC. Press Enter (terminal) or **Connect again** to retry.

**Where are the logs?**
`%LOCALAPPDATA%\SimpleSSH\logs\simplessh.log` (errors only).

**Found a bug?**
Open an [issue](https://github.com/egrisdev/SimpleSSH/issues). For a security problem, report it privately: see the [security policy](https://github.com/egrisdev/SimpleSSH/security/policy).
