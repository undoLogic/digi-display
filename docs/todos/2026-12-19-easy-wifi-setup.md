# DigiDisplay: deployment plan

How a DigiDisplay box goes from a fresh flash to a terminal running at a customer site, and the product work needed to make that repeatable. This applies to every deployment; nothing here is specific to one customer.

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