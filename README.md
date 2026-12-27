# Linux on the Lenovo Miix 300-10IBY

This page documents Linux on the Lenovo Miix 300-10IBY, a small tablet with a detachable keyboard: hardware support, installation, tested systems, known problems, and the drivers and programs written for it.

It applies to the **Miix 300-10IBY, type 80NR**: Intel Atom Z3735F (Bay Trail), 2 GB memory, 32 GB storage, 10 inch screen. The Miix 310, 320 and 510 are different machines.

## What works

Debian 12 "bookworm" with GNOME or LXQt and Debian's own 6.1 kernel, December 2026:

| Part | Works | What it needs |
|---|---|---|
| Screen, touchscreen | yes | |
| Screen brightness | yes | [a configuration change](#brightness) |
| Rotation of screen and touch, also automatic | yes | GNOME: `iio-sensor-proxy`, turns by itself while the keyboard is detached. LXQt and other X11 desktops: [miix-rotate](https://github.com/xpoback/miix-rotate) |
| Front and back camera | yes | [miix-cameras](https://github.com/xpoback/miix-cameras). It also contains drivers for Linux 6.12 (Debian 13, LMDE 7), tested only on [another tablet](#other-tablets) |
| Speakers, microphone | yes | `firmware-intel-sound` |
| Keyboard | yes | |
| Wi-Fi | yes | `firmware-realtek`, and the corrected driver from [miix-wifi](https://github.com/xpoback/miix-wifi). With the original driver, connecting can take up to two minutes, and Wi-Fi can stay offline until a restart |
| Bluetooth | seems to work, not tested in depth | `firmware-realtek` |
| Motion sensor | yes | `iio-sensor-proxy` |
| Battery level | yes, too low below about 30 %, see [below](#known-problems) | |
| Online video | yes, playback depends on the resolution, among other things | |
| Sleep and wake-up | yes, tested once for 10 seconds. The other parts were not tested after waking | Closing the lid starts it |

## Installing Debian 12

1. **Turn Secure Boot off** in the firmware settings.
2. **Use a USB stick in the port of the keyboard.** Starting from the microSD card reader failed, see [below](#the-microsd-card-reader).
3. **Take the normal 64-bit image** (amd64, "netinst") of Debian 12 and write it to the stick. Tested with version 12.15.
4. Choose GNOME or LXQt, see [GNOME or LXQt](#gnome-or-lxqt).
5. Install the packages from the table above.

### GNOME or LXQt

GNOME is recommended. Rotation and the brightness slider work there without extra programs, and it needs only about 150 MB more memory.

| | GNOME (Wayland) | LXQt (X11) |
|---|---|---|
| Rotation | built in | needs [miix-rotate](https://github.com/xpoback/miix-rotate) |
| Brightness slider | works after [the change](#brightness) | also needs `liblxqt-backlight-helper` |
| Memory used after login | 870 MB | 716 MB |

The screen is built in sideways. A start option keeps the login screen and GNOME upright while the keyboard is attached: add `video=DSI-1:panel_orientation=right_side_up` to `GRUB_CMDLINE_LINUX_DEFAULT` in `/etc/default/grub`, run `sudo update-grub` and restart.

GNOME shows an empty screen until its overview is opened. The Debian package `gnome-shell-extension-dashtodock` keeps the program bar visible. Log out and in after the installation, then switch it on with `gnome-extensions enable dash-to-dock@micxgx.gmail.com`. The extension Desktop Icons NG (`gnome-shell-extension-desktop-icons-ng`) is not recommended, because it has no touch gestures. `gsettings set org.gnome.nautilus.preferences click-policy single` makes one tap enough to open files in the file manager.

### The 32-bit start problem

The processor is 64-bit, but the tablet's firmware starts 32-bit boot files only. It looks for `EFI/boot/bootia32.efi` on the stick. Many 64-bit Linux images contain only `bootx64.efi`, and the tablet then ignores the stick.

- Debian 12's 64-bit images contain both files, and the installer picks the matching boot program (`grub-efi-ia32`).
- For other systems, copy a `bootia32.efi` to `EFI/boot/` on the stick. After the installation, the system needs the 32-bit GRUB, on Debian and Ubuntu the package `grub-efi-ia32`.
- If only the GRUB prompt appears, GRUB started but did not find its configuration. `ls` lists the partitions, `configfile (hd0,gpt2)/boot/grub/grub.cfg` starts the menu from the right one.

To check the firmware on a running Linux: `cat /sys/firmware/efi/fw_platform_size` prints `32`.

### The microSD card reader

The start menu listed the card, under a name like "Linpus lite", and then failed to load anything. The name probably comes from the firmware and is unrelated to the system on the card. The same kind of installer on a USB stick in the keyboard's port worked.

## Tested systems

The results for Debian 12 were measured on the tablet in December 2026. The other results come from earlier attempts over about five years. Exact versions were not recorded.

| System | Result |
|---|---|
| **Debian 12, GNOME or LXQt** | Works, see above |
| Windows 10 (32-bit) | Lenovo provides drivers for all parts |
| ChromeOS Flex or an earlier version of it | No cameras, no sound, short battery life. Requires a Google login |
| Fedora | The installer was very slow and failed during the installation |
| Peppermint OS (probably) | Installation required extensive manual changes to GRUB. No cameras, rotation difficult to set up, short battery life |

The recurring problems were the cameras, rotation with touch, and battery life.

## Known problems

| Problem | Solution |
|---|---|
| LXQt and other X11 desktops: after `xrandr --rotate`, taps land in the wrong place | [miix-rotate](https://github.com/xpoback/miix-rotate) |
| LXQt: panel and desktop icons ignore taps after the keyboard lost contact | miix-rotate restarts them. The keyboard is a USB device, and its contact drops out easily when the tablet is turned |
| Wi-Fi needs many attempts to connect after a start | The driver leaves the antenna, which Wi-Fi and Bluetooth share, assigned to Bluetooth. [miix-wifi](https://github.com/xpoback/miix-wifi) contains a corrected driver |
| Wi-Fi stays offline, the log repeats `Association request to the driver failed` | The driver does not report a lost connection, and the kernel refuses every new one. Corrected in miix-wifi. With the original driver, restart the tablet |
| Wi-Fi drops when it changes to another access point | The driver erases the settings of the new connection before it uses them. Corrected in miix-wifi |
| Other devices cannot find the tablet although Wi-Fi is connected | Turn Wi-Fi off and on. miix-wifi does it by itself |
| LXQt installs ConnMan, and NetworkManager beside it also controls Wi-Fi | Use one of them: `sudo systemctl disable --now connman connman-wait-online` |
| The brightness slider has no effect | [Load the brightness control earlier](#brightness) |
| The battery level falls quickly below about 30 % and shows 0 % too early | The estimate of the battery chip is too low in this range. In normal use, the tablet ran about 2 hours longer after it reached 0 %. An automatic shutdown at 2 % therefore comes early |
| Short battery life | With Debian 12 and `tlp`, about 7 hours with light use |

### Brightness

The kernel log shows `Failed to get the SoC PWM chip`, and `/sys/class/backlight` has only `acpi_video0`, which does nothing. The graphics driver looks for the brightness control once, before Debian has loaded the driver for it. These commands put that driver into the boot image and load it first:

```bash
echo "softdep i915 pre: pwm-lpss-platform" | sudo tee /etc/modprobe.d/miix-backlight.conf
```

```bash
printf '%s\n' '#!/bin/sh' '[ "$1" = prereqs ] && exit 0' '. /usr/share/initramfs-tools/hook-functions' 'manual_add_modules pwm-lpss pwm-lpss-platform' | sudo tee /etc/initramfs-tools/hooks/miix-backlight
```

```bash
sudo chmod 755 /etc/initramfs-tools/hooks/miix-backlight && sudo update-initramfs -u
```

The last command takes about two minutes. After a restart, `/sys/class/backlight/intel_backlight` exists and `echo 60 | sudo tee /sys/class/backlight/intel_backlight/brightness` changes the light. GNOME's own brightness slider then works. In LXQt, the Backlight slider also needs the package `liblxqt-backlight-helper`. Use the slider in LXQt's Brightness window. The Backlight widget for the panel is not usable by touch: its popup stays open and blocks all taps on the screen. The Brightness slider next to it only makes the picture darker or paler and saves no power. If the screen stays black, add `modprobe.blacklist=pwm_lpss_platform` to the `linux` line in the start menu.

## How the cameras were found

The cameras of these tablets are commonly reported as not working on Linux. The camera processor, PCI device `8086:0f38`, is missing from `lspci`, so no driver is loaded for it.

The processor is present. The firmware places it inside the graphics device, where only the Windows driver looks for it. Its settings can be reached through a side channel of the chip, and its memory through the address in the firmware tables. With a small helper module, Linux's own `atomisp` driver runs on it. The Linux kernel has no driver for the sensor of the front camera, so a new one was written.

All details: [how the drivers work](https://github.com/xpoback/miix-cameras/blob/main/docs/how-it-works.md) and [hardware facts](https://github.com/xpoback/miix-cameras/blob/main/docs/hardware.md).

## Other tablets

The Saphir WinPad 10.1 FHD (Atom Z3735F) has the same hidden camera processor, the same two camera sensors and the same Wi-Fi chip. According to its owner, both cameras work there with miix-cameras, on Debian 12 with Linux 6.1 and on LMDE 7 with Linux 6.12, also after 4 minutes of sleep ([report](https://github.com/xpoback/miix-cameras/issues/1)). The Wi-Fi corrections were tested on it as well, with the driver ported to Linux 6.12. miix-wifi itself contains the driver for Linux 6.1 only.

## Feedback

Test reports are welcome as issues in this repository, especially about other Linux versions, longer sleep, Bluetooth, and further Bay Trail tablets with the same hidden camera processor.

This guide is free for any use, under [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
