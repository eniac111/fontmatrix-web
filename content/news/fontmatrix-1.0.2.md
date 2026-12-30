---
title: Fontmatrix 1.0.2
date: 2026-12-30
description: A maintenance release with a security update of the bundled PDF library and a fix for importing on Windows. macOS disk images are built again, but nobody has tried them on a Mac, and testers are wanted.
images:
  - images/og-fontmatrix-1.0.2.png
---

Fontmatrix 1.0.2 is a maintenance release. It updates the bundled PDF library
for security, fixes importing on Windows from folders with non-ASCII names, and
brings the handbook up to date. [Download it](/download/).

It is also the first release since the macOS build came back to the pipeline,
and that part [needs your help](#macos-builds-again-untested).

## Security

- **PoDoFo 1.1.3.** Version 1.1.2 had a long list of memory safety errors that a
  crafted PDF could reach, most of them published as security advisories on
  16 November 2026. Fontmatrix hands PoDoFo any PDF you open with *Tools →
  Extract fonts*, and the Flatpak, the Windows installer and the AppImage carry
  their own copy of the library. If you use one of those, update.
- **Activation for all users.** The root helper checked a font file and then
  opened it again to copy it, both as root. It could be made to copy a file that
  only root can reach into `/usr/local/share/fonts`, where everybody can read
  it. The helper now opens the file once, as the user who asked, and copies from
  that. This concerns distribution packages and your own builds; the Flatpak and
  the AppImage do not include the helper.

## New

- **The result of an import says what went wrong.** Failed files are listed
  first, each with its reason and with the path as a tooltip, and *Save Log…*
  writes the list as a text file. The status bar no longer counts failed files
  as imported.

## Fixes

- **Windows: fonts in folders that the system code page cannot name.** A font in
  a folder such as "Ænigma Fonts" or "仮想 刹那" could not be imported, while the
  same file imported from another folder. The same problem is fixed for PDF
  files in *Tools → Extract fonts* and for hyphenation dictionaries.
- **Sample text keeps its spaces.** Spaces at the start of a line were dropped
  and several spaces in a row became one, so a table typed for a monospaced font
  could not line up.
- **The font name at the top of the Info page** was always black and could not
  be seen on a dark colour scheme. It also lost its lower half for fonts with
  small glyphs.
- **Flatpak:** the two host folders it writes to, `~/.local/share/fonts` and
  `~/.config/fontconfig`, are created when they are missing.

## Handbook

The chapter on the user interface described the window of the 0.9 series. It
now follows the font list, the filters sidebar, the family page with its Sample,
Chart, Info and Activation views, the directory browser and the tray menu as
they are. The other chapters were corrected to match.

## macOS: builds again, untested

Fontmatrix had a macOS version for years, and it still has a lot of Mac users.
The macOS build is now back in the pipeline: every
change produces two disk images with KDE Craft, one for Apple Silicon and one
for Intel, and they build without errors.

**Nobody has ever run them on a Mac.** I took over as maintainer recently and I
own no Apple hardware. The only check is the one the pipeline does itself: it
starts Fontmatrix from the disk image without a display, waits a minute and a
half, and looks whether the font database was written. That shows the bundle is
complete. It says nothing about how the window looks, whether fonts activate,
whether the menus are where a Mac user expects them, or whether anything works
at all once you click on it.

For that reason the disk images are **not attached to this release**. They are
not signed or notarized either, so macOS will refuse to open them until you
allow it under *System Settings → Privacy & Security*.

### Tight GitHub quotas

The pipeline is a second problem. Fontmatrix builds on GitHub Actions, on the
free runners that GitHub gives to open source projects, and the quotas for the
macOS ones are tight. Most of the macOS builds never start: the job waits for a
runner, and after about 15 minutes the system cancels it by itself.

![The Build run on GitHub Actions: every job has passed except "Build macOS (arm64)", which carries the annotations "The job was not acquired by Runner of type hosted even after multiple attempts" and "Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times."](/images/macos-runner-not-acquired.png)

The whole run is then marked as failed, although nothing is wrong with the code,
and it has to be started again by hand until a runner happens to be free. It
makes every change to the macOS side slow to check, and it is one more reason
why the project cannot carry this platform on free infrastructure alone.

### Help wanted

I cannot maintain a macOS version alone, without a Mac and without the time to
do it next to Linux and Windows. If Fontmatrix on macOS matters to you, this is
where you can help:

- **Testing.** Take a disk image from a recent
  [Build run](https://github.com/fontmatrix/fontmatrix/actions/workflows/build.yml)
  (the artifacts `fontmatrix-macos-arm64` and `fontmatrix-macos-x86_64`; GitHub
  asks you to sign in to download them), try it, and report what you see in the
  [issue tracker](https://github.com/fontmatrix/fontmatrix/issues). "It starts
  and the font list shows" is already more than is known today.
- **Code.** Fixes for what the testing finds, and somebody who would look after
  the macOS side from one release to the next.
- **Hardware.** A Mac to test on, or a self-hosted macOS runner for the
  pipeline, so that the builds no longer depend on GitHub's quotas.

Open an issue or a pull request on
[GitHub](https://github.com/fontmatrix/fontmatrix) for any of these. Signed
disk images on the release page will follow once somebody has confirmed that
they work.

## Packages

- **Flatpak:** the runtime is KDE 6.12.
- **Windows:** built with Visual Studio 2026, as KDE's own packages are now. The
  file names say `msvc2026`.

## For packagers

- No new dependencies. PoDoFo stays optional (0.10 or newer); 1.1.3 is
  recommended.
- The macOS build no longer forces i386 and installs a normal bundle through
  `KDE_INSTALL_BUNDLEDIR`.

The [full release notes](https://github.com/fontmatrix/fontmatrix/releases/tag/v1.0.2)
list every change.
