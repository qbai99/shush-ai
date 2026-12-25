# shush-ai

Tell your macOS AI desktop apps to stop fighting over `Option+Space`.

`shush-ai` is a zero-dependency CLI utility for macOS that disables and restores global keyboard shortcuts for AI desktop applications by writing directly to their local configuration files and `UserDefaults` domains.

![shush-ai terminal demo](assets/demo.png)

## Supported Apps

| App | Bundle ID | Scope |
| --- | --- | --- |
| Claude | `com.anthropic.claudefordesktop` | Quick Entry, dictation, legacy global shortcut |
| Muse | `com.meta.endo` | Quick invoke, dictation, voice call |
| ChatGPT | `com.openai.codex` | Mini overlay (`Option+Space`), Spotlight/Notch, voice, dictation, screenshot, appshot, meetings |
| ChatGPT Classic | `com.openai.chat` | Launcher, attached launcher |
| Gemini | `com.google.GeminiMacOS` | Mini chat, full chat, appshot, screenshot, stream-to-cursor |

## Quick Start

Run directly:

```bash
curl -fsSL https://raw.githubusercontent.com/qbai99/shush-ai/main/shush-ai | python3 - mute
```

Or install to `PATH`:

```bash
curl -fsSL https://raw.githubusercontent.com/qbai99/shush-ai/main/shush-ai -o /usr/local/bin/shush-ai && chmod +x /usr/local/bin/shush-ai
```

## Usage

```bash
shush-ai status     # Inspect current global shortcut state
shush-ai mute       # Back up existing config and disable global shortcuts
shush-ai restore    # Restore backed-up shortcut config
```

Options:
- `--dry-run`: Print planned changes without modifying files or preferences.
- `--no-restart`: Update configuration without restarting running apps.
- `--apps <list>`: Comma-separated subset of `claude`, `muse`, `chatgpt`, `chatgpt-classic`, `gemini`.

## How It Works

- On first mute per app, original shortcut values are saved to `~/.config/shush-ai/backup.json`.
- Only shortcut-related keys are modified; authentication state, chat history, MCP server configs, and in-app bindings are left untouched.
- Does not require macOS Accessibility permissions.

## Requirements

- macOS with system `python3`

## License

MIT
