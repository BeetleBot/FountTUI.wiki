# Fountain Markup

Fount is built on the [Fountain](https://fountain.io/) screenplay format — an open, plain-text markup language for screenwriting. Every `.fountain` file is just text. Here is the complete syntax reference as implemented in Fount.

---

## Scene Headings

Scene headings begin with `INT.`, `EXT.`, `EST.`, `INT/EXT.`, `I/E.`, `E/I.`, or their dotless variants (`INT `, `EXT `):

```
INT. COFFEE SHOP - DAY

EXT. CITY STREETS - NIGHT
```

### Forced Scene Heading

If your scene heading doesn't start with a recognized prefix, force it with a leading period:

```
.BEETLE'S DREAM SEQUENCE
```

The period is hidden when the cursor is elsewhere.

### Scene Numbers

Add scene numbers with `#tags#` at the end:

```
INT. THE VAULT - NIGHT #15#
```

Scene numbers are recognized by the scene navigator and can be auto-generated with `/renum`.

---

## Action

Any paragraph that isn't recognized as another element is treated as Action:

```
The door bursts open. Smoke fills the room.
```

### Forced Action

To force text that might be mistaken for something else, prefix with `!`:

```
!BEETLE runs to the car.
```

### Shots

Double exclamation marks denote a shot:

```
!!CLOSE UP - BEETLE'S FACE
```

---

## Characters & Dialogue

A character name is an all-uppercase line preceded by an empty line:

```
BEETLE
I think we should leave.
```

### Forced Character

If a character name contains lowercase or isn't detected, use `@`:

```
@McCOY
You can't be serious.
```

### Parentheticals

Wrapped in parentheses, immediately after a character name or between dialogue lines:

```
BEETLE
(whispering)
Follow me.
```

### Dual Dialogue

Add `^` at the end of the second character's name:

```
BEETLE
I think I'm winning.

BEE ^
I think you're dreaming.
```

This renders both characters side-by-side.

---

## Transitions

Lines ending with `TO:` in all-caps are auto-detected as transitions:

```
CUT TO:
```

Or force a transition with `>`:

```
> FADE OUT.
```

---

## Centered Text

Wrap text with `>` and `<`:

```
> THE END <
```

---

## Emphasis (Formatting)

Fountain supports standard emphasis markers:

| Syntax | Renders as |
|:-------|:-----------|
| `*italic*` | _italic_ |
| `**bold**` | **bold** |
| `***bold italic***` | **_bold italic_** |
| `_underline_` | underline |

---

## Sections

Sections provide structural organization (like chapters or acts). They are **not** printed in the final script:

```
# ACT ONE
## SEQUENCE A
### SCENE GROUP
```

Fount uses sections in the **Scene Navigator** (`Ctrl+H`) to organize your screenplay's outline.

---

## Synopsis

A line beginning with `=` is a synopsis. It appears in the Scene Navigator as a description under each scene but is **not printed** in exports:

```
= Beetle discovers the secret entrance.
```

---

## Production Tags & Metadata

Fount extends standard Fountain notes with **Structured Metadata**. Wrap a `key: value` pair in double brackets to track production assets. These are **hidden from screenplay exports** but fully tracked by [[X‐Ray Mode]] and [[Production Tools]].

### Departmental Tags
| Category | Syntax Example | Use Case |
|:---------|:---------------|:---------|
| **Casting** | `[[cast: Edward, Will]]` | Tracking talent present in scene. |
| **Props** | `[[props: Wedding Ring]]` | Physical objects required for the scene. |
| **Visual FX** | `[[vfx: CGI Fish]]` | Post-production and digital effects. |
| **Special FX** | `[[sfx: Smoke, Rain]]` | Practical effects and sound cues. |
| **Wardrobe** | `[[wardrobe: Tuxedo]]` | Costume and continuity tracking. |
| **Makeup** | `[[makeup: Scar]]` | Special makeup or prosthetics. |
| **Music** | `[[music: Accordion]]` | Musical cues and score notes. |
| **Workflow** | `[[tags: Revised]]` | Custom categorization and state. |

### Scene Coloring
Use the special `sceneclr` key to explicitly tint scene headings in the **Scene Navigator** and **Index Cards**:

```
[[sceneclr: red]]
[[sceneclr: blue]]
[[sceneclr: #ff5500]]
```

---

## Notes

Generic inline notes (without a `key:`) are still supported for general comments:

```
[[Remember to add the stunt choreography here]]
```

---

## Boneyard

Large blocks of text wrapped in `/* ... */` are completely ignored:

```
/*
This deleted scene is preserved here
for reference but won't appear anywhere.
*/
```

---

## Lyrics

Lines starting with `~` are lyrics:

```
~Wishing only wounds the heart.
```

---

## Page Breaks

A line containing only `===` forces a page break:

```
===
```

---

## Title Page

Metadata at the very top of your file defines the title page:

```
Title: MY SCREENPLAY
Credit: Written by
Author: Beetle Bot
Draft date: April 2026
Contact:
    writingnirmal@gmail.com
```

Fount supports: `Title`, `Credit`, `Author`, `Source`, `Draft date`, `Contact`, and `Notes`. Use `/addtitle` to insert a template.

---

**Next:** [[Keyboard Shortcuts]] — Every key combination in the app.
