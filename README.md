👉 [Support my work via GitHub Sponsors](https://github.com/sponsors/xenodium)

# skills

General-purpose Claude Code skills.

For Emacs-specific skills, see [emacs-skills](https://github.com/xenodium/emacs-skills).

## Skills

### /firefox

Do a task in Firefox (browse, read, fill forms, click, take screenshots) via Mozilla's [firefox-mcp](https://github.com/mozilla/firefox-mcp), which runs its own Firefox with a dedicated, persistent profile. Asks once per task before changing anything. Requires the MCP server, named `firefox`, e.g. via [agent-shell](https://github.com/xenodium/agent-shell):

```elisp
(setq agent-shell-mcp-servers
      '(((name . "firefox")
         (command . "npx")
         (args . ("-y" "@mozilla/firefox-mcp@latest"
                  "--autoProfile"
                  "--pref" "remote.prefs.recommended=false"))
         (env . ()))))
```

or Claude Code: `claude mcp add --scope user firefox -- npx -y @mozilla/firefox-mcp@latest --autoProfile --pref remote.prefs.recommended=false`.

### /miniscan

Scan everything in a ScanSnap's document feeder into one cropped, upright, searchable PDF via the [miniscan](https://github.com/xenodium/miniscan) CLI, then preview it inline. Also activates when you ask to scan documents. Requires `miniscan` on `$PATH`.

### /stage-succinct-commit-message

Like `/succinct-commit-message`, but first stages the local changes that belong together (keeping anything already staged), then drafts the message for them. Leaves unrelated changes unstaged and tells you which. Doesn't commit.

### /succinct-commit-message

Draft a succinct commit message for the current changes (staged, or all local changes if nothing is staged), following the repository's existing commit style. Doesn't commit.

### /swiftui-preview

Render SwiftUI code from the current context to a PNG via `swiftc` + SwiftUI's `ImageRenderer`. Outputs the resulting image inline. Requires Swift and macOS.

### /xcode-build-simulator

Build the Xcode workspace/project under the current working directory for the iOS Simulator (generic destination). Auto-detects the workspace/project and scheme.

### /xcode-build-device

Build the Xcode workspace/project under the current working directory for a physical iOS device (generic destination). Requires a configured signing team.

### /xcode-run-simulator

Build, install, and launch the app on an iOS Simulator. Reuses an already-booted simulator if present; otherwise boots the latest available iPhone and opens `Simulator.app`.

### /xcode-run-device

Build, install, and launch the app on a wired-connected iOS device via Xcode 15+ `devicectl`. Requires a configured signing team and a trusted, paired device.

## Requirements

- The `/xcode-*` and `/swiftui-preview` skills currently run via Emacs: a running Emacs server (`M-x server-start`) and `emacsclient` on `$PATH`, plus Xcode.

## Install

Pick one of the following. Don't use both, or Claude Code will see duplicate skills.

### Any agent, via skld

[agent-skill-linker](https://github.com/xenodium/agent-skill-linker) (`skld`) symlinks the skills into every coding agent you have installed (Claude Code, Codex, Gemini CLI, Copilot CLI, Amp, OpenCode, Cursor).

```sh
git clone https://github.com/xenodium/skills
skld link skills
```

Update with `git pull` in the clone. Uninstall with `skld unlink skills`.

### Claude Code, as a plugin

```sh
claude plugin marketplace add xenodium/skills
claude plugin install skills@xenodium-skills
```

Update with `claude plugin marketplace update xenodium-skills`. Uninstall with `claude plugin uninstall skills`.
