# Final Draft Export

Fount supports exporting screenplays directly to the Final Draft (.fdx) format, preserving formatting, script elements, outline structures, synopses, ScriptNotes, and production breakdown tags.

## Document Structure & Outline Mapping

Fountain's structural outline markers and synopses are mapped to native Final Draft outline elements, making them immediately interactive inside Final Draft's Navigator panel:

* **Outline Levels**: Fountain section headings are converted to Final Draft Navigator Outlines:
  * `# Section Title` $\rightarrow$ `Outline 1`
  * `## Section Title` $\rightarrow$ `Outline 2`
  * `### Section Title` $\rightarrow$ `Outline 3`
* **Synopses**: Fountain synopses (`= Synopsis text`) are converted directly to Final Draft `Synopsis` paragraphs, linking them to the active scene in the navigator.

## ScriptNotes

Inline and standalone comments written in Fountain are converted to color-coded, labeled Final Draft **ScriptNotes** for clear visual differentiation:

| Fountain Format | Final Draft Label | Note Color | Usage / Purpose |
| --- | --- | --- | --- |
| `[[note: ...]]` | **Note** | Yellow (`#FFFF80`) | Editorial and general feedback notes. |
| `[[marker: ...]]` | **Marker** | Green (`#80FF80`) | Placeholders or flags for later review. |
| `[[subtext: ...]]` | **Subtext** | Blue (`#8080FF`) | Subtext, character motivations, and underlying beats. |
| `[[tags: ...]]` | **General Tag** | Magenta (`#FF80FF`) | General metadata and organizational tags. |

*Note: Standalone notes on their own lines are correctly exported sequentially between script paragraphs.*

## Production Breakdown Tags

Fount automatically parses inline bracketed tags, strips them from the visible screenplay text, and compiles them into a global Final Draft `<TagData>` breakdown registry. These are mapped to specific Final Draft category styles:

* **Cast Members**: `[[cast: Character Name]]`
* **Props**: `[[props: Prop Item]]`
* **Wardrobe**: `[[wardrobe: Costume Details]]`
* **Makeup/Hair**: `[[makeup: Special Styling]]`
* **Special Effects**: `[[sfx: SFX Trigger]]`
* **Visual Effects**: `[[vfx: VFX Details]]`
* **Music**: `[[music: Track Name]]`
* **Background Actors**: `[[extras: Crowd Details]]`
* **Stunts**: `[[stunts: Stunt Details]]`
* **Vehicles**: `[[vehicles: Vehicle Type]]`
* **Animals**: `[[animals: Animal Details]]`
* **Set Dressing**: `[[setdressing: Decor Items]]`
* **Sound**: `[[sound: Audio Cues]]`
* **Special Equipment**: `[[equipment: Camera Rig / Crane]]`
* **Security**: `[[security: Detail Requirements]]`
* **Greenery**: `[[greenery: Plants / Trees]]`

### Fount-Specific Exclusions

The following categories are Fount-specific settings and are excluded from the exported `.fdx` file:
* `sceneclr:`
* `scenetype:`
* `scenestatus:`

## How to Export

1. Open the export pane in Fount TUI.
2. Select **fdx** as the export format.
3. Save the file.
