# System 6 for Obsidian

A 1-bit, black-and-white theme for [Obsidian](https://obsidian.md) inspired by the late-1980s Macintosh desktop: pinstriped title bars, a dithered grey desktop between panes, hard drop shadows, round-rect buttons and Finder-style inverted selection.

![System 6 theme: file explorer with an inverted selection, a pinstriped title bar on the active note, and a dithered desktop between panes](screenshot.png)

## Features

- **Light and dark mode.** Black ink on white paper, or the same inverted.
- **Window chrome.** The active pane gets the six-line pinstriped title bar and inactive panes stay plain. The ribbon, the sidebars and the main area sit as separate windows on a 50% dithered desktop.
- **Dialogs and menus.** Modals and the command palette get a thick alert-box frame. Menus and popovers have a 1px offset shadow, and the selected item is inverted.
- **Controls.** Buttons are round-rects, and the default button has a heavy outer ring. Checkboxes show an X when checked, and settings toggles become checkboxes too. Scrollbars have a dithered track.
- **Content.** Callouts, tables, code and tags are monochrome. Highlights are inverted, and horizontal rules are a strip of desktop pattern.
- **Embedded font.** [ChicagoFLF](https://fontlibrary.org/en/font/chicagoflf) is built in, so nothing needs installing and nothing loads from the network.

## Installation

### From Obsidian

Settings → Appearance → Themes → Manage → search for **System 6** (once listed in the community themes).

### Manually

1. Create the folder `<your vault>/.obsidian/themes/System 6/`.
2. Copy `manifest.json` and `theme.css` into it.
3. Choose it in Settings → Appearance → Themes.

## Customisation

Add a CSS snippet to adjust these variables:

```css
body {
  /* Width of the dithered desktop between panes. Set to 0 to turn it off. */
  --s6-desktop-gap: 6px;

  /* Font for body text and for code */
  --s6-font-text: "Geneva", "Verdana", sans-serif;
  --s6-font-mono: "Monaco", "Consolas", monospace;
}
```

## Known limitations

- At display scaling other than 100% (for example 125% or 150% on Windows), the 1px pinstripes and the dither pattern can render unevenly.
- In the editor, selected text gets a light grey background rather than a black one. A black one would hide the text. Reading view inverts the selection properly.
- Plugins with their own styling may only partly follow the theme.

## Credits

- **ChicagoFLF** by Robin Casady, version 2.0 as packaged on [Font Library](https://fontlibrary.org/en/font/chicagoflf). The designer has stated that he considers it public domain: *"I created ChicagoFLF and CheckboxFLF. You are free to use them as you wish. I consider those two in the public domain."* (email, 2014-01-30).
- This theme is an homage and is not affiliated with or endorsed by Apple Inc.

## License

The theme is released under the [MIT License](LICENSE). The embedded ChicagoFLF font is in the public domain, as described above.
