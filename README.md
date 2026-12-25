# Nibb for Glyphs

Nibb is a simple calligraphic tool with a native UI for quickly creating nib strokes in Glyphs 3 or later.

<img src="assets/nibb-interface.png" width="100%" alt="Nibb interface and editable calligraphic outlines">

## **[Download](https://github.com/serebracode/nibb-for-glyphs/raw/refs/heads/main/Nibb-for-Glyphs.pkg)**
60-day free trial.

## System requirements

- macOS 12 Monterey or later.
- Glyphs 3 or later (Glyphs Mini is not supported).
- The official Python runtime supplied by Glyphs, enabled in **Settings →
  Addons**. Select the interpreter whose name ends with **“(Glyphs)”**.
- The current release is tested with CPython 3.11 in Glyphs 3 and CPython
  3.14 in Glyphs 4.2. If your Glyphs build offers a different official
  “(Glyphs)” runtime, select that runtime and restart Glyphs before using Nibb.

Nibb does not require Homebrew Python, system Python, `pip`, or any third-party
Python packages. `GlyphsApp`, `AppKit`, `Foundation`, and `objc` are provided by
Glyphs' own Python/PyObjC environment; Nibb's geometry modules are included in
the plug-in bundle.

## Features

- Native floating UI for Glyphs 3 and Glyphs 4.
- Oval nib for creating calligraphic strokes.
- Adjustable angle, width and weight.
- Continuous stroke preview and editable Glyphs outlines.
- Delete the last Nibb, all Nibbs on the current layer, or all Nibbs in the glyph.
- Offline license-file activation with a 60-day free trial.

### In development

- Rounded rectangular nib for broad, flat-edged calligraphic strokes.
- Pen-pressure sensitivity for compatible tablets, with Plain, Firm and Soft modes.
- Edge Nibb mode for narrow strokes while holding Option.
- Drawing on and deleting Nibb strokes from the background layer.
- More stable live preview and automatic refinement of the central outline, aiming for fewer Bézier nodes while preserving the nib terminals.
- Live nib footprint at the cursor with current width, weight, angle and shape.
- Green and red cursor feedback to help choose a suitable drawing scale.
- Dark mode and automatic update checks.

### Drawing scale and outline quality

The quality and detail of a generated outline depend on the combination of the Glyphs editor zoom level, the nib width, and the length of the stroke. Changing any of these can affect how closely the outline follows your gesture and how many Bézier nodes are needed. For fine details, try zooming in and drawing a shorter stroke.

## How Nibb differs

**Nibb draws outlines directly.** Draw a stroke with the nib, then edit the resulting closed Bézier outline with the standard Glyphs tools. There is no live stroke skeleton to maintain or expand.

- **[Glyphs 4 Pen Points](https://handbook.glyphsapp.com/strokes/#pen-points)** let you vary the width, height, and angle of a stroke along an editable path. Use them when you want to keep shaping the stroke by editing its centreline and pen points.
- **[LTTR/INK](https://www.lttrink.com/documentation/basics-lttrink-glyphs/)** is built around a skeleton-based workflow. You edit the skeleton and its nib settings to shape the stroke; [stroke styles](https://www.lttrink.com/documentation/stroke-styles-lttrink-glyphs/) let you reuse settings across glyphs.

Use Nibb when you want to **draw first and refine the actual outline next**.

## Installation

1. Download `Nibb-for-Glyphs.pkg`.
2. Before installing, open Glyphs → **Settings → Addons** and make sure an
   official Python version marked **“(Glyphs)”** is selected. If Python is not
   listed, install it from **Window → Plugin Manager → Modules**, then restart
   Glyphs.
3. Quit Glyphs if it is running.
4. Open the installer and follow the instructions. The installer checks that
   Glyphs 3 or 4 is installed and that it is not running before it changes the
   plug-in folder.
5. If macOS blocks the installer, open **System Settings → Privacy & Security**, scroll down, and click **Open Anyway** for Nibb.

After installation, open Glyphs and choose Nibb from the tools.

## License activation

The trial and license are handled inside the plugin. A purchased license is supplied as a `.license` file and can be selected or dropped into the activation window.

## Repository contents

This is the public product page and download location. It contains only the latest public distribution and product documentation. Development source code, signing material and private issuer keys are kept in a separate private repository.

## License

Nibb software, installers, binaries, icons and trademarks are proprietary. See [LICENSE](LICENSE).

