# Installation

Fount can be installed on **Linux**, **macOS**, and **Windows**.

---

## Linux

Download the latest `Fount-Linux-x64-<version>.tar.gz` from the [Releases](https://github.com/BeetleBot/FountTUI/releases) page:

```bash
tar -xzf Fount-Linux-x64-*.tar.gz
sudo ./install.sh
```

To uninstall:

```bash
sudo ./uninstall.sh
```

---

## Any Platform (via Cargo)

If you have Rust installed (via [rustup](https://rustup.rs/)):

```bash
cargo install fount
```

This compiles Fount from source and installs it to `~/.cargo/bin/`.

---

## macOS

```bash
cargo install fount
```

> **Tip:** For the best visual experience on macOS, use a terminal with Truecolor support like **iTerm2**, **Ghostty**, **Kitty**, or **WezTerm**. The default Apple Terminal has limited color support — Fount will auto-detect this and enable "Mac Mode" with safe ASCII defaults.

---

## Windows

### Microsoft Store (Recommended)

The easiest and safest way to install Fount on Windows 10 or 11 is via the Microsoft Store. This version is digitally signed and receives automatic updates.

[Get Fount from the Microsoft Store](https://apps.microsoft.com/detail/9nz3hv7n30s2?hl=en-US&gl=IN)

### Manual (via Cargo)

For developers or advanced users who prefer compiling from source:

```bash
cargo install fount
```

Works best with **Windows Terminal**. The legacy `cmd.exe` is not recommended.

---

## Verifying Your Installation

```bash
fount --version
```

Should print: `fount 0.11.2`

---

## First Launch

```bash
# Open the home screen
fount

# Open a specific file
fount my_script.fountain

# Open multiple scripts in separate buffers
fount script_a.fountain script_b.fountain
```

Once inside, press `F1` for the searchable shortcuts cheat sheet, or select "Tutorial" from the home screen to walk through a guided screenplay that teaches you every feature.
