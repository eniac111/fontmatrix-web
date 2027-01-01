---
title: Fontmatrix 1.1.0
date: 2027-01-01
description: A new main window. Search, font tiles with check boxes, a short toolbar, a page for each family with tabs, and a sample that shows the font at a range of sizes.
images:
  - images/og-fontmatrix-1.1.0.png
---

Fontmatrix 1.1.0 has a new main window. The 1.0 series moved the program to
Qt 6 and KDE Frameworks 6 but kept the window of 2009; this release is the one
that changes what you look at. [Download it](/download/).

<figure class="shot">
  <img src="/images/list.png" alt="The main window of Fontmatrix 1.1.0: a short toolbar, a search field, tags with counts at the left, and font tiles with a caption and a check box each" width="1280" height="800">
  <figcaption>The font list: search, tiles with check boxes, tags with counts.</figcaption>
</figure>

## The main window

- **Search.** A field above the list shows the fonts whose name has every word
  you type. Ctrl+F goes to it, and so does a letter typed in the list. It
  replaces the quick search, which only jumped to a name.
- **Tiles.** Each preview has the name of the family and its number of styles
  under it, and a check box in place of the coloured bar: ticked, half ticked
  when only some styles are activated, and a click on it activates or
  deactivates the family. A slider in the toolbar and Ctrl with the mouse wheel
  set the size of the previews.
- **Fonts as a List.** One font in a row, as wide as the window, for names that
  the tiles cut off.
- **Toolbar.** *Import* (a directory or files), *Browse Directories*, *Compare*
  and *Playground*; at the right the size slider and *Fonts as a List*. The menu
  bar is hidden for a new profile, and its menus are behind the button at the
  end of the toolbar. *Activate* and *Deactivate the Fonts Shown* are in the
  *Edit* menu.
- **Side bar.** Tags are rows with the number of fonts at the right, *All Fonts*
  first. *Saved Filters* appears once a filter set is saved.
- **Status bar.** It counts the fonts shown: "12 of 2398 fonts".
- **No splash screen.** A start that takes longer than half a second shows a
  plain window with the progress of the import.
- **Empty states.** The list says when no font matches and offers to clear the
  search and the filters; an empty collection offers to import a directory; a
  hint at the first start says where the fonts came from; the empty Playground
  says what it is for.
- **Colours.** The tiles, the tag rows, the filters and the desk around the
  sample take their colours from the colour scheme, and follow it when it
  changes while the program runs.

## The page of a family

<figure class="shot">
  <img src="/images/family.png" alt="The page of the Noto Serif family: a back arrow and the name at the top, an Activated check box at the right, the styles at the left, tabs for Sample, Chart and Info, and the sample as seven lines from 72 pt down to 11 pt" width="1280" height="800">
  <figcaption>The page of a family, with the sample as a waterfall.</figcaption>
</figure>

- **A header and tabs.** A back arrow (also Esc and Alt+Left), the name of the
  family, an *Activated* check box for the whole family, and tabs for *Sample*,
  *Chart* and *Info* (Ctrl+PageUp and Ctrl+PageDown). The *Activation* page is
  gone: the check boxes in the list of styles do its work.
- **Waterfall.** The sample starts as a waterfall: the beginning of the sample
  text at 72, 48, 32, 24, 18, 14 and 11 pt, each line as long as the page
  allows. The *Waterfall* button in the sample toolbar switches back to the
  whole text at one size. It works with right-to-left text, OpenType features
  and the axes of a variable font, and it prints.
- **Info** is a table in groups: Names, Legal, Technical and Panose. The path of
  the file is there once.
- **Chart.** *Basic Latin* and *Latin-1 Supplement* start at their first
  character instead of a row of control codes. *Copy Mode* is now *Copy on
  Click*.
- The print and detach buttons of a view have icons instead of the letters P
  and D.

<figure class="shot">
  <img src="/images/chart.png" alt="The Chart tab of Noto Serif Regular on the Basic Latin block, starting at the space character, each glyph with its name and code point" width="1280" height="800">
  <figcaption>The glyphs of a font, block by block.</figcaption>
</figure>

## Security

- **Remote directories.** The catalogue of a remote directory could name any URL
  as a font file. An entry is now kept only when it stays on the scheme, host
  and port of the directory and under its path. A catalogue may weigh 16 MiB, a
  preview 4 MiB and a font 256 MiB, a transfer ends after thirty seconds without
  data, and an interrupted download leaves no file behind. Each directory has a
  folder of its own in the cache, so two directories with a file of the same
  name no longer share it. A download that fails or is refused says so in the
  status bar.
- The repository has a
  [SECURITY.md](https://github.com/fontmatrix/fontmatrix/blob/master/SECURITY.md)
  that says how to report a security problem.

## Fixes

- **A font that cannot write its own name** (Arabic, emoji, symbols) showed the
  name in black, which could not be read on a dark colour scheme.
- **The status bar** asked for a font of its own instead of the font of the
  interface.
- **The size of the previews** set in the preferences was not kept.
- **The list** drew every preview again at each repaint.

## Translations

There are 38 new strings. Bulgarian is complete. In every other language the new
strings are shown in English until somebody translates them: they are not
translated by machine. **Human translators are wanted**; the catalogues are in
[`po/`](https://github.com/fontmatrix/fontmatrix/tree/master/po), and a pull
request or an issue on GitHub is the way in.

## Handbook

The chapter on the user interface follows the new window: the toolbar, the
search, the tiles, the side bar, the page of a family and the waterfall.

## macOS

Nothing has changed since [1.0.2](/news/fontmatrix-1.0.2/#macos-builds-again-untested):
disk images are built, nobody has tried them on a Mac, and they are not on the
release page. Testers are still wanted.

## For packagers

- No new dependencies and no new minimum versions.
- Nothing new is installed and nothing is gone: the splash images were compiled
  into the program.

The [full release notes](https://github.com/fontmatrix/fontmatrix/releases/tag/v1.1.0)
list every change.
