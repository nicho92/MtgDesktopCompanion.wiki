# Cards Template Editor — User Help

This help page explains how to use the MtgCardComposer to create, edit, save, export, and share card templates. It focuses on the actual UI interactions: which buttons to press, what each control does, keyboard shortcuts, and troubleshooting for common problems.

<img width="1334" height="951" alt="image" src="https://github.com/user-attachments/assets/fffa2bc7-13b2-47e0-9d7b-045f956549e0" />


---

## Quick start (open, create, save)
1. Open: Plugins → MtgCardComposer.
2. New Template:
   - Click New (toolbar button) → choose canvas size (Default: Standard MTG card).
   - Composer opens a blank template and places default regions (Art, Name, Type, Rules, PT).
3. Load Template:
   - Click Open (folder icon) → choose a `.json` file or a supported json archive.
4. Save Template:
   - Click Save (floppy disk icon).
   - First save prompts for a name and location. Subsequent saves overwrite the selected template file.
   - Use Save As to save a copy under a new name or location.
5. Export:
   - Click Export (down-arrow/export icon) → choose format (PNG, PDF, ZIP template bundle).
   - For print-quality exports choose PDF or PNG with a higher DPI (e.g., 300 DPI).

---

## Main UI overview
- Top toolbar — common actions: New, Open, Save, Save As, Import, Export, Undo, Redo, Zoom, Preview.
- Left toolbox — Add Region (Text, Image, Symbol), Select, Pan, Rotate, Crop.
- Center canvas (Preview) — live WYSIWYG rendering of the card template. Drag to move; handles to resize; right-click for context menu.
- Right Properties Inspector — shows properties for the selected region (position, size, font, color, alignment, placeholders).
- Left Layers panel (collapsible) — lists regions in z-order. Controls: visibility eye, lock padlock, rename, delete, group.
- Bottom status bar — current zoom, coordinates, active layer name, notifications.

---

## Toolbar buttons and interactions
Note: icon labels in parentheses are the typical labels; actual icons may vary.

- New
  - Action: Start a new template.
  - Interaction: Click → select canvas preset or custom size → OK.
- Open (Folder)
  - Action: Load a saved template.
  - Interaction: Click → file chooser → select `.template` or `.zip` → Composer loads model + images.
- Save (Disk)
  - Action: Persist current template to disk (or user templates folder).
  - Interaction: Click → if unsaved, choose name/location; if already saved, it writes changes immediately.
- Save As
  - Action: Save a copy under a new name/location.
  - Interaction: Click → choose new file name/location → Save.
- Import (Down-arrow into document)
  - Action: Import assets or another template.
  - Interaction: Click → choose import mode (art only / full template). Imported images are added to Assets or referenced in-template depending on option.
- Export
  - Action: Produce final outputs.
  - Interaction: Click → choose: PNG/JPEG, PDF, ZIP template bundle.
  - Export options:
    - PNG/JPEG: set DPI (72/150/300), include bleed (toggle), background (transparent/white).
    - PDF: single page or sheet layout, include crop marks.
    - ZIP template bundle: includes `.template` JSON and embedded images.
- Undo / Redo (↶ / ↷)
  - Action: Step backwards/forwards through edits.
  - Interaction: Click or use Ctrl+Z / Ctrl+Y.
- Preview (Eye)
  - Action: Toggle real-data preview mode (hides editor handles).
  - Interaction: Click to switch between editing (handles visible) and preview (clean card).
- Grid / Snap (Grid icon)
  - Action: Toggle the snap-to-grid and grid visibility.
  - Interaction: Click to show/hide grid; click-and-hold (or settings) to change grid size and snap strength.
- Align (Align icon)
  - Action: Align selected regions (left/center/right/top/middle/bottom) and distribute evenly.
  - Interaction: Select multiple regions → click Align → choose alignment.
- Group / Ungroup
  - Action: Treat multiple regions as one object for moving/resizing.
  - Interaction: Select multiple → Group (Ctrl+G); Ungroup to break them apart.
- Lock / Unlock (Padlock)
  - Action: Prevent accidental moves/edits for a region.
  - Interaction: Select region or click padlock in Layers panel. Locked regions show a lock icon and cannot be selected on canvas unless unlocked.
