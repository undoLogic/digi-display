# DigiDisplay: deployment plan

How a DigiDisplay box goes from a fresh flash to a terminal running at a customer site, and the product work needed to make that repeatable. This applies to every deployment; nothing here is specific to one customer.

## For review before programming

Claude's proposal, checked against the code on 2026-12-19. Nothing is built yet. The author's plan is unchanged below, starting at "Work plan".

**To approve:** fill in the **Answer** lines, and correct anything wrong under "How it will behave". "OK" accepts the recommendation.

### Scope

| Work plan item | This to-do |
| --- | --- |
| 1. Profile from a fresh flash | Manual check only, no code expected |
| 2. Wi-Fi and setup hotspot | Phases 1 to 4 |
| 3. Weekly maintenance window | Phase 5 |
| 4. Remote access locked down | Phase 6 |
| 5 to 7. Hardware prep, label, spare | Manual work, no code |
| Later | Not included |

### Open questions

**1. Hotspot password: same on every box, or different per box?**
The plan ships one public default. Anyone within Wi-Fi range who knows it could join while a box is offline and move that box to their own network.
Recommendation: when `hotspot.password` is not set, `apply` creates a random password for that box, and the screen shows it with the hotspot name. Nobody has to look it up, and there is no public default.
**Answer:**

**2. What counts as "connected"?**
Recommendation: the box has a network address, by cable or Wi-Fi. An internet outage alone does not open the hotspot, because changing Wi-Fi would not fix it. A cable that gets no address is treated as unplugged. This differs slightly from the plan, where any plugged-in cable blocks the hotspot.
**Answer:**

**3. If Wi-Fi drops while the kiosk is already running, should the setup screen replace the page?**
Recommendation: yes for signage and terminal, once the hotspot opens (after about 2 minutes). No for workstation, because someone could lose unsaved work; there the setup screen appears only when the kiosk starts.
**Answer:**

**4. Should the hotspot run in local mode?**
A local-mode box can be offline on purpose, so it would show a hotspot forever. Its Docker app also normally uses port 80, which the setup page needs.
Recommendation: no hotspot in local mode for now. The `wifi` list still works there.
**Answer:**

**5. Where is a network chosen from a phone saved?**
Recommendation: only in NetworkManager, not in `~/digidisplay.json`. It then survives `just pull` and `just apply`. Networks in the `wifi` list are tried first. If the same network is in both, the next `apply` puts back the password from the config.
**Answer:**

**6. How does the operator's SSH key get onto a box?**
Passwords can only be turned off once a key is installed, or the operator is locked out.
Recommendation: a new `remote_admin.ssh_key` setting holding the operator's public key. Without it, `apply` leaves SSH password login on and prints a warning.
**Answer:**

### How it will behave

| Situation | Result |
| --- | --- |
| Cable or saved Wi-Fi connects | Kiosk opens as today, no hotspot |
| No saved networks and no cable | Hotspot opens right away |
| Saved networks do not connect | Hotspot opens after about 2 minutes |
| Hotspot open, nobody using the setup page | Every 5 minutes it closes briefly, scans, and tries the saved networks |
| Someone used the setup page in the last 10 minutes | The retry waits, so they are not cut off while typing |
| Correct password entered on the phone | Hotspot closes, screen shows "Connected", kiosk opens |
| Wrong password entered | That network is not saved, the hotspot reopens, and the setup page and screen say it failed |
| Cable plugged in while the hotspot is open | Hotspot closes, kiosk opens |
| Wi-Fi adapter has no AP mode | No hotspot; the screen says to use a cable, and `apply` and `status` show a warning |

A box prepared on the office Wi-Fi remembers that network, so at the customer's site it takes the 2 minute path, not "right away".

### New settings

| Key | Default | Rules |
| --- | --- | --- |
| `wifi` | empty list | Each entry has `ssid` and an optional `password` (8 to 63 characters; none means an open network) |
| `hotspot.ssid` | the box's hostname | 1 to 32 characters |
| `hotspot.password` | see question 1 | 8 to 63 characters; never an open hotspot |
| `maintenance_restart` | `"Sun 03:00"` | Day and time in the box's time zone; `""` turns it off |
| `remote_admin.ssh_key` | not set | See question 6 |

- `just status` never prints Wi-Fi or hotspot passwords.
- Removing a network from `wifi` does not make the box forget it.
- Older DigiDisplay versions reject unknown keys, so run `git pull` on a box before giving it a config with these settings.

