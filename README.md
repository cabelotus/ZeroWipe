# ZeroWipe

ZeroWipe is an Android app that clears app caches, overwrites free storage with zeros, and gives you careful tools to clean up and control your phone.

This repository holds app information. The source code is open under AGPL-3.0 at https://github.com/cabelotus/ZeroWipe-source.

Credit: Cabelotus.

## What ZeroWipe does

- Clears app caches as far as Android allows without root, root shell, ADB or Shizuku.
- Overwrites all free storage with zeros, then deletes the fill files. The number of passes is a setting.
- Shows the cache size of each app and lets you clear one app at a time.
- Offers extra clean-up tools in Settings, including app controls, a reversible debloater, TRIM, an app freezer, per-app internet block, Private DNS presets, APK backup and a Wi-Fi device scan.
- Scans apps and links for phishing and scam sites with free threat lists.

## System-wide ad blocker (6.18)

ZeroWipe has a real system-wide ad blocker in **Tools → System-wide ad blocker**.

- One clear on/off switch, a status line, and a count of requests blocked today.
- Works with normal permissions. Without root it uses Android's local VPN feature to run a small DNS filter on the phone for every app. It does not send your DNS traffic to any third-party server and does not break Wi-Fi or mobile data. If Private DNS is set to a custom hostname, set it to Automatic while the VPN is on; a custom Private DNS server can bypass the VPN filter.
- When ZeroWipe has active root or temporary root, it can use the stronger hosts file route: it backs up the original hosts file first, uses a filtered hosts file for the system, and restores the original file when you turn the blocker off. It also saves and restores your Private DNS setting while the route is on.
- Free blocklists that update inside the app, with no account, no key and no payment:
  - Xiaomi / HyperOS / MIUI ads and tracking domains
  - Google ad domains
  - A general ad and tracker list
- An allowlist lets you unblock any domain that breaks an app or site.
- Turning the blocker off, revoking it, or closing the app restores normal behaviour cleanly.

### What the ad blocker can and cannot block

The ad blocker works by blocking ad and tracker domains. That removes most ads in browsers, many ads in apps, and Xiaomi / HyperOS / MIUI system ads.

**It cannot block YouTube ads or Spotify ads.** YouTube and Spotify serve their ads from the same servers as their content, so DNS blocking usually cannot remove those ads without breaking the app. ZeroWipe does not claim to block YouTube or Spotify ads.

## Locked root safety update (new in 6.19)

ZeroWipe 6.19 makes the Locked root (experimental) page safer. **All partition writes stay on hold in 6.19.** Nothing is written to the phone by this update.

- The battery check now needs **both** at least 50% charge **and** a connected charger. ZeroWipe reads the battery and device state again right before every write, not only when the page opens.
- Every write action needs a typed phrase and a ticked warning box. Stage 1 and Restore need `WRITE LK`. Stage 2 needs `WRITE INIT_BOOT`. The confirm button stays off until both are done.
- ZeroWipe saves a pending write record before a write. A new read-only **Check LK state** button reports **pending**, **done** or **unknown** in plain words.
- **Check Stage 2 root** now needs a new boot ID since the Stage 2 write. It reads the full active `lk` and `init_boot` again and fails clearly if either does not match the written image.
- Stage 2 checks the stock `init_boot` with Magisk, checks the new image hash, checks the partition size, and clears its temporary patch folder before each patch. The Stage 2 button compares the saved baseline with a fresh read.
- The bundled, unmodified Magisk v31.1 app is now included in the public source tree with its licence and source offer.
- Copying to the other slot stays out of scope and is marked deferred.

## Temporary root and phone support

ZeroWipe has a temporary-root screen for supported phones only. It never shows fake support and never runs a root profile that does not match the phone.

- **POCO X6 Pro 5G** is supported with its exact listed kernel only.
- **OnePlus Nord CE 3 Lite 5G (CPH2465)** is recognised by name, but **temporary root is not available on this phone**. There is no real temporary boot or temporary root path for it. ZeroWipe shows no root button for it.
- On CPH2465 the app shows the routes that do work: wireless ADB pairing, Shizuku started with wireless debugging, and an official bootloader unlock (which wipes all data) with a patched boot image made from the exact OxygenOS build for permanent root.

A wrong root or bootloader operation can lose data or stop the phone from booting. ZeroWipe does not unlock the bootloader and does not write boot or bootloader images automatically.

## Download

See the Releases or the latest build link shared in the project chat.

## Support

Credit: Cabelotus.

Support the work: https://buymeacoffee.com/cabelotus

## Licence

ZeroWipe is free software under the GNU Affero General Public License, version 3 or later (AGPL-3.0-or-later). Source code and third-party credits are in https://github.com/cabelotus/ZeroWipe-source.
