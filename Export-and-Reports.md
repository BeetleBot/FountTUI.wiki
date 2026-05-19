# Export and Reports

Fount provides a comprehensive export system for getting your screenplay out of the terminal and into the hands of producers, actors, and crew.

---

## Opening the Export Modal

Press `Ctrl+E` or type `/export` to open the **Export Modal**.

The modal is divided into two tabs: **1. Screenplay** and **2. Reports**. You can switch between them using `Left`/`Right` arrows or the number keys `1` and `2`.

### 1. Screenplay Tab
Contains formatting options for your script. Navigate with `Up`/`Down` and toggle/cycle with `Enter`/`Space`:

| Option | Description |
|:-------|:------------|
| **Export Format** | Cycle between `PDF`, `Fountain`, and `Final Draft (FDX)` |
| **Paper Size** | Toggle between `A4` and `Letter` (PDF only) |
| **Document Font** | Toggle between `Courier Prime` and `Courier Prime Sans` (PDF only) |
| **Bold Headings** | Toggle bold scene headings (PDF only) |
| **Scene Numbers** | Toggle scene numbers on margins (`Export Only` or `Off`) (PDF only) |
| **Include Sections** | Toggle structural sections (PDF, FDX, and Fountain) |
| **Include Synopses** | Toggle synopses (PDF, FDX, and Fountain) |
| **Include Production Tags** | Toggle production breakdown tags (FDX and Fountain) |
| **Title Page** | Toggle inclusion of the title page (PDF, FDX, and Fountain) |
| **[ EXPORT SCREENPLAY ]** | Save the screenplay via file picker |

> [!TIP]
> Setting the **Document Font** to `Courier Prime Sans` will render the entire document (including Sections and Synopses) in the Sans-serif variant for a modern look.

### 2. Reports Tab
Contains analytical exports for production planning:

| Option | Description |
|:-------|:------------|
| **Report Type** | Cycle between available reports (Scene List, Character Report, etc.) |
| **[ EXPORT ]** | Save the report via file picker |

Press `Esc` to close the modal.

---

## Script Export Formats

### PDF

Exports a properly formatted screenplay PDF with:
- Standard Courier 12pt formatting
- Page numbers
- Scene numbers (if enabled)
- Bold scene headings (if enabled)
- **Sections** rendered in BOLD UPPERCASE (if enabled)
- **Synopses** rendered in *italics* (if enabled)
- Title page (if present)

### Fountain

Exports a clean `.fountain` file — useful for sharing with other Fountain-compatible editors or as a backup. Supports toggles to exclude/include sections, synopses, title pages, and production breakdown tags.

---

## Report Types

Reports are analytical exports for production planning:

### Scene List (`csv_scene`)
A comprehensive CSV with one row per scene:
- **Scene Number**, **INT/EXT**, **Location**, **Time of Day**
- **Length** (in 8ths of a page), **Page Number**
- **Characters** present in the scene, **Synopsis** text

### Character Report (`csv_char`)
A CSV with one row per character, sorted by dialogue volume:
- **Character Name**, **Dialogue Words**, **Dialogue Blocks**
- **% of Dialogue** (share of total script dialogue)
- **Scene Count**, **Scene List**

### Location Report (`csv_location`)
A CSV with one row per unique location, sorted by frequency:
- **Location**, **INT/EXT**, **Time of Day**
- **Appearances** (number of scenes at this location)
- **Estimated Pages** (total page time at this location)
- **Scene Numbers**

### Notes Report (`csv_notes`)
A CSV extracting all notes, boneyard comments, and inline notes:
- **Type** (Note, Boneyard, or Inline Note)
- **Scene**, **Page**, **Line Number**, **Content**

Inline notes (double-bracket text without a `:` key) embedded within action or dialogue lines are also captured.

### Script Breakdown (`csv_breakdown`)
A comprehensive production CSV combining scene structure with departmental requirements:
- **Scene Info:** Number, INT/EXT, Location, Time, Estimated Length
- **Production Assets:** Cast, Props, VFX, SFX, Wardrobe, Makeup, Music, and Custom Tags

This report indexes all [[Fountain-Markup#Production-Tags-&-Metadata]] found in your script, providing a complete breakdown for department heads.

### Dialogue Only (`txt_dialogue`)
A formatted text file with scene headings as separators, followed by character names, parentheticals, and dialogue — formatted as rehearsal sides for actors.

---

## Sprint Export

From the Sprint Stats panel (`/sprintstat`), press `e` to export your sprint history as a CSV file:
- Project, Date, Duration (Mins), Word Count, Line Count

---

**Next:** [[Themes]] — Customizing Fount's appearance.
