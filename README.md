# shush-ai

> Shush, AI apps! One-click CLI to mute (and restore) annoying global summon, dictation, screenshot, and voice hotkeys across macOS AI desktop apps.

Zero dependencies — uses only macOS built-in `python3`, `defaults`, and `osascript`. No Accessibility permissions or fragile UI scripting required.

## Supported Apps

| App | Bundle ID | What gets muted |
| --- | --- | --- |
| **Claude** | `com.anthropic.claudefordesktop` | Quick Entry (`quickEntryShortcut`), dictation (`dictationShortcut`, `quickEntryDictationShortcut`), legacy quick entry & `globalShortcut` |
| **Muse** | `com.meta.endo` | Quick invoke (`endo_hotkey_binding`, `endo_vanilla_quick_invoke_binding`), dictation (`endo_dictation_key`, `endo_vanilla_dictation_toggle_key`), voice call (`endo_voice_call_shortcut`) |
| **ChatGPT** | `com.openai.codex` | All 9 OS-global commands in `~/.codex/keybindings.json` (`spotlightSearch`, `toggleNotch`, `notchVoice`, `screenshotToCurrentChat`, `screenshotToNewChat`, `dictateToDot`, `globalDictationHold`, `globalDictationSingleTap`, `realtimeVoice`) + appshot/dictation hotkeys in `~/.codex/.codex-global-state.json` |
| **ChatGPT Classic** | `com.openai.chat` | `KeyboardShortcuts_toggleLauncher` & `KeyboardShortcuts_toggleAttachedLauncher` |
| **Gemini** | `com.google.GeminiMacOS` | All 7 global shortcut modes in `com.google.GeminiMacOS.shareddata` (mini chat, full chat, appshot, screenshot full chat, and stream-to-cursor) |

## Usage

```bash
# 1. Inspect current shortcut status across all supported apps
./shush-ai status

# 2. Preview what would be changed (no files modified)
./shush-ai mute --dry-run

# 3. Backup original settings and mute all global shortcuts (restarts running apps)
./shush-ai mute

# 4. Mute without restarting running apps
./shush-ai mute --no-restart

# 5. Mute only specific apps
./shush-ai mute --apps claude,gemini

# 6. Restore your original shortcuts from backup
./shush-ai restore
```

## Safety & Reversibility

- Before muting any app for the first time, its original shortcut keys are backed up to `~/.config/shush-ai/backup.json`.
- Running `mute` multiple times will **not** overwrite your original backup.
- Only shortcut-related keys are touched — login sessions, chat history, MCP server configs, and in-app keybindings remain untouched.

## License

MIT
