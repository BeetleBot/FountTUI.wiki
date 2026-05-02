# Installation

Fount can be installed on **Linux**, **macOS**, and **Windows**.

---

## Linux

### Arch Linux (AUR)

The fastest way on Arch-based distributions:

```bash
yay -S fount-bin
```

Or with `paru`:

```bash
paru -S fount-bin
```

### Debian / Ubuntu

Download the latest `.deb` package from the [Releases](https://github.com/BeetleBot/FountTUI/releases) page:

```bash
sudo dpkg -i fount_0.8.6_amd64.deb
```

### Fedora / RHEL / openSUSE

Download the latest `.rpm` package from the [Releases](https://github.com/BeetleBot/FountTUI/releases) page:

```bash
sudo rpm -i fount-0.8.6-1.x86_64.rpm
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

### Windows Package Manager (Winget)

The recommended way on Windows:

```powershell
winget install BeetleBot.Fount
```

### Manual (via Cargo)

```bash
cargo install fount
```

Works with **Windows Terminal** or any modern terminal emulator. The legacy `cmd.exe` is not recommended.

---

## Verifying Your Installation

```bash
fount --version
```

Should print: `fount [version number]`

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
