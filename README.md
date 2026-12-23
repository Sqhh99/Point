<p align="center"><img src="docs/assets/hero.png" alt="Point" width="760"></p>

<p align="center">Select any passage and let AI explain every concept clearly.<br>A desktop app for studying, understanding concepts, and reading literature on Windows and macOS.</p>

<p align="center">
  <a href="https://github.com/Sqhh99/Point/releases">Download</a> ·
  <a href="docs/design/v0.2/README.md">Design Specs</a> ·
  <a href="AGENTS.md">Collaboration Guide</a>
</p>

## Features

- **Import and Read Documents**: Read PDF, Word (docx), and Markdown files directly inside the app.
- **Select to Ask**: Select a passage in the source document to have AI explain concepts, turn it into notes, draw diagrams (Mermaid), or answer direct questions.
- **Notes**: Insert AI responses into your notes with one click, and export notes as Markdown or a zip archive.
- **Multi-Model Support**: DeepSeek, OpenAI (GPT), Zhipu GLM, and any OpenAI-compatible API endpoint. API keys are encrypted and stored locally in the system keychain.
- **Local-First**: Your workspace is a plain local folder, with data stored inside its `.point/` directory.

### In Development (v0.1.1)

Custom title bar and a new three-column layout, Excel viewing, Region Select screenshot questions, batch questions from Marks, and infinitely branchable conversations. Below is a screenshot of the actual v0.1.1 interface.

<p align="center"><img src="docs/assets/screenshot-v0.1.1.png" alt="Point v0.1.1 interface: Marks list on the left, reading pane in the center, chat on the right" width="900"></p>

## Installation

Download the installer for your platform from [Releases](https://github.com/Sqhh99/Point/releases):

| Platform | File |
|---|---|
| Windows x64 / ARM64 | `Point-<version>-win-x64-setup.exe` / `win-arm64-setup.exe` |
| macOS Intel / Apple Silicon | `Point-<version>-mac-x64.dmg` / `mac-arm64.dmg` |

Installers are currently unsigned:

- **macOS**: On first launch, right-click the app and select "Open".
- **Windows**: When the SmartScreen dialog appears, click "More info", then "Run anyway". Installs to the current user directory by default and requires no administrator privileges.

On first use, open Settings, enter an API key for a model, and click "Test Connection" to get started.

## Local Development

Requires Node 20+ and pnpm 10.

```bash
pnpm install
pnpm dev          # Start the app
pnpm test         # Unit tests + main-process integration tests
pnpm lint && pnpm typecheck
pnpm --filter @point/desktop package   # Build installer for the current platform
```

`POINT_FAKE_LLM=1` switches to a mock model, and `POINT_USER_DATA=<dir>` points the settings directory elsewhere—both are commonly used for testing.

## Project Structure

```
packages/core     Pure TypeScript logic for model integration, document parsing, chat, and notes
apps/desktop      Electron app (main / preload / renderer)
docs/             Design specs, Work Logs, PR Records, and Code Reviews
agents/           Responsibilities and constraints for collaborating bots
```

## Versioning

`va.b.c`: bump a for major upgrades or architectural changes, b for significant feature changes or improvements, and c for bug fixes or minor refinements.