### What the checks found

These change how the work must be done:

- **The default hotspot firewall allows SSH.** NetworkManager's shared zone permits SSH and blocks the setup page. The hotspot needs its own zone allowing only DHCP, DNS and the page.
- **RDP and SSH are open to the site's network by default.** Aurora's firewall zone allows SSH and every port from 1025 up, which includes RDP (3389). Phase 6 has to change the firewall, not only SSH.
- **The kiosk's network check may be fooled by the hotspot.** `nm-online` looks for any active connection, so the launcher needs its own check.
- **Aurora already updates daily at about 4:00 a.m.** (`uupd.timer`). A Sunday 3:00 a.m. restart applies whatever was staged up to Saturday morning. No change to the updater is needed.
- **Wi-Fi cannot be simulated in the VM.** Aurora does not include the simulated Wi-Fi driver, so phases 2 to 4 need a real box, or a USB adapter passed through to the VM.
- **No new packages are needed.** NetworkManager, dnsmasq, firewalld, `iw` and Python are already in Aurora.

### Code structure

One new background service, run as root because it controls the network and uses port 80. `apply` installs root-owned copies of its files in `/usr/local/lib/digidisplay/`, so root never runs code from a user-editable folder.

| File | Change |
| --- | --- |
| `scripts/lib/digidisplay-config` | New keys, validation, hidden passwords |
| `scripts/lib/digidisplay-network-setup` (new) | `apply` steps: saved networks, hotspot profile, firewall zone, service install |
| `scripts/digidisplay-network` (new, Python) | The watcher, the phone setup page and the kiosk's status screen |
| `assets/network/` (new) | HTML and CSS for the setup page and status screen |
| `systemd/digidisplay-network.service` (new) | Runs the watcher at boot |
| `scripts/digidisplay-apply` | Calls the new steps and asks for sudo when they are needed |
| `scripts/digidisplay-launch` | Opens the status screen when offline, then the normal URL |
| `scripts/digidisplay-status` | Shows connection, hotspot state and AP support |

- The watcher and both pages share one program because they share the same state (last scan, hotspot on or off, last error).
- The phone page is served only on the hotspot address. The kiosk's status screen is served only to the box itself.
- Passwords are written to owner-only NetworkManager files, never passed on a command line.

### Phases

Each phase ends with a manual check before the next one starts.

1. **Settings and saved Wi-Fi.** Add the keys; `apply` saves the `wifi` list with priorities.
   Check: with two networks listed, the box joins the first; with the first switched off, it joins the second after a reboot.
2. **Hotspot and watcher.** Open, close and retry as in the table above, with the firewall zone.
   Check: switch the router off and the hotspot appears; switch it on and the box reconnects. From a phone on the hotspot, SSH and RDP are refused.
3. **Phone setup page.** List of networks, hidden or unlisted network option, password, error message, automatic pop-up.
   Check: set up Wi-Fi from an iPhone and an Android phone, including one wrong password.
4. **Kiosk screen.** Hotspot name, password (see question 1), the address `http://10.42.0.1`, then "Connected" and the kiosk.
   Check: boot offline, set up from a phone, and the kiosk opens without touching the box.
5. **Maintenance restart.** A timer from `maintenance_restart`. A box that was off at that time does not restart when it is next switched on.
   Check: set a time a few minutes ahead; the box restarts and returns to the kiosk.
6. **Remote access.** Site network: no incoming SSH or RDP. Tailscale: SSH and RDP only. SSH by key only. The Tailscale access policy is set by hand in the Tailscale admin.
   Check: SSH and RDP work over Tailscale and fail from the site network; the box cannot ping the operator's devices. Recheck RDP after a reboot, since the README notes that its fix does not survive one. Do this with a screen and keyboard attached, in case of a lockout.

Then run the full ship checklist below on one real box.

### When this to-do is closed

- Move the Wi-Fi rules and test scenarios to `docs/features/wifi-setup.md`, and update the config, kiosk and remote admin feature files.
- Add the README section from the draft below, corrected to match the answers above.
- Update `docs/overview.md`: it says "No extra daemons" and that nothing changes unless someone runs a command. The watcher and the weekly restart are deliberate exceptions.

---

## Work plan

### Needed for every deployment