- Bring Forward / Send Backward (stack arrows)
  - Action: Adjust z-order of selected region.
  - Interaction: Click to move up/down layers or choose Bring to Front / Send to Back.

---

## Selection, moving, resizing, and editing regions
- Select:
  - Single click selects a region. Shift+click toggles additional selections.
  - Drag a selection rectangle to select multiple.
- Move:
  - Click and drag a region on the canvas.
  - Nudge with arrow keys: 1px per press. Hold Shift+arrow for 10px increments.
- Resize:
  - Drag corner/edge handles. Hold Shift to preserve aspect ratio for image regions.
- Rotate:
  - Use rotate handle (if present) or the rotate field in the Properties Inspector.
- Context menu (right-click on region):
  - Options: Edit properties, Duplicate, Delete, Lock/Unlock, Export region (PNG), Crop image (for image regions).
- Text editing:
  - Double-click a text region to open inline edit mode or use the Text editor in the Properties panel to edit placeholder text and see live wrapping.

---

## Properties Inspector (fields and behaviour)
When you select a region, the inspector shows editable properties:

- General
  - ID / Name — rename for easier identification.
  - Visible — toggle region visibility.
  - Locked — toggle to prevent edits.
- Position & Size
  - X, Y, Width, Height — numeric inputs. Click to type precise values or use small up/down arrows to increment.
  - Unit: pixels (default) or mm/inches when a print unit is selected.
- Appearance (text regions)
  - Font family, Style (Bold/Italic), Size — preview shows sample text.
  - Color — color picker with hex value and eyedropper tool.
  - Alignment — left/center/right and vertical alignment.
  - Line height, Letter spacing, Padding.
  - Text placeholder — choose a placeholder key (Name, ManaCost, Rules, Type, Power, Toughness, Custom).
  - Wrapping: Autofit (shrink to fit) / Multi-line wrap / Truncate.
- Appearance (image regions)
  - Scale mode: Fit / Fill / Stretch / Center.
  - Crop tool — opens cropping UI.
  - Opacity / Blend mode.
  - Fallback image — used if no art is provided.
- Symbol regions
  - Select set symbol or rarity glyph, size, and anchor.
- Advanced
  - z-index, composite blending, clipping mask, transform (rotation, skew).
- Actions
  - Duplicate, Delete, Export region as PNG, Convert to group.

---

## Templates browser: save, load, and managing templates
- Built-in vs. User templates: The browser shows both and lets you favorite templates.
- Save:
  - Click Save → choose Save or Save As.
  - Metadata: name, author, description, tags. Fill these before final save for easier searching.
- Export template bundle (recommended for sharing):
  - Use Export → Template Bundle (.zip). This embeds the `.template` JSON and all referenced images (avoids broken image paths when importing elsewhere).
- Import:
  - Use Import → choose `.template` or `.zip` bundle. Composer will copy embedded images into the template's asset store.
- Versioning:
  - Composer keeps a local undo history. For file-level versioning, use Save As with a new filename or export with a date suffix (e.g., MyTemplate_v1.template).
- Revert:
  - If you want to revert to last saved state: File → Revert to Saved.

---

## Export formats & options (details)
- PNG / JPEG
  - Use for single card images or preview images.
  - Options: DPI, include bleed, crop marks, background (transparent/white).
  - Multi-card export: select multiple templates and choose a grid layout (rows × columns) to export sheets.
- PDF
  - Best for print. Options: page size, DPI, crop marks, multiple cards per page, bleed settings.
- Template ZIP
  - Contains template JSON and embedded assets (images, symbol files). Ideal for sharing templates with others.
- Region export
  - Right-click a region → Export Region → PNG. Useful to export art boxes or symbol graphics for external editing.

---

## Drag & Drop and importing assets
- Drag an image file directly onto the Art region to replace it.
- Drag into the Assets pane to add for later use.
- Supported formats: PNG, JPEG, SVG (for symbols), PDF (single-page raster export).
- If the image is large, Composer will prompt to downscale for performance (you can keep original in the asset store).

---

