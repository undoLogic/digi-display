# DigiDisplay: deployment plan

How a DigiDisplay box goes from a fresh flash to a terminal running at a customer site, and the product work needed to make that repeatable. This applies to every deployment; nothing here is specific to one customer.

## For review before programming

Checked against the code on 2026-12-19, and updated the same day with the author's answers to the six open questions. All five phases are built, and none are tested on a real box yet.

### Scope

| Work plan item | This to-do |
| --- | --- |
| 1. Profile from a fresh flash | Manual check only, no code expected |
| 2. Wi-Fi and setup hotspot | Phases 1 to 4 |
| 3. Updates | Vanilla Aurora, no code |
| 4. Remote access locked down | Phase 5 |
| 5 to 7. Hardware prep, label, spare | Manual work, no code |
| Later (including headless setup and the hotspot in local mode) | Not included |

### What the hotspot is for

One job: getting a box that is **already set up** onto a new Wi-Fi network, e.g. after it ships to a new location or the site's Wi-Fi password changes. It is not for first setup. Every box already has a network before `apply` ever runs, because cloning the repo needs one.

### Decisions (2026-12-19)

1. **Hotspot password:** one shipped default (`changeme`), so support always knows a password that works. It is changed per customer in their config when it matters. Never an open hotspot: a missing password means the default, and an invalid one stops `apply` with an error.
2. **Connected** means the box has a network address, by cable or Wi-Fi. An internet outage alone does not open the hotspot. A cable that gets no address (dead jack, unpowered switch) counts as unplugged.
3. **Where the hotspot runs:** only the signage and terminal profiles, only in cloud mode. On a workstation it never opens, with no override, because that is the secure profile. Local mode is parked under "Later". The `wifi` list works everywhere.
4. **Networks chosen from a phone** are saved only in NetworkManager, so they survive `pull` and `apply`.
   - If the network is already saved, that same connection gets the new password. A second connection with the same name is never created.
   - The `wifi` list in the config is for first setup only. `apply` adds a network the box does not know yet and never changes one it already has. After that, NetworkManager is in charge. See "Wi-Fi list: first setup only" below.
5. **SSH keys:** no new setting. The operator copies their public key to the box from a USB stick during local setup. The existing `remote_admin.ssh` setting is removed, because SSH is always on.
   - Every `apply` does the same three things, in this order: turns SSH password login off, closes SSH on the site network, then turns SSH on. So SSH is never open with a password, not even briefly.
   - The result on every box: SSH on, by key only, over Tailscale only.
   - These steps need admin rights. Workstation users without them still run `apply` for their own kiosk: the network, firewall and SSH steps are skipped with a warning. An administrator runs `apply` once on the box first.
   - Forgetting the key means no SSH until it is added at the box.
6. **SSH and RDP** are reachable only over Tailscale (phase 5). `apply` closes them on the site network every time, without checking Tailscale first. First setup is done at the box with a keyboard and screen, so being cut off there does not matter.
7. **Setup screen:** shown only when the kiosk starts while the hotspot is needed. It shows the hotspot name, the password and `http://10.42.0.1`. It never replaces a running page.
8. **One timing rule:** no connection for about 2 minutes, the hotspot opens. It closes every 5 minutes to scan and retry the saved networks, even if someone is using the setup page. They rejoin and try again.
9. **Setup page:** served only at `http://10.42.0.1`, which the person types in. No automatic pop-up. It lists scanned networks only.
10. **AP mode** is checked by hand before shipping (see the ship checklist). The software does not check it.
11. **Updates:** vanilla Aurora, nothing added. The customer is told that security updates only take effect when the box restarts. DigiDisplay never restarts the box or Firefox to apply an update.

### Wi-Fi list: first setup only

`apply` asks one question per network in the list: is it already saved on this box? If not, it adds it. If so, it leaves it alone and prints `"Shop WiFi" is already saved, left unchanged`. This replaces an earlier idea of marking phone-set passwords and comparing them with the config.

