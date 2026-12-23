# N-audio Control

N-audio Control switches the amplifiers and cabinets of an N-audio 8X7 or 4X4 from your Mac or Windows PC, with or
without the 8CH or 4CH FX-Loop extension. It runs as a standalone app and as a plugin: CLAP, VST3, Audio Unit or AAX
on macOS, CLAP or VST3 on Windows. It is free software from hillsidestudio.io.

![N-audio Control: the 8X7 with the 8CH FX-Loop unit and the PRESETS unit](docs/img/8x7-fx.png)

The window is drawn after the front panels of the units. Click a cabinet, then an amplifier, and N-audio Control
sends the MIDI messages to the switcher. A PRESETS unit below the switcher keeps 99 named presets for each model.

![The 4X4](docs/img/4x4.png)

## What it does

- The app and the plugins show the same panel and share one set of presets and settings.
- MIDI goes directly to the port chosen in SETUP, so no MIDI routing is needed in the DAW. The plugin passes audio
  through unchanged and works on any mono or stereo track.
- The 8X7 and the 4X4 each have their own presets, name tapes, MIDI channel and settings.
- With the FX-Loop extension, the loop of each amplifier can be switched and is stored with the preset.
- The cabinet is sent before the amplifier, and the attenuator state before each amplifier.
- Presets can be stored, named, renamed, cleared, exported and imported. The app asks before unsaved changes are lost.
- Two or three cabinets in parallel are recalled from presets stored on the unit; the app takes you through storing
  them there.
- When the app refuses an action or cannot send, the display says why for 2.5 seconds.
- Starting the app, switching the model or opening a DAW session sends nothing.
- Only one window is active at a time: the app or one plugin window, in any host. The others show ALREADY OPEN and
  where the active one is, and send nothing. A click on the display of a waiting window makes it the active one.
- When a newer version is released, a notice with a download link appears on the switcher. The check can be switched
  off in SETUP; the User Manual lists exactly what it sends.

## What's new

Version 0.2.0 makes one window the active one, lets you take over with a click, and uses much less processor time and
memory. The details are in [CHANGELOG.md](CHANGELOG.md).

## Download

The current version is on the [Releases page](../../releases/latest).

| Platform | Download | Status |
|---|---|---|
| macOS 11 or later (Apple silicon and Intel) | `N-audio-Control-<version>.dmg`, which holds `Install N-audio Control.pkg` | available |
| Windows 10 or 11, 64-bit (x64) | `N-audio-Control-<version>-Windows-x64-Setup.exe`, also in a zip with `Read Me First.txt` | available |

The macOS installer and disk image are signed and notarized. The Windows installer is not code-signed: if SmartScreen
shows "Windows protected your PC", click **More info**, then **Run anyway**.

## Requirements

- macOS 11 Big Sur or later, on a Mac with Apple silicon or an Intel processor, or Windows 10 or 11, 64-bit (x64)
- An N-audio 8X7 or 4X4, and a MIDI interface with its output connected to the switcher's MIDI IN
- For the plugin: on macOS a host for CLAP, VST3 or Audio Unit effects, or Pro Tools (AAX); on Windows a host for
  CLAP or VST3 effects (there is no AAX or Audio Unit version for Windows)

## Install on macOS

1. Download the `.dmg` from the [Releases page](../../releases/latest) and open it.
2. Double-click **Install N-audio Control.pkg** and follow the installer. On the **Customize** step, untick the parts
   you do not need:

   | Part | Installed to |
   |---|---|
   | Application | `/Applications` |
   | CLAP | `/Library/Audio/Plug-Ins/CLAP` |
   | VST3 | `/Library/Audio/Plug-Ins/VST3` |
   | Audio Unit | `/Library/Audio/Plug-Ins/Components` |
   | AAX | `/Library/Application Support/Avid/Audio/Plug-Ins` |

3. Start **N-audio Control**, click **SETUP** and choose the MIDI output port and channel of your switcher.
4. Restart your DAW, or rescan its plugins, to use the plugin.

To uninstall, delete the parts from the folders above. The User Manual gives the details and the `pkgutil --forget`
commands.

## Install on Windows

1. Download the Setup file (or the zip) from the [Releases page](../../releases/latest) and run it. Windows asks for
   administrator rights.
2. Accept the licence and choose the parts; all are selected:

   | Part | Installed to |
   |---|---|
   | Program | `C:\Program Files\N-audio Control`, with a Start menu shortcut |
   | VST3 | `C:\Program Files\Common Files\VST3` |
   | CLAP | `C:\Program Files\Common Files\CLAP` |

3. Start **N-audio Control** from the Start menu, click **SETUP** and choose the MIDI output port and channel.
4. Restart your DAW, or rescan its plugins, to use the plugin.

To uninstall, use **Settings > Apps > Installed apps**. Presets and settings stay in `%APPDATA%\N-audio Control`.

## Documentation

- [Quick Start Guide](docs/quick-start.pdf), two pages: installing, setting up and the first preset.
- [User Manual](docs/manual.pdf): the app and the plugin in full, with the display messages, troubleshooting and the
  MIDI implementation.

HTML versions of both are in the `docs` folder, for viewing on your own computer.

## Licence

N-audio Control is free. In short:

- You may use it free of charge on computers you own or control.
- You may pass it on free of charge, as the complete, unmodified installer or disk image with its licence.
- It may not be sold, rented or offered for payment, alone or bundled. Nothing from it may be used in a commercial
  product or service without written permission.
- It comes without any warranty.

The full text is in [LICENSE](LICENSE). The licences of the open-source fonts and libraries in the app are in
`NOTICES.txt` on the disk image and inside the app (macOS) or in the program folder (Windows).

## Trademarks

N-audio, the N-audio logo, 8X7 and 4X4 belong to N-audio. They are used here to show which hardware this software
controls. N-audio Control is an independent product; it is not made or endorsed by N-audio. Other product names are
trademarks of their owners.

## Contact

N-audio Control is made by hillsidestudio.io. For questions and bug reports, open an issue on the
[Issues page](https://github.com/aftec1570/N-audio-Control/issues).
