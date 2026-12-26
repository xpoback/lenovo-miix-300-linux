# Linux on the Lenovo Miix 300-10IBY

Everything I know about running Linux on this small tablet with a detachable keyboard: what works, what does not, what I tried, and the drivers and programs that fill the holes. I came back to it about once a year. In December 2026 it finally works, cameras included.

This page is for the **Miix 300-10IBY, type 80NR**: Intel Atom Z3735F (Bay Trail), 2 GB memory, 32 GB storage, 10 inch screen. The Miix 310, 320 and 510 are different machines.

## What works

Debian 12 "bookworm" with GNOME or LXQt and Debian's own 6.1 kernel, December 2026:

| Part | Works | What it needs |
|---|---|---|
| Screen, touchscreen | yes | |
| Screen brightness | yes | [a small fix](#brightness) |
| Rotation of screen and touch, also automatic | yes | GNOME: `iio-sensor-proxy`, turns by itself while the keyboard is detached. LXQt and other X11 desktops: [miix-rotate](https://github.com/xpoback/miix-rotate) |
| Front and back camera | yes | [miix-cameras](https://github.com/xpoback/miix-cameras) |
| Speakers, microphone | yes | `firmware-intel-sound` |
| Keyboard | yes | |
| Wi-Fi | yes, connecting can take a minute or two | `firmware-realtek`, [miix-wifi](https://github.com/xpoback/miix-wifi) for unattended use |
| Bluetooth | seems to work, not tested in depth | `firmware-realtek` |
| Motion sensor | yes | `iio-sensor-proxy` |
| Battery level | yes | |
| Sleep and wake-up | not tested | |

It stays a slow machine. Terminal, files, a light website and the cameras are fine. Heavy websites and online video are too much for it.

## Installing Debian 12

1. **Turn Secure Boot off** in the firmware settings.
2. **Use a USB stick in the port of the keyboard.** Starting from the microSD card reader did not work for me, see below.
3. **Take the normal 64-bit image** (amd64, "netinst") of Debian 12 and write it to the stick. Version 12.15 is the one running here.
4. Choose GNOME or LXQt, see [GNOME or LXQt](#gnome-or-lxqt).
5. Install the packages from the table above.

### GNOME or LXQt

Take GNOME. Rotation and the brightness slider work there without extra programs, and it needs only about 150 MB more memory.

| | GNOME (Wayland) | LXQt (X11) |
|---|---|---|
| Rotation | built in | needs [miix-rotate](https://github.com/xpoback/miix-rotate) |
| Brightness slider | works with [the fix](#brightness) | also needs `liblxqt-backlight-helper` |
| Memory used after login | 870 MB | 716 MB |

The screen is built in sideways. For a login screen and a GNOME desktop that stand upright with the keyboard attached, I use a start option: add `video=DSI-1:panel_orientation=right_side_up` to `GRUB_CMDLINE_LINUX_DEFAULT` in `/etc/default/grub`, run `sudo update-grub` and restart.

GNOME shows an empty screen until you open its overview. Two extensions from Debian change that: `gnome-shell-extension-dashtodock` keeps the program bar visible, `gnome-shell-extension-desktop-icons-ng` shows the files of the `Desktop` folder on the desktop. The second one is made for a mouse and has no press and hold. `gsettings set org.gnome.nautilus.preferences click-policy single` makes one tap enough to open something. Log out and in after the installation, then switch them on with `gnome-extensions enable dash-to-dock@micxgx.gmail.com` and `gnome-extensions enable ding@rastersoft.com`.

### The 32-bit start problem

The processor is 64-bit, but the tablet's firmware starts 32-bit boot files only. It looks for `EFI/boot/bootia32.efi` on the stick. Many 64-bit Linux images contain only `bootx64.efi`, and the tablet then ignores the stick.

- Debian 12's 64-bit images contain both files, and the installer picks the matching boot program (`grub-efi-ia32`).
- For other systems, copy a `bootia32.efi` to `EFI/boot/` on the stick. After the installation, the system needs the 32-bit GRUB, on Debian and Ubuntu the package `grub-efi-ia32`.
- If only the GRUB prompt appears, GRUB started but did not find its configuration. `ls` lists the partitions, `configfile (hd0,gpt2)/boot/grub/grub.cfg` starts the menu from the right one.

To check the firmware on a running Linux: `cat /sys/firmware/efi/fw_platform_size` prints `32`.

### The microSD card reader

The start menu listed the card, under a name like "Linpus lite", and then failed to load anything. As far as I know, that name comes from the firmware and says nothing about the system on the card. The same kind of installer on a USB stick in the keyboard's port worked.

## Which systems I tried

The Debian 12 part is measured on the tablet. The rest is from memory, over about five years, so versions are missing.

| System | Result |
|---|---|
| **Debian 12, GNOME or LXQt** | Works, see above. This is what I use |
| Windows 10 (32-bit) | Lenovo has drivers for everything, but the tablet is slow with it |
| ChromeOS Flex or an earlier version of it | Easy to install, ran well. No cameras, no sound, battery empty quickly, online video too slow. It wants a Google login, and typing a long password every time is no fun |
| Fedora | The installer was extremely slow at every step and failed in the middle of the installation. I did not try again |
| Peppermint OS (probably) | Installed after a lot of manual work on GRUB. No cameras, rotation was a hassle, battery empty quickly |

The same three things made me give up each time: cameras, rotation with touch, and the battery.

## Known problems

| Problem | What helps |
|---|---|
| LXQt and other X11 desktops: after `xrandr --rotate`, taps land in the wrong place | [miix-rotate](https://github.com/xpoback/miix-rotate) |
| LXQt: panel and desktop icons ignore taps after the keyboard lost contact | miix-rotate restarts them. The keyboard is a USB device, and its contact drops out easily when the tablet is turned |
| Wi-Fi needs many attempts to connect after a start | Wait a minute or two. [miix-wifi](https://github.com/xpoback/miix-wifi) keeps trying. The cause is unknown |
| Other devices cannot find the tablet although Wi-Fi is connected | Turn Wi-Fi off and on. miix-wifi does it by itself |
| LXQt installs ConnMan, and NetworkManager beside it also controls Wi-Fi | Use one of them: `sudo systemctl disable --now connman connman-wait-online` |
| The brightness slider has no effect | [Load the brightness control earlier](#brightness) |
| Battery empty quickly | With Debian 12 and `tlp`, it lasts about 7 hours with light use |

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

The last command takes about two minutes. After a restart, `/sys/class/backlight/intel_backlight` exists and `echo 60 | sudo tee /sys/class/backlight/intel_backlight/brightness` changes the light. GNOME's own brightness slider then works. In LXQt, the Backlight slider also needs the package `liblxqt-backlight-helper`. Use the slider in LXQt's Brightness window. The Backlight widget for the panel is not usable by touch: its popup stayed open here and blocked all taps on the screen. The Brightness slider next to it only makes the picture darker or paler and saves no power. If the screen stays black, add `modprobe.blacklist=pwm_lpss_platform` to the `linux` line in the start menu.

## How the cameras were found

The usual answer for these tablets is that the cameras do not work. The camera processor, PCI device `8086:0f38`, is missing from `lspci`, so Linux has nothing to load a driver for.

It is there. The firmware puts it inside the graphics device, where only the Windows driver looks for it. Its settings can be reached through a side channel of the chip, and its memory through the address in the firmware tables. With a small helper module, Linux's own `atomisp` driver runs on it. I found no Linux driver for the front camera's sensor, so it got a new one.

All details: [how the drivers work](https://github.com/xpoback/miix-cameras/blob/main/docs/how-it-works.md) and [hardware facts](https://github.com/xpoback/miix-cameras/blob/main/docs/hardware.md).

## Do you have this tablet?

Tell me what works for you, on which system. Open an issue on this page. Most wanted: other Linux versions, sleep and wake-up, Bluetooth, and other Bay Trail tablets with the same hidden camera processor.

This guide is free for any use, under [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