Why: an `apply` can never break a customer's working connection, and there is nothing to track.

Trade-offs:

- Changing a password in the config does nothing on a box that already has that network, even to fix a typo. Change it from a phone through the hotspot, in Aurora's Wi-Fi settings, or with `nmcli` (also works over Tailscale).
- Priority is set when a network is first added. Reordering the list later does not change that box.
- A replacement box starts from the config. If the customer changed the password from a phone and the config was not updated, the new box opens its hotspot and they enter the password again.
- Cloud-managed Wi-Fi passwords (under "Later") would only reach new boxes. Updating existing boxes would need its own feature.

### How it will behave

On signage and terminal boxes in cloud mode:

| Situation | Result |
| --- | --- |
| Cable or saved Wi-Fi gets an address | Kiosk opens as today, no hotspot |
| Connected, but the internet is down | No hotspot |
| Cable plugged in but gets no address | Treated as unplugged |
| No connection for about 2 minutes | Hotspot opens |
| Kiosk starts while there is no connection | It waits; once the hotspot opens, the screen shows the hotspot name, password and `http://10.42.0.1` |
| Connection drops while the kiosk is running | Hotspot opens after about 2 minutes; the setup info appears on screen after a restart |
| Hotspot open | Every 5 minutes it closes briefly, scans, and tries the saved networks |
| Correct password entered on the phone | Hotspot closes and the box connects. If the setup screen is showing, it says "Connected" and the kiosk opens |
| Wrong password entered | Nothing is saved (an already saved network keeps its old password), the hotspot reopens, and the setup page says it failed |
| Cable plugged in and gets an address while the hotspot is open | Hotspot closes. If the setup screen is showing, the kiosk opens |

On workstations and in local mode, saved networks still connect, but there is no hotspot and no setup screen. The kiosk behaves as it does today.

### New settings

| Key | Default | Rules |
| --- | --- | --- |
| `wifi` | empty list | Each entry has `ssid` and an optional `password` (8 to 63 characters; none means an open network) |
| `hotspot.ssid` | the box's hostname | 1 to 32 characters; visible to anyone nearby |
| `hotspot.password` | `changeme` | 8 to 63 characters; if set but invalid, `apply` stops with an error |

- `just status` never prints Wi-Fi or hotspot passwords. Only the kiosk's setup screen shows the hotspot password.
- The `hotspot` keys are accepted but have no effect on workstations and in local mode.
- `wifi` is for first setup only: `apply` adds missing networks and never changes saved ones. They are tried in list order, and networks added from a phone come after them.
- Removing a network from `wifi` does not make the box forget it.
- **Removed:** `remote_admin.ssh`. Unknown keys stop `apply`, so delete it from existing configs, including cloud configs and files made with `just init --advanced`.
- Older DigiDisplay versions reject unknown keys, so run `git pull` on a box before giving it a config with these settings.

### What the checks found

These change how the work must be done:

- **The default hotspot firewall allows SSH.** NetworkManager's shared zone permits SSH and blocks the setup page. The hotspot needs its own zone allowing only DHCP, DNS and the page.
- **RDP and SSH are open to the site's network by default.** Aurora's firewall zone allows SSH and every port from 1025 up, which includes RDP (3389). Phase 5 has to change the firewall, not only SSH.
- **The kiosk's network check may be fooled by the hotspot.** `nm-online` looks for any active connection, so the launcher needs its own check.
- **Aurora already downloads updates daily at about 4:00 a.m.** (`uupd.timer`), but a system update only takes effect after a restart.
- **Wi-Fi cannot be simulated in the VM.** Aurora does not include the simulated Wi-Fi driver, so phases 2 to 4 need a real box, or a USB adapter passed through to the VM.
- **No new packages are needed.** NetworkManager, dnsmasq, firewalld, `iw` and Python are already in Aurora.

### Code structure

