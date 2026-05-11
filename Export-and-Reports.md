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
| **Export Format** | Cycle between `PDF` and `Fountain` |
| **Paper Size** | Toggle between `A4` and `Letter` |
| **Document Font** | Toggle between `Courier Prime` and `Courier Prime Sans` |
| **Bold Headings** | Toggle bold scene headings in PDF |
| **Scene Numbers** | Toggle scene numbers on margins (`Export Only` or `Off`) |
| **Include Sections** | Toggle structural sections (rendered in Bold) |
| **Include Synopses** | Toggle synopses (rendered in Bold Italics) |
| **Title Page** | Toggle inclusion of the title page |
| **[ EXPORT ]** | Save the script via file picker |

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

Exports a clean `.fountain` file — useful for sharing with other Fountain-compatible editors or as a backup.

---

## Report Types

Reports are analytical exports for production planning:

### Scene List (`csv_scene`)
A CSV file with one row per scene:
- Scene Number, INT/EXT, Location, Time of Day, Estimated Length (in 8ths of a page)

### Character Report (`csv_char`)
A CSV file with one row per character:
- Character Name, Total Dialogue Words, Scenes they appear in

Characters are sorted by dialogue word count (most talkative first).

### Location Report (`csv_location`)
A CSV file with one row per unique location:
- Location, INT/EXT, Time of Day, Scene Numbers

### Notes Report (`csv_notes`)
A CSV file extracting all `[[notes]]` and `/* boneyard */` blocks:
- Type (Note or Boneyard), Scene, Content

### Script Breakdown (`csv_breakdown`)
A comprehensive production CSV combining scene structure with departmental requirements:
- **Scene Info:** Number, INT/EXT, Location, Time, Estimated Length
- **Production Assets:** Cast, Props, VFX, SFX, Wardrobe, Makeup, Music, and Custom Tags

This report indexes all [[Fountain-Markup#Production-Tags-&-Metadata]] found in your script, providing a complete breakdown for department heads.

### Dialogue Only (`txt_dialogue`)
A plain text file containing only character names, parentheticals, and dialogue — useful for actors learning their lines or for dialogue analysis.

---

## Sprint Export

From the Sprint Stats panel (`/sprintstat`), press `e` to export your sprint history as a CSV file:
- Project, Date, Duration (Mins), Word Count, Line Count

---

**Next:** [[Themes]] — Customizing Fount's appearance.
