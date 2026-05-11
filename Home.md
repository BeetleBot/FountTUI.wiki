# 🖋️ Fount — The Zen Screenplay Editor

**Fount** is a minimal, distraction-free [Fountain](https://fountain.io/) screenplay editor built for writers who live in the terminal. Written in Rust, it combines raw performance with a "Zen Studio" aesthetic, giving you a writing experience that feels professional, focused, and deeply personal.

> _"It's not just a text editor. It's a Distraction-Free Mode for the mind."_

---

## Quick Start

```bash
# Open a screenplay
fount my_screenplay.fountain

# Open multiple scripts at once
fount script_a.fountain script_b.fountain

# Create a new file and land on the home screen
fount
```

When you launch Fount with no arguments, you are greeted by the **Home Screen** — a dashboard where you can create new files, open existing ones, load the interactive tutorial, or pick up where you left off from your recent files.

---

## ✨ Latest Highlights (v0.9.2)

- **Official Winget Support**: Windows users can now install Fount with a single command: `winget install BeetleBot.Fount`.
- **Structural Templates**: Start your script with a framework using the new "New file with Structure" option on the Home Screen.
- **Courier Prime Sans**: Full support for the sans-serif variant of Courier Prime in the editor and exports.
- **Improved UI Architecture**: Focused **Editor Modal** for a cleaner, more modular writing experience.

---

## Wiki Contents

| Page | Description |
|:-----|:------------|
| **[[Installation]]** | Install on Arch, Debian, Fedora, macOS, and Windows. |
| **[[Getting Started]]** | Your first five minutes: the Home Screen, creating a file, and basic editing. |
| **[[Fountain Markup]]** | Complete reference for the Fountain screenplay format as used in Fount. |
| **[[Keyboard Shortcuts]]** | Every shortcut key in the app, organized by category. |
| **[[Commands]]** | Full reference for every `/` command in the Command Palette. |
| **[[Search and Replace]]** | Finding text, navigating matches, and replacing one or all occurrences. |
| **[[Index Cards]]** | Using the Story Architect grid to visualize and reorder your scenes. |
| **[[X‐Ray Mode]]** | Analyze pacing, character dialogue, and scene structure. |
| **[[Writing Sprints]]** | Timed writing sessions to boost your productivity. |
| **[[Snapshots]]** | Automated backups, browsing history, and restoring previous versions. |
| **[[Production Tools]]** | Scene numbering, production lock, and title page management. |
| **[[Export and Reports]]** | Exporting to PDF, Fountain, and generating CSV reports. |
| **[[Themes]]** | Available themes and how to create your own with TOML. |
| **[[Configuration]]** | The `fount.conf` file, all options, and command-line flags. |
| **[[FAQ]]** | Frequently asked questions and troubleshooting tips. |

---

## Philosophy

Fount is designed around three principles:

1. **Disappear while you work.** The interface stays out of your way until you need it. No menus, no toolbars, no dialogs.
2. **The Fountain format is king.** Your files are plain text. You own your data. No lock-in.
3. **Power beneath the surface.** Scene navigation, character analysis, writing sprints, production numbering — everything is a keystroke away.

---

## Credits

Fount stands on the shoulders of giants:

- **[Lottie](https://github.com/coignard/lottie)** — The immediate inspiration. Fount began as a fork and evolution of this beautiful terminal editor.
- **[Beat](https://github.com/lmparppei/Beat)** — The gold standard for minimalist screenwriting. Fount brings the spirit of Beat to the terminal.
- **[Fountain.io](https://fountain.io/)** — The universal plain-text screenplay format that makes all of this possible.

_Crafted for the screenwriting community with 75% Human Spirit and 25% AI Assistance._