One new background service, run as root because it controls the network and uses port 80. `apply` installs root-owned copies of its files in `/usr/local/lib/digidisplay/`, so root never runs code from a user-editable folder.

| File | Change |
| --- | --- |
| `scripts/lib/digidisplay-config` | New keys, validation, hidden passwords; `remote_admin.ssh` removed |
| `scripts/lib/digidisplay-network-setup` (new) | `apply` steps: saved networks, hotspot profile, firewall zone, service install |
| `scripts/digidisplay-network` (new, Python) | The watcher, the phone setup page and the kiosk's setup screen |
| `assets/network/` (new) | HTML and CSS for the setup page and setup screen |
| `config/firewall/` (new) | Firewall zones: hotspot, site network, Tailscale |
| `systemd/digidisplay-network.service` (new) | Runs the watcher at boot |
| `scripts/digidisplay-apply` | Calls the new steps, always turns SSH on with password login off, and always asks for sudo |
| `scripts/digidisplay-launch` | At start, waits for a connection or the hotspot; opens the setup screen if the hotspot is open, otherwise the normal URL |
| `scripts/digidisplay-status` | Shows whether the box is connected and whether the hotspot is on |

- The watcher and both pages share one program because they share the same state (last scan, hotspot on or off, last error).
- The phone page is served only on the hotspot address. The kiosk's setup screen is served only to the box itself.
- The launcher currently waits 60 seconds for a network. On boxes that can open the hotspot, it waits a little over 2 minutes, so the hotspot has time to open. If neither happens (e.g. no AP mode), Firefox opens the normal URL as today.
- Passwords are written to owner-only NetworkManager files, never passed on a command line.

### Phases

All phases are built together and tested on a real box in this order.

1. **Settings and saved Wi-Fi.** Add the keys; `apply` adds the networks from the `wifi` list that are not saved yet, with priorities.
   Check: with two networks listed, the box joins the first; with the first switched off, it joins the second after a reboot. This also works on a workstation and in local mode. Change a password in the config and run `apply` again: the saved network is unchanged and `apply` says so.
2. **Hotspot and watcher.** Open, close and retry as in the table above, with the firewall zone.
   Check: switch the router off and the hotspot appears; switch it on and the box reconnects. From a phone on the hotspot, SSH and RDP are refused. With the router on but its internet unplugged, no hotspot appears. A cable to an unpowered switch does not block the hotspot. A workstation and a local-mode box never open one. With `hotspot.password` removed, the hotspot uses the default; with a 5 character password, `apply` stops with an error.
3. **Phone setup page.** List of scanned networks, password, error message.
   Check: join the hotspot from an iPhone and an Android phone, type `http://10.42.0.1`, and set up Wi-Fi, including one wrong password. Then correct the password of an already saved network: there is still only one connection with that name, and it keeps working after `just apply`.
4. **Kiosk setup screen.** Hotspot name, password, the address `http://10.42.0.1`, then "Connected" and the kiosk.
   Check: boot with the saved Wi-Fi switched off; after about 2 minutes the screen shows the setup info. Set up from a phone, and the kiosk opens without touching the box.
5. **Remote access.** Site network: no incoming SSH or RDP, closed on every `apply`. Tailscale: SSH and RDP only, allowed before the site network is closed, so `apply` over Tailscale does not cut itself off. Today `apply` restarts the RDP server every time, which would drop an RDP session; change it to restart only when the RDP fix was not already installed. Remove `remote_admin.ssh`; `apply` always turns SSH password login off, then turns SSH on. The Tailscale access policy is set by hand in the Tailscale admin.
   Check: SSH and RDP work over Tailscale and fail from the site network; the box cannot ping the operator's devices. Running `just apply` over Tailscale keeps the session connected, over SSH and over RDP. On a fresh box, one `apply` turns SSH on and it stays on after a reboot. The installed key logs in and a password does not. A password is also refused on a box with no key. After moving the box to a new Wi-Fi network through the hotspot, Tailscale reconnects by itself. Recheck RDP after a reboot, since the README notes that its fix does not survive one. Do this with a screen and keyboard attached, in case of a lockout.

