# Export and Reports

Fount provides a comprehensive export system for getting your screenplay out of the terminal and into the hands of producers, actors, and crew.

---

## Opening the Export Pane

Press `Ctrl+E` or type `/export` to open the Export Pane.

The pane has 7 options, navigable with `Up`/`Down` and toggled with `Enter`/`Space`:

| # | Option | Description |
|:--|:-------|:------------|
| 1 | **Export Format** | Cycle between `PDF`, `Fountain` |
| 2 | **Paper Size** | Toggle between `A4` and `Letter` |
| 3 | **Bold Headings** | Toggle bold scene headings in exports |
| 4 | **Mirror Scene Numbers** | Toggle scene numbers on the right margin (`Export Only` or `Off`) |
| 5 | **Include Sections** | Toggle including structural sections in PDF export |
| 6 | **Include Synopses** | Toggle including synopses in PDF export (italics) |
| 7 | **Export Script** | Save the script in the selected format via file picker |
| 8 | **Report Format** | Cycle between report types (see below) |
| 9 | **Export Report** | Save the report in the selected format via file picker |

Press `Esc` to close the pane.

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
A comprehensive CSV combining scene data with character appearances:
- Scene Number, INT/EXT, Location, Time, Estimated Length, Characters in Scene

### Dialogue Only (`txt_dialogue`)
A plain text file containing only character names, parentheticals, and dialogue — useful for actors learning their lines or for dialogue analysis.

---

## Sprint Export

From the Sprint Stats panel (`/sprintstat`), press `e` to export your sprint history as a CSV file:
- Project, Date, Duration (Mins), Word Count, Line Count

---

**Next:** [[Themes]] — Customizing Fount's appearance.
