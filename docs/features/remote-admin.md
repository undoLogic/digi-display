# Remote Admin

**Status:** Implemented.

Remote access is off by default. Nothing opens a public listener unless the config or a command asks for it, and no firewall rules are changed.

## SSH

`"remote_admin": {"ssh": true}` makes `apply` run `sudo systemctl enable --now sshd.service`. Keep SSH limited to trusted networks.

## RDP

`"remote_admin": {"rdp": true}` makes `apply` turn on KDE's RDP server (KRDP) for the user running it. Nothing needs to be set in System Settings. Apply:

1. Installs a login fix. KRDP ships `NoNewPrivileges=true`, which blocks the SELinux transition PAM needs to check passwords, so every RDP login fails. The fix is `/etc/systemd/user/app-org.kde.krdpserver.service.d/override.conf` with `NoNewPrivileges=false`.
2. Creates a self-signed certificate in `~/.local/share/krdpserver/`, unless one is already configured.
3. Allows login with the user's Linux username and password (`SystemUserEnabled` in `~/.config/krdpserverrc`).
4. Pre-approves remote desktop, so nobody has to accept a prompt on the box's screen.
5. Starts the server now and at every login. It is restarted only when something changed, so running `apply` over RDP does not drop the session.

## One-way settings

`ssh` and `rdp` only switch things on. Setting them back to `false` does not disable SSH, stop the RDP server or remove the RDP fix. To undo by hand:

```bash
sudo systemctl disable --now sshd.service
systemctl --user disable --now app-org.kde.krdpserver.service
sudo rm -rf /etc/systemd/user/app-org.kde.krdpserver.service.d
```

## Tailscale

Separate from the config, and opt-in:

```bash
just tailscale
```

It checks that Tailscale is installed, enables `tailscaled`, shows the status, and offers to run `sudo tailscale up`.

## Testing

### Remote access

**Intent:** Remote access exists only when asked for.

**Surfaces:**
- `scripts/digidisplay-apply` (`enable_ssh`, `enable_rdp`)
- `scripts/digidisplay-tailscale`

#### Scenarios

- [ ] With defaults, `apply` leaves `sshd` disabled and installs no KRDP override.
- [ ] `"ssh": true` makes `ssh user@device` work after apply.
- [ ] On a fresh box, `"rdp": true` lets an RDP client log in with the user's password after one `apply`, without opening System Settings or approving a prompt on the box.
- [ ] RDP still works after a reboot.
- [ ] Running `apply` again over RDP does not drop the session.
- [ ] `just tailscale` without Tailscale installed prints install instructions and exits.