Then run the full ship checklist below on one real box.

### When this to-do is closed

- Move the Wi-Fi rules and test scenarios to `docs/features/wifi-setup.md`, and update the config, kiosk and remote admin feature files.
- Add the README sections from the draft below.
- Update `docs/overview.md`: it says "No extra daemons" and that nothing changes unless someone runs a command. The hotspot watcher is a deliberate exception.

---

## Work plan

### Needed for every deployment

1. **Profile from a fresh flash.** `init` → edit `profile`, `mode` and `url` → `apply` boots straight into the URL. With the `terminal` profile, the on-screen keyboard appears on touch. Verify on a freshly restored VM, then on the real hardware.
2. **Wi-Fi and setup hotspot.** See the README sections below.
3. **Updates.** Vanilla Aurora on the stable channel. Tell the customer that security updates only take effect when the box restarts.
4. **Remote access locked down (Tailscale).**
   - Boxes join the operator's Tailscale account, tagged (e.g. `tag:digidisplay`).
   - Access policy: only the operator can reach the tagged boxes, on SSH (22) and RDP (3389). No rule in the other direction, so boxes can't reach each other or the operator's machines.
   - Test: from one box, ping one of the operator's devices. It must fail.
   - SSH: key login only, passwords off (the key is copied from a USB stick during setup). Nothing open on the site's local network.
   - Tell the customer plainly that remote access is enabled.
5. **Hardware prep (per box).**
   - Replace the CMOS battery (usually a CR2032) on refurbished hardware.
   - BIOS: power on after power loss; check Secure Boot works with Aurora or turn it off (some vendor boot-protection features can be fussy with Linux).
   - Check the actual model and CPU on the box itself; refurbished listings are often inconsistent.
   - Run the AP-mode check on the Wi-Fi adapter (see warning below).
6. **Label on each box.** Support contact and the box's name at the top; one line on rolling back ("if it won't start, restart and pick the previous entry in the boot menu"; confirm how to reach that menu on Aurora); the hotspot address 10.42.0.1; a QR code to a help page rather than printed steps. Never a password.
7. **Spare box.** Flash and test a spare the same way, so a replacement can ship the day a box fails.

### Later

- Cloud `login` / `pull`, device tokens, and configs (including Wi-Fi passwords) stored on the server.
- Hotspot settings managed from the server.
- Hotspot in local mode. Those boxes can be offline on purpose, and the Docker app normally uses port 80, which the setup page needs.
- Automatic maintenance restart.
- SSH public keys in the config, so a box gets them without a USB stick. Useful with many boxes or headless setup.
- Hotspot right away on a box with no saved networks. Only useful together with headless setup below.
- Headless setup: flash a box with no keyboard, mouse or screen.
  - Preferred: our own image built on Aurora (e.g. BlueBuild) with the DigiDisplay repo, the hotspot service and the operator's public key supplied as an input at build time. Never a shared key in the repo.
  - Alternative: a kickstart install file.
  - Useful beyond DigiDisplay boxes, e.g. setting up a fresh laptop.
- Corporate (WPA-Enterprise) Wi-Fi.

## Hardware notes

- **Use one model per site,** so one spare covers every box there.
- **Business mini PCs work well:** 16 GB RAM, an SSD and Intel graphics are plenty for one web app in a Firefox kiosk. Tested example: HP ProDesk 400 G4 DM (i5-8500T).
- **Wi-Fi:** prefer a built-in Intel card. Confirm the card model and that the antennas are fitted on refurbished units.
- **USB dongles:** standardise on one dongle model that is proven on Aurora; test any other dongle before trusting it, including for AP mode.
- **Older hardware** (around 2015) is fine as a spare or for plain signage, but not ideal as a main terminal.

## Ship checklist (per box)

