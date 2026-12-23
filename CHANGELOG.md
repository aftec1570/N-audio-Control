# Changes

## 0.2.0 (December 2026)

### One active window at a time

- Only one N-audio Control window is active at a time: the standalone app or one plugin window, in any host and any
  format, for the same user account. Only the active one opens the MIDI port and sends.
- Every other window is passive. Its display shows ALREADY OPEN and, on the second line, where the active one is:
  IN followed by the host's name, ON ANOTHER TRACK, or IN THE STANDALONE. The port line reads NO PORT: NOT ACTIVE. Presets,
  names and settings are still shared by all windows.
- Click the display of a passive window to take over. It becomes active at once and starts in the NOT SENT state, so
  nothing is sent until you click a key or choose a preset. The window that was active turns passive and sends nothing
  more.
- When the active window is removed or its app or host quits, an open passive window becomes active by itself within half a
  second.
- A plugin instance asks to become active only when its window is first opened. Plugin scans and instances whose window
  was never opened do not open the MIDI port.
- This also helps with hosts that keep a deleted plugin alive, such as Ableton Live (for undo) and Pro Tools (inactive
  tracks): click the display of the window you want to use.

### Faster and lighter

- Much lower processor load and memory use while the window is idle, hidden or minimised.
- The plugin window opens again faster.
- Smoother resizing: the panel follows the grip at once and is drawn sharp when you let go.
- Faster start when a settings or preset file is damaged.

### Stability

- Safer saving when the app quits, and when Windows logs off or shuts down.
- The Windows installer can update while the app runs: it offers to close the app first.
- When the screen changes (another monitor, resolution or scaling), the window is fitted to the new screen.
- A settings file that another program holds for a moment is no longer reported as damaged.
- A damaged file is backed up only once, however often the app starts.
- Unknown command-line arguments, which some launchers add, are ignored.

## 0.1.0 (December 2026)

First release, for macOS and Windows.