## Keyboard shortcuts (common)
- Ctrl+N — New
- Ctrl+O — Open
- Ctrl+S — Save
- Ctrl+Shift+S — Save As
- Ctrl+E — Export
- Ctrl+Z — Undo
- Ctrl+Y / Ctrl+Shift+Z — Redo
- Ctrl+C / Ctrl+V / Ctrl+X — Copy / Paste / Cut
- Ctrl+D — Duplicate
- Ctrl+G / Ctrl+Shift+G — Group / Ungroup
- Delete — Delete selected region
- Space (hold) — temporary Pan (while pressed)
- Ctrl+0 — Fit to screen
- Ctrl+Plus / Ctrl+Minus — Zoom in/out

(If any shortcuts differ on your platform, check the Help → Keyboard Shortcuts menu inside the Composer.)

---

## Tips & best practices
- Lock art regions once positioned to avoid accidental changes while editing text.
- Use Save As frequently when making big layout changes.
- For print: design at desired resolution (300 DPI) or export at higher DPI.
- Group set symbol + rarity so they move together.
- Use the Align and Distribute tools for pixel-perfect layouts.
- Keep images in the template bundle (export ZIP) when sharing so imports don't break on other machines.

---

## Troubleshooting & FAQs
Q: My fonts look different after opening a saved template on another computer.
- A: The exact font must be installed on the other system. Either install the same font or use the Font substitution dialog (Help → Manage Fonts) to remap missing fonts.

Q: Images are missing after loading a template.
- A: If you opened a `.template` that referenced external images (not bundled), the paths may not be available. Re-import images into Assets or use Export → Template Bundle before transferring templates.

Q: Exported PDF has blurry artwork.
- A: Increase export DPI (300), ensure original images are high-resolution, and that scale mode is set to Fill/Fit correctly. Avoid upscaling small images.

Q: Undo history cleared after loading a template.
- A: Loading a file resets the undo/redo stack. Save before loading other templates if you might want to revert.

Q: I accidentally locked a layer and can’t select it.
- A: Open Layers panel and unlock the layer (click padlock). Use Layers → Show Locked to reveal locked items.

Q: Template won’t open (error).
- A: The template file may be corrupted or from an incompatible older version. Try importing as ZIP (if available) or open with a text editor to inspect the JSON (if you are comfortable).

---

## Example workflows (step-by-step)

Example: Create a printable PNG of a 3-card sheet
1. File → New → set canvas to Standard.
2. Design a single card template.
3. File → Save As → MyCard.template
4. File → Export → PNG → choose Multi-card sheet → set grid 3x1, 300 DPI, include bleed → Export.

Example: Share a template with embedded images
1. Finish template and ensure all art is in Assets.
2. File → Export → Template Bundle (.zip).
3. Send the ZIP to collaborator. They can Import → Template Bundle.

---

## Accessibility & keyboard navigation
- Use Tab / Shift+Tab to move between inspector fields.
- All toolbar buttons have tooltips; hover for explanations.
- The composer supports screen-reader friendly labels for most controls (check Help → Accessibility).

---

## Advanced: programmatic save/load notes (for power users)
- Templates are saved as JSON `.template` files containing canvas size, regions, and references to image file names (if embedded, assets are included in bundle).
- If editing templates programmatically, ensure the JSON structure matches the Composer's expected schema and include relative image paths or embed images in a ZIP bundle.

---

## Contact, bug reports, and feature requests
- To report a bug or request a feature, open an issue in the MtgDesktopCompanion repository and include:
  - Steps to reproduce
  - Composer version
  - Template file (if possible)
  - Screenshots or exported files demonstrating the issue

---

## Short checklist (before exporting for print)
- [ ] All fonts installed or embedded.
- [ ] Images are high-resolution (no upscaling).
- [ ] Bleed and crop marks set.
- [ ] Locked layers for final layout.
- [ ] Export DPI set to 300 for print.

---

If you want a trimmed printable PDF of this help page, a screenshot-ready quick reference card (one-page), or an actual commit to the repository wiki under "Plugins/MtgCardComposer", tell me and I will add it directly to the wiki or create a file in the repo.