# Hi, I'm BlackJackIQ

Personal bare-metal Linux R&D lab on **ASUS ZenBook Pro Duo UX581GV** and **HP 250 G6 (`2XZ15ES`)** (Arch Linux + GNOME Shell 51 Wayland) — engineered, benchmarked, and live-verified on real hardware.

## Bare-Metal Labs

<table>
<tr>
<td width="50%" valign="top">

### ASUS ZenBook Pro Duo UX581GV

<sub>`i7-9750H (6C/12T)` · `UHD 630 + RTX 2060 80W` · `32 GiB` · `2×4K OLED` · `linux-ux581gv 7.4.0-1`</sub>

- **[`ux581-rs`](https://github.com/BlackJackIQ/ux581-rs)** (`v1.1.1`) [![CI](https://github.com/BlackJackIQ/ux581-rs/actions/workflows/ci.yml/badge.svg)](https://github.com/BlackJackIQ/ux581-rs/actions/workflows/ci.yml) — Native Rust multicall runtime, `ux581-coredump` (`zlib-rs`), `ux581-early` (OLED/kbd backlight safety floor), PGO+BOLT orchestrator, ELF32/ELF64 SONAME self-healer, PAX backup engine, and RAM `tmpfs` SQLite overlay (`115` tests, `rust-nightly 1.103` + `build-std` + `Fat LTO` + `PGO` + `LLVM BOLT`).
- **[`ux581-linux-stack`](https://github.com/BlackJackIQ/ux581-linux-stack)** (`v7.4.0-4`) [![CI](https://github.com/BlackJackIQ/ux581-linux-stack/actions/workflows/ci.yml/badge.svg)](https://github.com/BlackJackIQ/ux581-linux-stack/actions/workflows/ci.yml) — Bespoke Linux `7.4.0-1` kernel builder (`BORE + Clang ThinLTO + AutoFDO + Propeller + CONFIG_RUST=y` + ELAN I2C HID battery quirk patch), trimmed **2-pass GCC PGO** `systemd 262.3-3.10` (`838` files `-58.3%`, `27.63 MiB`, `320 ms` to `graphical.target`), deterministic Optimus **MangoHud** patch (`GPU`/`iGPU` ordering, `0.8.4-1.10`), and 69-package PGO+BOLT userspace pipeline.
- **[`ux581-ec-rs`](https://github.com/BlackJackIQ/ux581-ec-rs)** (`v0.2.0`) [![CI](https://github.com/BlackJackIQ/ux581-ec-rs/actions/workflows/ci.yml/badge.svg)](https://github.com/BlackJackIQ/ux581-ec-rs/actions/workflows/ci.yml) — Native **Rust-for-Linux 7.4** kernel module (`/dev/ux581-ec` `0600`, DMI+ACPI probe, `Arc` state, `Ones` guard, unload auto-curve guard) replacing `acpi_call-dkms` and `dkms`.
- **[`ux581-efi`](https://github.com/BlackJackIQ/ux581-efi)** (`v0.1.0`) [![CI](https://github.com/BlackJackIQ/ux581-efi/actions/workflows/ci.yml/badge.svg)](https://github.com/BlackJackIQ/ux581-efi/actions/workflows/ci.yml) — Minimal **`10 KB`** (`6.1 KB .text`) zero-dependency `no_std` Rust UEFI fallback bootloader (`PE32+`, `EFI_LOAD_FILE2_PROTOCOL`, compile-time UEFI 2.10 ABI checks).
- **[`ux581-gnome-shell-51`](https://github.com/BlackJackIQ/ux581-gnome-shell-51)** (`v51.2`) [![CI](https://github.com/BlackJackIQ/ux581-gnome-shell-51/actions/workflows/ci.yml/badge.svg)](https://github.com/BlackJackIQ/ux581-gnome-shell-51/actions/workflows/ci.yml) — 7 custom GNOME Shell 51 ESM extensions and a 4-stage PipeWire LV2 speaker DSP filter chain.

</td>
<td width="50%" valign="top">

### HP 250 G6 (`2XZ15ES`)

<sub>`Pentium N4200 (4C/4T Goldmont)` · `Intel HD 505` · `16 GiB` · `Board 832E / Insyde F.72` · `linux-hp250g6-2xz15es`</sub>

- **[`hp250-linux-stack`](https://github.com/BlackJackIQ/hp250-linux-stack)** (`v7.4.0-1`) [![CI](https://github.com/BlackJackIQ/hp250-linux-stack/actions/workflows/ci.yml/badge.svg)](https://github.com/BlackJackIQ/hp250-linux-stack/actions/workflows/ci.yml) — Symmetric `ux581-linux-stack` port: unattended Arch Linux + GNOME 51 installer (zero `archinstall`), `Insyde F.72` `--no-variables` guard, `linux-hp250g6-2xz15es` (`-march=goldmont`), pure Goldmont **2-pass GCC PGO** `systemd 262.3-3.10` (`2.572s` userspace to `graphical.target`, `10.811s` total), and live `etc-configs/`.
- **[`hp250-rs`](https://github.com/BlackJackIQ/hp250-rs)** (`v1.2.0`) [![CI](https://github.com/BlackJackIQ/hp250-rs/actions/workflows/ci.yml/badge.svg)](https://github.com/BlackJackIQ/hp250-rs/actions/workflows/ci.yml) — 1:1 `target-cpu=goldmont` port of `ux581-rs` built with **2-pass nightly Rust PGO** (BOLT omitted on Goldmont; `coredump`, `early`, `hw-tune` RAPL 15W, `igpu-stat`, `sys-ctl`, parallel `health` + `gjs` gate, `auto-update`, `why`, `32` tests, `0` `SIGILL`).
- **[`hp250-efi`](https://github.com/BlackJackIQ/hp250-efi)** (`v0.3.0`) [![CI](https://github.com/BlackJackIQ/hp250-efi/actions/workflows/ci.yml/badge.svg)](https://github.com/BlackJackIQ/hp250-efi/actions/workflows/ci.yml) — Minimal **`10.5 KiB`** (`10752` B) zero-dependency `no_std` Rust `BOOTX64.EFI` (`bootcfg.rs` + `\hp250-efi.cfg`, zero `RuntimeServices` reads, `Space`/`s`/`F8` fallback, **`123 ms`** loader phase).
- **[`hp250-gnome-shell-51`](https://github.com/BlackJackIQ/hp250-gnome-shell-51)** (`v51.2`) [![CI](https://github.com/BlackJackIQ/hp250-gnome-shell-51/actions/workflows/ci.yml/badge.svg)](https://github.com/BlackJackIQ/hp250-gnome-shell-51/actions/workflows/ci.yml) — 4 single-screen GNOME Shell 51 ESM extensions (`hp250-*@local`, zero top-bar clutter, Libadwaita `prefs.js`, `2×2` Quick Settings, Light/Dark TN sync, background `MessageTray` updater).

</td>
</tr>
</table>

## Focus Areas

- Arch Linux internals, UEFI EFISTUB / fallback `BOOTX64.EFI`, custom kernels (`Clang ThinLTO`, `AutoFDO`, `Propeller`, `CONFIG_RUST=y`), `systemd`, `udev`, `PipeWire`
- Systems programming in **Rust** & **Python**, compiler optimization (`PGO`, `LTO`, `LLVM BOLT`), cross-arch bare-metal builds (`Skylake` / `Goldmont`), automated diagnostics & QA
- Desktop Wayland (`GNOME Shell 51` / `Mutter` / `Mesa` / `NVIDIA Open` / `MangoHud`)
