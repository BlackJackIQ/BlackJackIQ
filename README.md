# Hi, I'm BlackJackIQ

Personal bare-metal Linux R&D lab on **ASUS ZenBook Pro Duo UX581GV** (Arch Linux + GNOME Shell 51 Wayland) — engineered, benchmarked, and live-verified on real hardware.

## Featured Projects

- **[`ux581-rs`](https://github.com/BlackJackIQ/ux581-rs)** (`v1.1.1`) [![CI](https://github.com/BlackJackIQ/ux581-rs/actions/workflows/ci.yml/badge.svg)](https://github.com/BlackJackIQ/ux581-rs/actions/workflows/ci.yml) — Native Rust multicall system runtime, `ux581-coredump` (`zlib-rs`), `ux581-early` (`sysctl` + `/dev/rfkill` + once-per-boot udev OLED/keyboard backlight with `bl_power` & 5% OLED safety floor), PGO+BOLT build orchestrator, ELF32/ELF64 SONAME self-healer, PAX backup engine, and RAM `tmpfs` SQLite Online Backup overlay (`115` unit tests, `rust-nightly 1.103` + `build-std` + `Fat LTO` + `PGO` + `LLVM BOLT`).
- **[`ux581-linux-stack`](https://github.com/BlackJackIQ/ux581-linux-stack)** (`v7.4.0-3`) [![CI](https://github.com/BlackJackIQ/ux581-linux-stack/actions/workflows/ci.yml/badge.svg)](https://github.com/BlackJackIQ/ux581-linux-stack/actions/workflows/ci.yml) — Bespoke Linux `7.4.0-1` kernel builder (`BORE + Clang ThinLTO + AutoFDO + Propeller + CONFIG_RUST=y` + live-verified ELAN I2C HID battery quirk patch), ultra-trimmed **2-pass GCC PGO** native `systemd 262.3-3.10` (`838` files `-58.3%`, `27.63 MiB`, `320 ms` to `graphical.target`), hardened backlight/udev units, and 69-package PGO+BOLT native userspace pipeline.
- **[`ux581-ec-rs`](https://github.com/BlackJackIQ/ux581-ec-rs)** (`v0.2.0`) [![CI](https://github.com/BlackJackIQ/ux581-ec-rs/actions/workflows/ci.yml/badge.svg)](https://github.com/BlackJackIQ/ux581-ec-rs/actions/workflows/ci.yml) — Native **Rust-for-Linux 7.4** kernel module (`/dev/ux581-ec` `0600`, DMI+ACPI probe, stack-bounded `copy_from_iter`, `Ones` guard, `Arc` state, `file_ns_capable`, unload auto-curve guard) fully replacing `acpi_call-dkms` and `dkms`.
- **[`ux581-efi`](https://github.com/BlackJackIQ/ux581-efi)** (`v0.1.0`) [![CI](https://github.com/BlackJackIQ/ux581-efi/actions/workflows/ci.yml/badge.svg)](https://github.com/BlackJackIQ/ux581-efi/actions/workflows/ci.yml) — Minimal **`10 KB`** (`6.1 KB .text`) zero-dependency `no_std` Rust UEFI fallback bootloader (`PE32+`, `-Z build-std=core`, `panic=immediate-abort`, Linux 5.8+ `EFI_LOAD_FILE2_PROTOCOL` initrd handoff, compile-time UEFI 2.10 ABI checks).
- **[`ux581-gnome-shell-51`](https://github.com/BlackJackIQ/ux581-gnome-shell-51)** (`v51.2`) [![CI](https://github.com/BlackJackIQ/ux581-gnome-shell-51/actions/workflows/ci.yml/badge.svg)](https://github.com/BlackJackIQ/ux581-gnome-shell-51/actions/workflows/ci.yml) — 7 custom GNOME Shell 51 ESM extensions and a 4-stage PipeWire LV2 speaker DSP filter chain for ASUS ZenBook Pro Duo UX581GV.
- **[`hp250g6-arch`](https://github.com/BlackJackIQ/hp250g6-arch)** [![CI](https://github.com/BlackJackIQ/hp250g6-arch/actions/workflows/ci.yml/badge.svg)](https://github.com/BlackJackIQ/hp250g6-arch/actions/workflows/ci.yml) — Reproducible Arch Linux + GNOME 51 installer & tuned hardware baseline for HP 250 G6 (`Pentium N4200` / Apollo Lake / `Insyde F.72` `--no-variables` guard, Live ISO Wi-Fi/SSH handoff, zero `archinstall`).

## Focus Areas

- Arch Linux internals, UEFI EFISTUB, custom kernels (`Clang ThinLTO`, `AutoFDO`, `Propeller`), `systemd`, `udev`, `PipeWire`
- Systems programming in **Rust** & **Python**, compiler optimization (`PGO`, `LTO`, `LLVM BOLT`), automated diagnostics & QA verification
- Desktop Wayland (`GNOME Shell 51` / `Mutter` / `Mesa` / `NVIDIA Open`)