- [ ] Fresh flash, `apply` with the right profile, mode and URL
- [ ] Kiosk boots to the URL after a reboot; keyboard appears on touch (terminal profile)
- [ ] Firefox first-run screen cleared
- [ ] Saved Wi-Fi connects; hotspot appears when Wi-Fi is off; setup page works from a phone
- [ ] `iw dev` shows `type AP` on channel 6
- [ ] `iw list` shows AP mode on the Wi-Fi adapter
- [ ] Tailscale connected and tagged; **key expiry disabled** (check in the Tailscale admin console); reachable by the operator only; box can't reach other devices
- [ ] Logged in over the Tailscale address, ran `just apply`, and the session stayed connected
- [ ] SSH key-only: a password login is refused; RDP works over Tailscale
- [ ] Customer told that security updates only take effect when the box restarts
- [ ] BIOS: power on after power loss; CMOS battery replaced
- [ ] Pull the power cord and plug it back in: the box comes back to the kiosk on its own
- [ ] Label on the box

---

## README sections: Wi-Fi, setup hotspot, preparing a box and remote access

````markdown
## Wi-Fi and setup hotspot

The setup hotspot gets a box that is already set up onto a new Wi-Fi network, for example after it moves to a new location or the Wi-Fi password changes.

DigiDisplay boxes connect to the network in this order:

1. **Ethernet.** If a cable is plugged in and gets a network address, the box uses it and does not open a hotspot. A cable that gets no address (dead jack, unpowered switch) counts as unplugged.
2. **Saved Wi-Fi networks**, from the `wifi` list in `~/digidisplay.json`, tried in the order listed.
3. **Setup hotspot.** If nothing above connects, the box opens its own Wi-Fi network so you can set it up from a phone. Signage and terminal profiles in cloud mode only.

Workstations and local mode never open the hotspot. Their saved Wi-Fi networks still work.

### Configuration

All of these keys are optional except `profile`, `mode` and `url`.

```json
{
  "profile": "terminal",
  "mode": "cloud",
  "url": "https://example.com",
  "wifi": [
    { "ssid": "Shop WiFi", "password": "shop-password" },
    { "ssid": "Backup WiFi", "password": "backup-password" }
  ],
  "hotspot": {
    "ssid": "digidisplay",
    "password": "changeme"
  }
}
```

- `wifi`: networks to join, first one tried first. Only the network name and password are needed; the security type is detected automatically. Corporate (WPA-Enterprise) networks with a username are not supported yet.
- `hotspot.ssid`: defaults to the box's hostname. The name is visible to anyone nearby, so pick a hostname you're happy to show publicly.
- `hotspot.password`: every box ships with the same default hotspot password. Because this repository is public, **treat the default as public** and change it for each deployment when that matters. It must be 8 to 63 characters. The hotspot always has a password.
- The `wifi` list is for first setup only. `just apply` adds networks the box does not know yet and never changes one it already has. To change a saved password, use the setup hotspot, Aurora's Wi-Fi settings, or `nmcli`.
- A network set up from a phone is saved on the box only, not in the config file, and survives `just pull` and `just apply`. If the customer changes a password, update the config too, so a replacement box starts with the right one.
- The config file and its timestamped backups contain these passwords. Keep them owner-only (`chmod 600`).

### When the hotspot starts

- The box has had no connection for about 2 minutes, so a short router restart doesn't trigger it.
- An internet outage alone does not start it. The box only needs a network address to count as connected.
- While the hotspot is on, it closes briefly every 5 minutes to retry the saved networks, and the box reconnects by itself when one comes back.
- If the box starts without a connection, its screen shows the hotspot name, the password and the address to open.

**If the screen doesn't show the setup info, restart the box** and wait about 2 minutes. This happens when the connection dropped while the kiosk was already running.

**To force setup mode:** unplug the Ethernet cable and wait about 2 minutes. If a saved Wi-Fi network is in range, the box joins that instead.

### Setting up Wi-Fi from a phone

