# devkit

PowerShell installer for Cursor and VSCode -- opinionated settings, extensions, and color palette for a fresh Windows setup.

## Quick Start

```powershell
# Install Cursor only
.\install.ps1 -Editor Cursor

# Install VSCode only
.\install.ps1 -Editor VSCode

# Install both
.\install.ps1 -Editor Cursor,VSCode

# Cursor with a WSL terminal and Claude Code
.\install.ps1 -Editor Cursor -WslDistro Ubuntu
```

## Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `-Editor` | (required) | `Cursor`, `VSCode`, or both |
| `-WindowsUser` | current user | Windows username |
| `-Theme` | `"Tokyo Night Light"` | Color theme |
| `-WslDistro` | `""` | WSL distro name; turns on the WSL and Claude Code setup below |
| `-WslNodePath` | looked up in the distro | Path to `node` inside the distro |
| `-WslClaudePath` | looked up in the distro | Path to `claude` inside the distro |
| `-SpeechLanguage` | `""` | VSCode voice language, for example `es-MX` |
| `-ColorEditor` | `#e8e3d8` | Editor background |
| `-ColorSidebar` | `#ddd8cc` | Sidebar background |
| `-ColorActivityBar` | `#ccc8bc` | Activity bar background |
| `-ColorStatusBar` | `#4a8fa3` | Status bar |
| `-ColorTitleBar` | `#ddd8cc` | Title bar |
| `-ColorTerminalBg` | `#f0ece0` | Terminal background |
| `-ColorTabActive` | `""` | Active tab |
| `-ColorTabInactive` | `""` | Inactive tab |
| `-ColorScrollbar` | `#00000040` | Scrollbar |
| `-ColorScrollbarHover` | `#00000060` | Scrollbar hover |
| `-ColorScrollbarActive` | `#00000080` | Scrollbar active |

## WSL and Claude Code

Nothing in this section happens unless `-WslDistro` is given. With it:

- Both editors open `<distro> (WSL)` as the default Windows terminal instead of `PowerShell`. The distro must already be installed.
- Cursor also gets the `anthropic.claude-code` extension, the `claudeCode.*` settings, and the `claudeCodeChat.wsl.*` settings pointing at the distro.
- The `node` and `claude` paths are asked from the distro itself (`wsl.exe -d <distro> -- bash -lic "command -v node"`). If one is not found, the script warns and leaves that setting out; pass `-WslNodePath` or `-WslClaudePath` to set it by hand.

## Extensions

**Cursor** (24 extensions):
Git tools (GitLens, etc.), Remote (SSH, WSL, Containers), Languages (Go, Rust, Python, TypeScript), DevOps (Terraform, Docker, Kubernetes, Makefile), Productivity (Error Lens, Spell Checker, Material Icons), Theme (Tokyo Night). Also uninstalls bundled Google Gemini/Cloud extensions.

**VSCode** (14 extensions):
Remote (SSH, WSL, Containers), Languages (Go, Rust, TypeScript), DevOps (Terraform), Productivity (Error Lens, Spell Checker, Material Icons), plus Spanish speech extensions.

## Defaults

- **Font:** JetBrains Mono with Cascadia Code fallback, ligatures enabled
- **Terraform:** `*.hcl` files open as Terraform in both editors
- **Color palette:** Warm parchment tones -- pass `""` to any color parameter to use theme defaults instead

## Prerequisites

- Windows 10 1709+ or Windows 11
- [winget](https://learn.microsoft.com/en-us/windows/package-manager/winget/) installed
- Restart the editor after the first run to activate extensions and settings

## License

MIT
