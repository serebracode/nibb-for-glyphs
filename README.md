# Nibb for Glyphs

Nibb is a simple calligraphic tool with a native UI for quickly creating nib strokes in Glyphs 3 or later.

## **[Download](https://github.com/serebracode/nibb-for-glyphs/raw/refs/heads/main/Nibb-for-Glyphs.pkg)**
Now available: a 60-day trial version of Nibb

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

### Available now

- Native floating UI for Glyphs 3 and Glyphs 4.
- Oval nib for creating calligraphic strokes.
- Adjustable angle, width and weight.
- Continuous stroke preview and editable Glyphs outlines.
- Erase the last Nibb, all Nibbs on the current layer, or all Nibbs in the glyph.
- Offline license-file activation with a 60-day free trial.

### Planned

Planned features include:

- Pen-pressure sensitivity for supported tablets.
- Rectangular nib support.
- Background-layer drawing and background Nibb management.

The planned feature list may change as development and Glyphs compatibility testing continue.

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

