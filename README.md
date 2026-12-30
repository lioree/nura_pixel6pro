# nura_pixel6pro — Google Pixel 6 Pro on Nura / postmarketOS

Working device package for the **Google Pixel 6 Pro** running
[Nura](https://nura.eco) (postmarketOS, rebranded September 2026), built and
flashed with `pmbootstrap` 3.13.1 in Docker (Alpine 3.25 base).

Repository layout:

- `README.md` — this file (provenance, fixes, flashing notes, license)
- `device-google-raven/` — the fixed pmbootstrap device package, ready to be
  dropped into `device/testing/` of a pmaports checkout
- `LICENSE` — MIT

## Branch provenance

| What | Where |
|---|---|
| Base tree | `nura/pmaports` **main** (channel `systemd-edge`) |
| Fixes source | `lioree/pmaports` branch **`raven-current-edge`** |
| Kernel-side commit | `807e18f2` — *linux-postmarketos-gs101: add Raven touchscreen support* (NOT needed anymore, see below) |
| Device-side commits | `e97f623c` — *device-google-raven: add Phosh and USB recovery support* (applied) |

The kernel package used is `linux-postmarketos-gs101` at **7.3_rc6**
(tree `soc/tensor-exynos/linux`), which supports the Raven touchscreen
natively — the old out-of-tree `sec_ts_raven_spi` driver patch from `807e18f2`
is obsolete and was **not** applied.

## What was fixed

### 1. Touchscreen dead on boot (root-caused + permanent workaround)

The in-tree `s6sy761` driver enables runtime PM at the end of probe but never
calls `pm_runtime_get_sync()` on its SPI transfer path. The chip can drop into
`APP_SLEEP`, and the one-shot `SENSE_ON` command (sent only on the *first*
open of the input device) is then delivered to a sleeping controller — the
touchscreen appears completely dead and never raises an IRQ again.

Fix applied here (no kernel rebuild needed):

- **`90-s6sy761.rules`** — udev rule pinning `power/control=on` on the
  `s6sy761` SPI device at boot, so the chip never runtime-suspends and the
  first `SENSE_ON` is received. Verified working across a clean reboot:
  `power/control=on`, `runtime_status=active`, IRQs fire on touch.

A proper kernel-side fix (adding `pm_runtime_get/put` around the SPI
read/write path and re-sending `SENSE_ON` on runtime resume) is still the
ideal long-term solution but is not required for the device to work.

### 2. Tiny UI / display scaling

Raven's panel reports no physical dimensions, so Phosh picks a tiny scale.

- **`phoc.ini`** — forces `[output:Unknown-1] scale = 4` (sourced from
  `e97f623c`).

### 3. USB networking / recovery

- **`raven-usb-network`** + **`raven-usb-network.service`** +
  **`90-device-google-raven.preset`** (sourced from `e97f623c`) — USB NCM
  recovery helper so the device is reachable over SSH
  (`user@172.16.42.1`) even if the regular network setup breaks.
- **`deviceinfo`** — USB IDs `0x18d1`/`0xd001`, removed
  `deviceinfo_drm="false"`.
- **`modules-initfs`** — early-boot modules for USB networking and input.
- **`phosh-osk-raven.gschema.override`** — Phosh OSK configuration for this device.

## Flashing notes (Pixel 6 Pro)

1. Unlocked bootloader.
2. `pmbootstrap flasher flash_vbmeta` (disables AVB verification)
3. `pmbootstrap flasher flash_kernel` (flashes `boot.img` **and**
   `vendor_boot.img` — both must match the rootfs)
4. `pmbootstrap flasher flash_rootfs`
5. `fastboot erase dtbo` — **required**, otherwise the phone boot-loops back
   to fastboot.

Default login: user `user`, password `user` (change with `passwd` after
first boot).

## License

This device package and all files in it are licensed under the **MIT
License**, the same license as the surrounding
[Nura](https://gitlab.nura.eco/nura/pmaports) / postmarketOS `pmaports`
repository (`device/testing/device-google-raven/APKBUILD` declares
`license="MIT"`).

You are free to use, modify, merge, publish, distribute, sublicense, and/or
sell copies of this work, subject to the MIT terms: the above copyright
notice and this permission notice shall be included in all copies or
substantial portions of the Work. THE WORK IS PROVIDED "AS IS", WITHOUT
WARRANTY OF ANY KIND, EXPRESS OR IMPLIED.

Contributions of these changes back to upstream Nura/postmarketOS pmaports
via merge request are permitted under the same MIT license; no CLA is
required.