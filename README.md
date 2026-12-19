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

## System-wide ad blocker (new in 6.18)

ZeroWipe now has a real system-wide ad blocker in **Tools → System-wide ad blocker**.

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
