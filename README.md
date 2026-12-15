# ZeroWipe

ZeroWipe is an Android app that clears app caches, overwrites free storage with zeros, and has an option to unlock the bootloader on one specific phone and kernel.

This repository holds app information only. No source code is published here.

## What ZeroWipe does

- Clears app caches as far as Android allows without root, root shell, ADB or Shizuku.
- Overwrites all free storage with zeros, then deletes the fill files. The number of passes is a setting.
- Shows the cache size of each app and lets you clear one app at a time.
- Offers extra clean-up tools in Settings.

## Bootloader unlock option

ZeroWipe has an option to unlock the bootloader.

This option is made for one device and one kernel only:

- Phone: POCO X6 Pro 5G (codename duchamp, model 2311DRK48G)
- Kernel: 6.1.138-android14-11-g6ab8c9a86a33-ab14396278

The app checks the model and the exact kernel before it lets you start. On any other device or kernel the option stays off.

The option is in Settings, under "Bootloader unlock (advanced)". It is hidden behind a warning screen. You must type UNLOCK to open it.

The current test build, 4.0, makes a verified backup of the two bootloader files lk_a and lk_b. It only reads them. It does not patch or write them. Later builds add the patch and write steps.

Warning: a wrong bootloader write can stop the phone from booting. A failed write may not be repairable at home. Do not use this option unless you accept that risk.

## Downloads

Test builds are published on the releases page:
https://github.com/Tripartitus/zero-wipe-releases

Each build is attached with its file size and SHA-256.

## Support

Credit: Cabelotus.

Support the work: https://buymeacoffee.com/cabelotus
