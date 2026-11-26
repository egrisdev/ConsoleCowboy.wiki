# Connections

Click **Add** (or press **Ctrl+Shift+N**), choose a **Type**, fill in the form, and save. Double-click a connection to open it in a tab.

| Type | Use it for | Usual port | Username looks like |
|---|---|---|---|
| SSH | Linux servers, switches, firewalls | 22 | `admin` |
| Remote Desktop (RDP) | Windows PCs and servers | 3389 | `DOMAIN\user` or `user@domain.com` |
| Server console (iLO, iDRAC) | The screen of an HPE or Dell server | 443 | the controller's login |
| Web app (vSphere, ESXi, Proxmox) | Management web pages | 443 (Proxmox: 8006) | `administrator@vsphere.local`, `root@pam` |

## Good to know

- **Tags** group the list (Switches, Servers, …). Type them in the connection form. A connection with several tags shows under each one. Drag a connection onto another tag to move it.
- **Password:** leave it empty to be asked each time. Tick **Remember** in that prompt to save it.
- **Address:** for consoles and web apps you can paste the address straight from your browser, for example `https://pve-01.example.com:8006/`.
- **First connection:** SimpleSSH shows the server's fingerprint and asks whether you trust it. It remembers your answer and warns you loudly if it ever changes.
- **SSH keys:** pick a key file, paste a key, or let SimpleSSH make one (**New key…**).
- **Extra login codes:** if a server asks for a verification code, a small prompt shows the question. Codes are never saved.

## Edit or remove

Select a connection and press **F2** to edit or **Del** to remove, or use the right-click menu.
