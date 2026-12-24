# DigiDisplay

DigiDisplay turns an Aurora DX computer into a dedicated browser appliance. It covers three products:

- **Digital signage**: a screen that shows a website or slideshow all day.
- **Interactive terminals**: a touch screen people use, which resets itself when they walk away.
- **Secure workstations**: a locked-down app screen that each user logs into.

DigiDisplay is open core. This client is free (Apache 2.0). DigiDisplay cloud (managed configs, hosting, content) is the paid service. If a box breaks, buy a new box, plug it in, log in, and you're done.

## Feature status

| Feature | Status  |
| --- |---------|
| Cloud mode: Firefox kiosk opens configured URL | Tested  |
| Kiosk auto-start, browser auto-restart, screen never sleeps | Built   |
| `init` basic config | Built   |
| `init --advanced` (all keys) | Built   |
| `apply` | Built   |
| `status` shows final settings and their source | Built   |
| Profiles: signage, terminal, workstation defaults with overrides | Built   |
| Signage profile | Built   |
| Interactive terminal: on-screen keyboard on touch | Built   |
| Interactive terminal: idle return to home after 90s | Planned |
| Secure workstation: Linux login, idle screen lock | Built   |
| `login` (CLI auth, per-box token) | Built   |
| `pull` (config with box's own token, hostname reported) | Built   |
| Timestamped config backups, owner-only permissions | Built   |
| Local mode: clone to `~/digidisplay-webroot`, run Docker Linux script | Built   |
| `update-app` (explicit local app update) | Built   |

**Status key:** 
Tested = passed the fresh-VM checklist. 
Built = code exists, not yet tested.
Planned = committed, not built yet.

## Profiles

A **profile** decides how the machine behaves. Pick one with the `profile` key.

- **`signage`**: kiosk, logs in automatically, no on-screen keyboard, never locks. See [docs/profiles/signage.md](docs/profiles/signage.md).
- **`terminal`**: everything signage does, plus an on-screen keyboard when a text field is touched, and the page returns home after 90 idle seconds. See [docs/profiles/terminal.md](docs/profiles/terminal.md).
- **`workstation`**: no automatic login; each person logs into Linux, then the app opens. The screen locks after 10 idle minutes. See [docs/profiles/workstation.md](docs/profiles/workstation.md).

## Quick start

On a fresh Aurora DX install, open a terminal:

```bash
cd ~
git clone https://github.com/undoLogic/digi-display.git digi-display
cd ~/digi-display
```

Then either log in to DigiDisplay cloud:

```bash
just login     # asks for your email and password, then downloads this device's config
just apply
```

or create a local config with no cloud account:

```bash
just init      # or: just init terminal / just init workstation
just apply
```

Run every `just` command from inside `~/digi-display`. These are separate from Aurora's own `ujust` commands.

## Setting up a DigiDisplay box: full checklist

From a new computer to a box that's taped up and ready to ship. Follow it in order, every time.

**Prefer to skip the setup?** [Contact us](https://www.digi-display.com) and we'll ship a fully working computer to your business, ready to plug in.

### 1. Hardware

1. **Get the computer.** A business mini PC with 16 GB RAM, an SSD and Intel graphics is plenty. Use one model per site, so one spare covers every box there.
2. **Replace the CMOS battery** (usually a CR2032) on every computer. A dead battery resets the BIOS settings after a power cut, and the box then stays off until someone presses the power button.
3. **While the case is open,** check the Wi-Fi card is fitted and its antennas are attached.
4. **Take photos** for your records:
   - the inside, after the battery swap
   - the back (ports)
   - the front (ports, e.g. whether it has USB-C)
   - the serial number and model sticker

### 2. BIOS

Do all BIOS settings in one go (the battery swap resets them anyway):

1. **Power on after power loss:** enabled.
2. **Secure Boot:** leave it **on**. It stops tampered software from loading at startup. Turning it off is not recommended.
3. **Check the model and CPU** shown in the BIOS match what you expected.

**Test it:** pull the power cord, plug it back in. The computer must power on by itself.

### 3. Install Aurora

1. Insert the USB stick with the Aurora DX installer and restart.
2. Open the one-time boot menu by tapping the key repeatedly as the computer powers on:

   | Manufacturer | Boot menu key |
   | --- | --- |
   | HP | F9 (or Esc for the startup menu) |
   | Lenovo | F12 (ThinkPads: Enter, then F12) |
   | Dell | F12 |
   | Acer | F12 |
   | ASUS | F8 or Esc |
   | MSI | F11 |
   | Gigabyte | F12 |
   | Intel NUC | F10 |

   Pick the **UEFI** entry for the USB stick.
3. **Check Wi-Fi** on the installer's network screen. If you see nearby networks, the card works. If the list is empty, plug in a USB Wi-Fi dongle now.
   - Tested dongles: *[to be added]*
4. **Disk:** erase the entire disk. No dual boot.
5. **Encryption:**
   - **Signage and terminal: do not encrypt.** An encrypted disk asks for a passphrase at every start, so the box could never come back on its own after a power cut or a restart.
   - **Workstation: encrypt.** Someone sits down at it anyway, so the passphrase at boot is expected.
6. **User account:**
   - Enter the username and password for this customer. Never put the password on the sticker.
   - Make the account an administrator.
7. Time zone and the remaining options as needed.
8. **Secure Boot key:** on the first restart, Aurora asks you to enrol its key. The password is `universalblue` (all lowercase, one word).

### 4. First boot

1. Connect to Wi-Fi.
2. **Check the Wi-Fi adapter can run the setup hotspot** (signage and terminal in cloud mode; workstations and local mode never open it):

   ```bash
   iw list | grep -A 10 "Supported interface modes"
   ```

   Look for `* AP`. If it's missing, swap in a dongle that has it now, before setting anything else up.
3. **Update Aurora** and let first-boot setup finish:

   ```bash
   ujust update
   ```

   If it says automatic updates are currently running, let them finish, then run it again.
4. Check whether an update is waiting:

   ```bash
   rpm-ostree status
   ```

   If a new deployment is waiting, reboot. Now you have a current system.

### 5. Remote access (Tailscale)

Do this on your own trusted network: until step 6 is finished, SSH still accepts the password.

1. On the box, turn on the SSH server once:

   ```bash
   sudo systemctl enable --now sshd
   ```

2. Join Tailscale with a QR code, so no key ever sits on the box or a USB stick:

   ```bash
   sudo systemctl enable --now tailscaled
   sudo tailscale up --qr
   ```

   Scan the QR code with your phone and approve the login.
3. **In the Tailscale admin console, tag the box** (e.g. `tag:digidisplay`). **Then check key expiry is disabled** for it, and disable it there if it isn't. Otherwise the box drops off after about 180 days.
4. From now on, connect to the box from your own computer **only through its Tailscale address**, even in the same room.
5. **Add your SSH public key to the box.** Do this before step 6, which turns password login off.

   From your own computer, SSH into the box with the admin password you chose when setting it up:

   ```bash
   ssh USERNAME@TAILSCALE-HOST-NAME
   ```

   Then, on the box:

   ```bash
   mkdir -p ~/.ssh
   chmod 700 ~/.ssh
   touch ~/.ssh/authorized_keys
   chmod 600 ~/.ssh/authorized_keys
   nano ~/.ssh/authorized_keys
   ```

   In `nano`, paste your **public** key (the contents of your `.pub` file, never the private key) on one line, then save.

   **Test it:** keep this session open and SSH in again from a second terminal. It must log you in without asking for the box's password. If it doesn't, fix that before going on.

### 6. Install DigiDisplay

Leave the box logged in to its desktop. From your computer, over SSH on the Tailscale address:

```bash
ujust aurora-cli
cd ~
git clone https://github.com/undoLogic/digi-display.git digi-display
cd ~/digi-display
just init          # or: just init terminal / just init workstation
nano ~/digidisplay.json
```

Example config. Replace every value with this box's own:

```json
{
  "profile": "signage",
  "mode": "cloud",
  "url": "https://example.com",
  "hostname": "digi-customer-112",
  "wifi": [
    { "ssid": "Shop WiFi", "password": "shop-password" }
  ],
  "hotspot": {
    "password": "choose-a-password"
  },
  "remote_admin": {
    "rdp": true
  }
}
```

- `hostname`: customer name plus your record number, e.g. `digi-customer-112`. The number belongs to the physical box for its whole life; if the box later goes to another customer, it is reflashed and renamed but keeps its number. Use the same ID on the sticker and in your records.
- `profile`: `signage`, `terminal` or `workstation`
- `mode` and `url`: see [Cloud and local mode](#cloud-and-local-mode)
- `wifi`: the site's Wi-Fi, if you know it. Otherwise delete the whole `wifi` block.
- `hotspot.password`: change it from the default for each customer (8 to 63 characters).
- `hotspot.ssid`: optional. The hotspot's name is the box's hostname (e.g. `digi-customer-112`), not "DigiDisplay", unless you set this.
- `remote_admin.rdp`: `true` if you manage the box over RDP. `just apply` then turns on the RDP server. SSH has no setting: it is always on, by key only.

Keep real customer values in your own private config template, never in this repository.

Then:

```bash
just apply
just status
```

Apply turns SSH password login off, and closes SSH and RDP on the local network. You stay connected because you're on Tailscale.

**Optional:** if the box still shows its old name in Tailscale, set it to the new hostname:

```bash
sudo tailscale set --hostname="$(hostname)"
```

From then on, connect with the new name.

### 7. Test

1. **SSH:** log in over the Tailscale address with your key. Then check a password login is refused. This must end in `Permission denied`, without asking for a password:

   ```bash
   ssh -o PubkeyAuthentication=no USERNAME@TAILSCALE-HOST-NAME
   ```

2. **RDP:** connect over the Tailscale address (e.g. with Remmina). Log in with the box's Linux username and password. If it fails, see [Troubleshooting](#troubleshooting).
3. **Hard power test:** pull the power cord and plug it back in. Without touching the box, check that it:
   - powers on by itself
   - logs in on its own
   - opens the kiosk
   - is reachable again over SSH and RDP through Tailscale

   A workstation stops at the disk passphrase and then the login screen. Enter both, then check the rest.
4. **One-hour screen test** (signage and terminal; a workstation locks after 10 idle minutes on purpose): leave the box alone for an hour. No mouse, no keyboard, and no RDP session (a remote session can keep the screen awake and hide the problem). Afterwards the screen must still be on, not dimmed, and not locked.

### 8. Ship

1. Save the box's record: ID, hostname, customer, the four photos, and the date of the battery swap.
2. **Put the sticker on the computer:** DigiDisplay logo, a QR code to `digi-display.com/help`, and the box's ID. Never a password.
3. **Put it in the box and tape it shut. Right away.** Taped means done: no reopening, no second-guessing.

---

*Don't want to do this yourself? We ship DigiDisplay boxes ready to plug in.*

## Configuration

Everything lives in one file in your home folder: `~/digidisplay.json`. On Aurora, home is `/var/home/<user>`, so with a user named `digidisplay` the full path is `/var/home/digidisplay/digidisplay.json`. A basic config needs three keys:

```json
{
  "profile": "signage",
  "mode": "cloud",
  "url": "https://www.digi-display.com/en/Pages/demoSlideshow"
}
```

### Advanced: overrides

The profile fills in every other setting. Any key you write in the file wins over the profile default. `just init --advanced` writes every available key so you can see and change them.

`just status` prints the final settings and where each one came from (`config`, `profile:<name>`, `mode:<name>`, or `default`).

All keys are listed in [docs/features/config-schema.md](docs/features/config-schema.md).

**Keep this file private.** After `just login` it contains the device token, and in local mode it can contain a deploy key. DigiDisplay sets the file and its backups to owner-only (600). Do not share or commit it.

## Cloud and local mode

**Mode** decides where the content comes from. Any profile can use either mode.

- **`cloud`**: Firefox opens a remote `url`. This is the default.
- **`local`**: the app runs in Docker on the box itself, so the screen keeps working without internet. Add the repository:

```json
{
  "profile": "signage",
  "mode": "local",
  "local": {
    "repository": "git@github.com:example/client-project.git"
  }
}
```

The app is cloned to `~/digidisplay-webroot` and started with its `dockerLinux/1startDocker.sh` script. It is only updated when you run `just update-app`. See [docs/features/local-runtime.md](docs/features/local-runtime.md).

## Secure workstations

Workstation users are normal Linux accounts without admin (sudo) rights. Create one per person:

```bash
sudo useradd -m alice
sudo passwd alice
```

Each user then logs in at the login screen, and the kiosk opens the app.

**Switching an existing signage or terminal device to a workstation: reflash and redeploy from scratch.** Settings such as automatic login are one-way; setting them to `false` does not undo them.

## Commands

| Command | What it does |
| --- | --- |
| `just init [profile] [--advanced]` | Create a local config (default profile: `signage`) |
| `just login` | Log in to DigiDisplay cloud, save the device token, then pull |
| `just pull` | Re-download this device's config. Overwrites local edits; the old file is kept in `~/digidisplay-backups/` |
| `just apply` | Make the device match the config, then (re)start the kiosk |
| `just status` | Show final settings, where each came from, and recent logs |
| `just update-app` | Local mode only: update the app from Git and restart it |
| `just launch` | Troubleshooting: run the kiosk in the foreground |
| `just cancel` | Troubleshooting: stop the kiosk and close Firefox |
| `just tailscale` | Optional: enable Tailscale remote access |

## Updating DigiDisplay itself

```bash
cd ~/digi-display
git pull
just apply
```

Your config (`~/digidisplay.json`) and backups (`~/digidisplay-backups/`) live in your home folder, outside the repository.

### Version number

`just apply` starts by printing the version it is applying, in a line across the whole terminal, so you can confirm the box has the version you expect:

```text
################### Digi-Display Version 1.1.1 ###################
```

The number is in the `VERSION` file. How it goes up is under [Project Rules for Agents](#project-rules-for-agents).

## Recovery

- **Wrong page or settings:** edit `~/digidisplay.json`, then `just apply`.
- **Start over with a fresh config:** `mkdir -p ~/digidisplay-backups && mv ~/digidisplay.json ~/digidisplay-backups/`, then `just init`.
- **Undo a pull:** copy a backup over the active file, then apply:

  ```bash
  ls ~/digidisplay-backups/
  cp ~/digidisplay-backups/digidisplay-2026_10_22_10_02_11.json ~/digidisplay.json
  just apply
  ```

- **Kiosk will not start:** `just status`, or `journalctl --user -u digidisplay.service -n 100 --no-pager`.
- **Stop the kiosk starting at login:** `systemctl --user disable --now digidisplay.service` (re-enable with `systemctl --user enable --now digidisplay.service`).
- **Remove automatic login:** `sudo rm -f /etc/plasmalogin.conf.d/digidisplay-autologin.conf /etc/sddm.conf.d/digidisplay-autologin.conf`, then reboot.
- **Screen turns off:** `just apply` sets Plasma's dim and screen-off settings to Never; check them in System Settings > Power Management.

## Documentation

Start at [docs/README.md](docs/README.md).

## Project Rules for Agents

- **Version number:** increase the number in `VERSION` as part of every fix or feature, without being asked.
  - Small fix: the last number goes up (1.1.1 to 1.1.2).
  - Bigger fix or new feature: the middle number goes up and the last restarts at 0 (1.1.2 to 1.2.0). The agent chooses which one fits and says so.
  - The first number changes only when the user asks.
  - Changes that are not committed yet share one increase.

## License

Apache License 2.0. See `LICENSE` and `NOTICE`.





## Troubleshooting

### The setup hotspot doesn't show up on a phone

Look for the box's hostname (e.g. `digi-customer-112`), not "DigiDisplay", unless `hotspot.ssid` is set. If it isn't there, run this on the box while the hotspot is on:

```bash
iw dev
```

It should say `type AP` and `channel 6`. Phones and laptops in North America don't see channels above 11. If it shows any other channel, run `just apply` to set it back to 6, then wait about 2 minutes for the hotspot to reopen.

### Trying to connect over RDP starting but failing
For the previous workaround, it should say NoNewPrivileges=no. yes means the restriction is still enabled.

Check to ensure disabled 
- If YES, means it is blocked
```shell
systemctl --user show app-org.kde.krdpserver.service -p NoNewPrivileges
```

Run these on the target Aurora computer:
TODO: This is not surviving a reboot right now
```shell


sudo mkdir -p /etc/systemd/user/app-org.kde.krdpserver.service.d

printf '[Service]\nNoNewPrivileges=false\n' |
  sudo tee /etc/systemd/user/app-org.kde.krdpserver.service.d/override.conf

systemctl --user daemon-reload
systemctl --user restart app-org.kde.krdpserver.service

systemctl --user show app-org.kde.krdpserver.service -p NoNewPrivileges

Once it reports no, try RDP again.
```