1. **Profile from a fresh flash.** `init` → edit `profile`, `mode` and `url` → `apply` boots straight into the URL. With the `terminal` profile, the on-screen keyboard appears on touch. Verify on a freshly restored VM, then on the real hardware.
2. **Wi-Fi and setup hotspot.** See the README section below.
3. **Weekly maintenance window.** Aurora stages updates but only applies them on reboot, and never reboots by itself. Add a config setting for a weekly maintenance restart, default Sunday around 3 a.m., changeable per deployment. Use Aurora's stable update channel. (Check the exact update timer name on a VM before coding it.)
4. **Remote access locked down (Tailscale).**
   - Boxes join the operator's Tailscale account, tagged (e.g. `tag:digidisplay`).
   - Access policy: only the operator can reach the tagged boxes, on SSH (22) and RDP (3389). No rule in the other direction, so boxes can't reach each other or the operator's machines.
   - Test: from one box, ping one of the operator's devices. It must fail.
   - SSH: key login only, passwords off. Nothing open on the site's local network.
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
- [ ] `iw list` shows AP mode on the Wi-Fi adapter
- [ ] Tailscale connected, tagged, reachable by the operator only; box can't reach other devices
- [ ] SSH key-only; RDP works over Tailscale
- [ ] Maintenance restart scheduled
- [ ] BIOS: power on after power loss; CMOS battery replaced
- [ ] Pull the power cord and plug it back in: the box comes back to the kiosk on its own
- [ ] Label on the box

---

## README section: Wi-Fi and setup hotspot

````markdown
## Wi-Fi and setup hotspot

DigiDisplay boxes connect to the network in this order:

1. **Ethernet.** If a cable is plugged in, the box uses it and never opens a hotspot.
2. **Saved Wi-Fi networks**, from the `wifi` list in `~/digidisplay.json`, tried in the order listed.
3. **Setup hotspot.** If nothing above connects, the box opens its own Wi-Fi network so you can set it up from a phone.

### Configuration

Both keys are optional.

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
- `hotspot.ssid`: defaults to the box's hostname.
- `hotspot.password`: every box ships with the same default hotspot password. Because this repository is public, **treat the default as public** and change it for each deployment when that matters.
- `just digidisplay-apply` saves each Wi-Fi network into NetworkManager. After that, the box remembers them even if the config file changes.
- The config file and its timestamped backups contain these passwords. Keep them owner-only (`chmod 600`).

### When the hotspot starts

- **No saved networks and no cable:** right away (a fresh box).
- **Saved networks that don't connect:** after about 2 minutes, so a short router restart doesn't trigger it.
- While the hotspot is on, the box retries the saved networks every few minutes and reconnects by itself when one comes back.
- The box's screen shows which Wi-Fi to join while the hotspot is on.

### Setting up Wi-Fi from a phone

1. On your phone, join the box's hotspot.
2. A setup page should open on its own. If it doesn't, open a browser and go to **http://10.42.0.1**.
3. Pick a network, enter its password, and save.
4. The hotspot closes and your phone disconnects. Check the box's screen: it shows "Connected" and then loads the kiosk.

The hotspot only gives access to this setup page. SSH and RDP are not available over it.

### ⚠️ Warning: not every Wi-Fi adapter can run a hotspot

The fallback only works if the Wi-Fi card or USB dongle supports **AP (access point) mode**. Many cheap USB dongles can connect to Wi-Fi but cannot create a hotspot. On those boxes, the hotspot fallback will never start.

Check every new box or dongle before relying on it:

```bash
iw list | grep -A 10 "Supported interface modes"
```

Look for `* AP` in the list. If it is missing, that adapter cannot run the setup hotspot. Use Ethernet, or a different adapter.

Most adapters have a single radio, so they can't scan for networks while the hotspot is on. The box scans just before starting the hotspot and shows that list on the setup page; the list refreshes each time it retries the saved networks.
````

## Implementation notes for the hotspot

- NetworkManager does almost everything: saved networks with priorities (`autoconnect-priority` from list order), and the hotspot itself (`nmcli device wifi hotspot`, which uses 10.42.0.1).
- The only real new code: a small watcher service (decides when to start and stop the hotspot and when to retry) and a small branded setup page served on 10.42.0.1 that answers every address (captive-portal style), lists the last scan, and saves the chosen network.
- Written in-house rather than using an existing tool, so it matches DigiDisplay branding and the config format.
- Firewall: on the hotspot interface, allow only DHCP, DNS and the setup page. No SSH or RDP.
- If `hotspot.password` is missing, use the shipped default; never open an unprotected hotspot.