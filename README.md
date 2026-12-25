# shush-ai

> Shush, AI apps. One-click CLI to mute (and restore) annoying global hotkeys across macOS AI desktop apps.

Every AI desktop app wants `Option + Space`, double-tap `Option`, `Fn`, or screenshot chords. **shush-ai** silences them all in one command — zero dependencies, no Accessibility permissions, and fully reversible.

## Supported Apps

| App | Muted Global Hotkeys |
| --- | --- |
| **Claude** | Quick Entry, dictation, legacy global shortcut |
| **Muse** | Quick invoke, dictation, voice call |
| **ChatGPT** | Spotlight/Notch, voice, dictation, screenshot, appshot |
| **ChatGPT Classic** | Launcher & attached launcher |
| **Gemini** | Mini chat, full chat, appshot, screenshot, stream-to-cursor |

## Quick Start

Run directly without cloning:

```bash
curl -fsSL https://raw.githubusercontent.com/qbai99/shush-ai/main/shush-ai | python3 - mute
```

Or install as a CLI command:

```bash
curl -fsSL https://raw.githubusercontent.com/qbai99/shush-ai/main/shush-ai -o /usr/local/bin/shush-ai && chmod +x /usr/local/bin/shush-ai
```

## Usage

```bash
# Check current shortcut status
shush-ai status

# Backup & mute all global shortcuts (restarts running apps)
shush-ai mute

# Restore your original shortcuts
shush-ai restore
```

Useful flags:
- `--dry-run` — preview changes without modifying anything
- `--no-restart` — update configs without restarting running apps
- `--apps claude,gemini` — target specific apps (`claude`, `muse`, `chatgpt`, `chatgpt-classic`, `gemini`)

## Safety

- Automatically backs up your original settings to `~/.config/shush-ai/backup.json` before the first mute.
- Only touches shortcut keys — logins, chats, MCP servers, and in-app shortcuts are never modified.

## Requirements

- macOS with built-in `python3` (no third-party packages required)

## License

MIT
