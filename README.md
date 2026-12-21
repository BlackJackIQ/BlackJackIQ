# Hi, I'm BlackJackIQ

Personal bare-metal Linux R&D lab on **ASUS ZenBook Pro Duo UX581GV** (Arch Linux + GNOME Shell 51 Wayland) — engineered, benchmarked, and live-verified on real hardware.

## Featured Projects

- **[`ux581-rs`](https://github.com/BlackJackIQ/ux581-rs)** (`v1.1.0`) — Native Rust multicall system runtime, `ux581-coredump` (`zlib-rs`), `ux581-early` (`1.26 ms` sysctl + `0.43 ms` `/dev/rfkill` + OLED backlight), PGO+BOLT build orchestrator, ELF32/ELF64 SONAME self-healer, PAX backup engine, and RAM `tmpfs` SQLite Online Backup overlay (`111` unit tests, `rust-nightly 1.103` + `build-std` + `Fat LTO` + `PGO` + `LLVM BOLT`).
- **[`ux581-linux-stack`](https://github.com/BlackJackIQ/ux581-linux-stack)** (`v7.4.0-2`) — Bespoke Linux `7.4.0-1` kernel builder (`BORE + Clang ThinLTO + AutoFDO + Propeller + CONFIG_RUST=y` + live-verified ELAN I2C HID battery quirk patch), ultra-trimmed **2-pass GCC PGO** native `systemd 262.3-3.10` (`838` files `-58.3%`, `27.63 MiB`, `342 ms` to `graphical.target`), and 69-package PGO+BOLT native userspace pipeline.
- **[`ux581-ec-rs`](https://github.com/BlackJackIQ/ux581-ec-rs)** (`v0.1.0`) — Native **Rust-for-Linux 7.4** kernel module (`/dev/ux581-ec`, `cgu=1`) for safe, least-privilege ASUS UX581GV EC GPU-fan control replacing `acpi_call-dkms`.
- **[`ux581-efi`](https://github.com/BlackJackIQ/ux581-efi)** (`v0.1.0`) — Minimal **`10 KB`** (`6.1 KB .text`) zero-dependency `no_std` Rust UEFI fallback bootloader (`PE32+`, `-Z build-std=core`, `panic=immediate-abort`, Linux 5.8+ `EFI_LOAD_FILE2_PROTOCOL` initrd handoff, compile-time UEFI 2.10 ABI checks).
- **[`ux581-gnome-shell-51`](https://github.com/BlackJackIQ/ux581-gnome-shell-51)** (`v51.2`) — 7 custom GNOME Shell 51 ESM extensions and a 4-stage PipeWire LV2 speaker DSP filter chain for ASUS ZenBook Pro Duo UX581GV.

## Focus Areas

- Arch Linux internals, UEFI EFISTUB, custom kernels (`Clang ThinLTO`, `AutoFDO`, `Propeller`), `systemd`, `udev`, `PipeWire`
- Systems programming in **Rust** & **Python**, compiler optimization (`PGO`, `LTO`, `LLVM BOLT`), automated diagnostics & QA verification
- Desktop Wayland (`GNOME Shell 51` / `Mutter` / `Mesa` / `NVIDIA Open`)
