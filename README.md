# HP-LaserJet-P1007-Linux-Arch-Omarchy-Setup-Backup

# HP LaserJet P1007 — Linux (Arch / Omarchy) Setup Backup

Personal recovery notes for getting the HP LaserJet P1007 printing on Arch-based Linux (Omarchy). This printer is a "GDI"/host-based printer — it does **not** work with the regular HP driver (HPLIP) and needs its firmware sent to it by the OS every time it's plugged in or powered on. The correct driver for this is **foo2zjs** (specifically the `foo2xqx` component inside it).

> ⚠️ Important: **Do not have `hplip` installed at the same time as `foo2zjs`.** They conflict — both try to talk to the printer and it breaks.

---

## Step 1: Remove HPLIP if installed

```bash
sudo pacman -R hplip
```

(Skip this if you never installed it.)

## Step 2: Install foo2zjs

The original upstream site (rkkda.com) is no longer reliably available, so install from the AUR instead:

```bash
yay -S foo2zjs-nightly
```

If that package name has changed or isn't found, search first:

```bash
yay -Ss foo2zjs
```

## Step 3: Install CUPS and related packages (if not already installed)

```bash
sudo pacman -S cups cups-filters foomatic-db-engine
```

Do **not** install the plain `foomatic-db` package — it can conflict with/replace `foo2zjs`.

## Step 4: Enable and start CUPS

```bash
sudo systemctl enable --now cups.service
```

## Step 5: Add yourself to the `lp` group (lets your user account print without sudo)

```bash
sudo usermod -aG lp $USER
```

Log out and back in (or reboot) for this to take effect.

## Step 6: Connect the printer and add it in CUPS

1. Plug in the printer via USB and power it on.
2. Open a browser and go to: `http://localhost:631`
3. Click **Administration** → **Add Printer**
4. Log in with your Linux username/password when prompted
5. Select the detected **HP LaserJet P1007** (should show as a USB device)
6. When asked for a driver/PPD, look for: **HP LaserJet P1005 Foomatic/foo2xqx (recommended)** — the P1007 uses the same driver family as the P1005/P1006
7. Finish the wizard, then print a test page from that same CUPS page to confirm it works

## Step 7: Confirm it's using the right driver

In the CUPS web page (`http://localhost:631`) → **Printers** → click your printer, and check:

- **Printer Driver:** should say something like `Foomatic/foo2xqx`
- **Device URI:** should say `usb://HP/LaserJet P1007` (plain `usb://`, not `usbhp://` — if you see `usbhp`, HPLIP leftovers are interfering; fully remove HPLIP and reboot)

---

## Troubleshooting

**Printer shows as connected but nothing prints**
The firmware may not have been sent. This printer needs firmware pushed to it every time it's powered on. foo2zjs's CUPS backend normally handles this automatically once installed correctly — if not, check `/usr/share/foo2zjs/firmware/` (or `/usr/share/foo2xqx/firmware/`) for a `.dl` file matching your model and confirm CUPS is using the foo2xqx backend, not a generic one.

**Device shows as `usbhp://...` instead of `usb://...`**
Leftover HPLIP driver is interfering. Fully remove it and reboot:
```bash
sudo pacman -R hplip hplip-plugin 2>/dev/null
sudo reboot
```
Then re-add the printer in CUPS.

**AUR package `foo2zjs` not found / outdated**
Upstream (rkkda.com) is no longer maintained. Use the community-recovered version:
```bash
yay -S foo2zjs-nightly
```
Or build manually from the Debian mirror:
```bash
git clone https://salsa.debian.org/printing-team/foo2zjs.git
cd foo2zjs
make
sudo make install
```

---

## Notes

- This same driver family (`foo2xqx`) also covers the P1005, P1006, and P1008 — so this guide applies to those models too if you ever replace this printer with a similar one.
- If printing later stops working after a system update, check first whether `hplip` got reinstalled as a dependency of something else — that's the most common cause of this driver breaking.

---

## License

Personal backup notes — MIT, use freely.
