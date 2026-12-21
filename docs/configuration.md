# Configuration

Where Pawse stores settings.json, the mood log and custom dog clips on macOS and Windows, with every setting key, its default and its allowed range.

## Where files live

Pawse uses the Tauri app config directory for its identifier `com.anishfyi.pawse`:

- macOS: `~/Library/Application Support/com.anishfyi.pawse/`
- Windows: `%APPDATA%\com.anishfyi.pawse\`

Files in that folder:

- `settings.json`: your settings, pretty-printed JSON.
- `moods.jsonl`: one JSON object per finished break.
- `dogclips/`: optional custom clips. See [Custom dog](custom-dog.md).

## settings.json

Pawse writes the file on first launch and every time you press **Save**. You can edit it by hand while Pawse is not running. A missing or unparseable file falls back to defaults, and missing keys take their default.

```json
{
  "interval_minutes": 45,
  "fixed_times": [],
  "break_seconds": 30,
  "messages": ["Hey Hooman, take a break, you have been working really hard"],
  "allow_escape": true,
  "escape_hold_seconds": 3,
  "sound": true,
  "dog_name": "Biscuit",
  "coat": "golden",
  "dog_style": "auto",
  "autostart": false
}
```

The example shows one message for brevity. The default file lists three, with emoji.

### Keys

- `interval_minutes`: default 45, clamped to 1 to 720.
- `fixed_times`: list of `"HH:MM"` 24-hour strings, default empty. When at least one parses, they replace the interval. If none parse, the interval is used.
- `break_seconds`: default 30, clamped to 5 to 600.
- `messages`: list of strings, default three built-in messages. Blank entries are removed; an empty list restores the defaults.
- `allow_escape`: default true. False disables the ESC skip.
- `escape_hold_seconds`: default 3, clamped to 1 to 10.
- `sound`: default true.
- `dog_name`: default `"Biscuit"`. Trimmed; empty becomes Biscuit.
- `coat`: default `"golden"`. The Control Panel offers `golden`, `cream`, `red`, `chocolate`, or a hex colour such as `#d59a52`.
- `dog_style`: `"auto"`, `"video"` or `"3d"`. Any other value becomes `auto`.
- `autostart`: default false. Saving from the Control Panel enables or disables launch at login to match.

## moods.jsonl

Each finished break appends a line like this:

```json
{"ts":"2026-07-07T10:30:12+05:30","mood":"happy"}
```

`mood` is `happy`, `meh` (the "Not really" answer) or `skipped`. The Control Panel reads the most recent entries only. The file is never sent anywhere.

## Resetting

Quit Pawse and delete `settings.json` to return to defaults. Delete `moods.jsonl` to clear the mood log.
