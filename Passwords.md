# Passwords

- Saved passwords are **encrypted with your Windows account**. There is no master password to remember: sign in to Windows as usual and SimpleSSH can read them.
- Someone who copies your `connections.json` file cannot read the passwords without your Windows account.
- This does not protect against malware, or another person, running programs as you while you are signed in. No password store that skips the password prompt can.

## Extra lock with a security key (optional)

**File → Security key… → Turn on** makes saved passwords also need your FIDO2 security key (a YubiKey, for example). You touch the key when SimpleSSH starts.

Setup shows a **recovery key** once. Store it in your password manager: it is the way back in if the security key is lost.

## Where things are stored

Everything is in `%APPDATA%\SimpleSSH`:

| File | What it holds |
|---|---|
| `connections.json` | Your connections (passwords encrypted) |
| `known_hosts.json` | Servers and certificates you chose to trust |
| `settings.json` | Window size, font size and similar |

Back up that folder to keep your connections. Passwords in a copy only open under the same Windows account.