1. On your phone, join the hotspot shown on the box's screen.
2. Open a browser and type **http://10.42.0.1**. If the phone warns that this Wi-Fi has no internet, stay connected.
3. Pick a network, enter its password, and save.
4. The hotspot closes and your phone disconnects. If the box's screen was showing the setup info, it shows "Connected" and then loads the kiosk.

If you are disconnected before you finish, the box was retrying its saved networks. Join the hotspot again and start over. If the password was wrong, the hotspot comes back and the setup page says so.

The hotspot only gives access to this setup page. SSH and RDP are not available over it.

### ⚠️ Warning: not every Wi-Fi adapter can run a hotspot

The fallback only works if the Wi-Fi card or USB dongle supports **AP (access point) mode**. Many cheap USB dongles can connect to Wi-Fi but cannot create a hotspot. On those boxes, the hotspot fallback will never start.

Check every new box or dongle before relying on it:

```bash
iw list | grep -A 10 "Supported interface modes"
```

Look for `* AP` in the list. If it is missing, that adapter cannot run the setup hotspot. Use Ethernet, or a different adapter.

Most adapters have a single radio, so they can't scan for networks while the hotspot is on. The box scans just before starting the hotspot and shows that list on the setup page; the list refreshes each time it retries the saved networks.

## Preparing a box for a customer

1. **At the office,** with a keyboard and screen attached to the box, install Aurora and choose your own password. DigiDisplay has no default SSH password.
2. Still at the box, set up DigiDisplay and Tailscale. Set up Tailscale before working on the box remotely.
3. Copy your SSH **public** key (the `.pub` file, never the private key) from a USB stick. Adjust the path to match your stick and file name:

   ```bash
   mkdir -p ~/.ssh && chmod 700 ~/.ssh
   cat /run/media/$USER/MY-USB/id_ed25519.pub >> ~/.ssh/authorized_keys
   chmod 600 ~/.ssh/authorized_keys
   ```

4. Run `just apply`. It turns SSH on, by key only.
5. **Before shipping,** check that a password login is refused.
6. **At the customer's site,** they enter their Wi-Fi from a phone through the hotspot. The box comes back online and Tailscale reconnects by itself. Workstations and local-mode boxes have no hotspot, so use a cable or put the customer's Wi-Fi in the config before shipping.

## Updates

Security updates only take effect when the box restarts. Aurora downloads them in the background, and DigiDisplay never restarts the box or Firefox to apply them.

## Remote access

Remote access requires Tailscale, and SSH requires a key. `just apply` always turns SSH on, with password login off.

`just apply` closes SSH and RDP on the site's local network. They stay open over Tailscale, so running `just apply` over a Tailscale session does not cut it off.

**Always connect to a box through its Tailscale address, even when you are in the same room.** A connection over the local network address gets cut off the next time `just apply` runs.

### Tailscale key expiry

After a box joins Tailscale, make sure its **key expiry is disabled**, or it disconnects after about 180 days and needs a fresh login on site. Either tag the box (tagged devices have key expiry off by default) or disable key expiry for it in the Tailscale admin console.

The auth key used to join a box is different: it can expire (at most 90 days) and that's fine. It only matters at the moment the box joins.
````

## Implementation notes for the hotspot

- NetworkManager does almost everything: saved networks with priorities (`autoconnect-priority`, where a higher number wins, so the first in the list gets the highest), and the hotspot itself (`nmcli device wifi hotspot`, which uses 10.42.0.1).
- The only real new code: a small watcher service (decides when to start and stop the hotspot and when to retry) and a small branded setup page served only at `http://10.42.0.1` that lists the last scan and saves the chosen network.
- Before saving a network from the phone, look for an existing connection with the same SSID and update it.
- Written in-house rather than using an existing tool, so it matches DigiDisplay branding and the config format.
- Firewall: on the hotspot interface, allow only DHCP, DNS and the setup page. No SSH or RDP.
- If `hotspot.password` is missing, use the shipped default; never open an unprotected hotspot.