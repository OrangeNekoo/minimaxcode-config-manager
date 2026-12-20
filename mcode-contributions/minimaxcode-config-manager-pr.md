Adds the MiniMax Code Config Manager Mini App, which selects, encrypts, backs up, and previews restores of local user-level MiniMax Code configuration: model providers and models, default model preferences, user MCP servers, and personal `AGENTS.md` rules. Backups that include model API keys, MCP servers, or personal rules are always encrypted with AES-256-GCM, and imports show a per-item diff before anything is written.

## Tested environment and results

- Windows 11 x64; MiniMax Code desktop 3.1.26.252; Node.js v24.22.2; Python 3 (Anaconda `normal` environment) with PyYAML, cryptography, and tkinter.
- 17/17 unit tests pass: `python -I -B tests/test_core.py` (isolated temporary directories and a generated test secret; no real configuration is touched).
- The dashboard was served from the package with a synthetic profile and exercised in headless Chromium: the export tab listed 6 categories / 11 items with 7 non-sensitive items selected by default; the import tab rendered its file-picker view.

## Not verified

- Native Tk file and recovery-key dialogs, real MiniMax Code Desktop window interaction, encrypted export/import round-trips on macOS and Linux, and failure/rollback paths were not exercised in this session.

## Validation

- `node scripts/validate.mjs plugins/orangenekoo/minimaxcode-config-manager`: OK, 0 errors, 0 warnings.
- `node scripts/validate.mjs` (repository-wide): exit 0.
- `npm test`: 113/117 pass on this Windows host; the 2 failures are the repository symlink-creation tests (`test/files.test.mjs`) hitting `EPERM` because Windows Developer Mode is not enabled. Unrelated to this package.

## Access and minimum client version

- No permissions, `engines` bound, Agent, session, tool, Connector, device, host-navigation, or file-handler declarations are used; `miniapp/miniapp.json` declares none.
- The Node entry spawns one local Python helper (`miniapp/node/bridge.py`) that reads and writes the active profile user-level `config.yaml`, `mcp.json`, and `AGENTS.md`. The README `## Data & access` section states which files are read and written and how the profile directory is located (Host-injected data/package path walking up to the nearest `.minimax*` directory, or the `MINIMAX_DATA_DIR` / `MAVIS_DATA_DIR` environment variables); this relies on an unspecified on-disk layout.
- No new feature with a raised minimum client version is declared.
- README screenshots (`docs/screenshots/export.png`, `docs/screenshots/import.png`) use synthetic demo data.

<details><summary>Written by DeepSeek-Flash</summary>

## Package summary

- Package path: `plugins/orangenekoo/minimaxcode-config-manager/` (plugin ID `minimaxcode-config-manager`, version 1.0.2, category `Productivity`).
- Capabilities: Mini App payload only (`miniapp/client` + `miniapp/node`), plus bilingual README, `LICENSE` (Apache-2.0), tests, two README screenshots, and a bilingual `catalog.json` entry. Root README tables are left to the refresh workflow.
- Export tab: choose items with encryption on by default; sensitive items cannot be exported in plaintext; encrypted exports use AES-256-GCM with a fresh random 256-bit key and 96-bit nonce and show the one-time recovery key in a native dialog.
- Import tab: validates a `.mcodebackup` file (native masked key prompt when encrypted), shows per-item diff status (new / conflict / unchanged / unavailable), and writes through atomic replacement with an encrypted local rollback copy (DPAPI / Keychain / Secret Service).
- Source layout: `miniapp/node/core.py` (strict whitelist parsing and pack/unpack), `storage.py` (diff, merge, atomic commit, rollback vault), `bridge.py` (JSON-lines worker and Tk dialogs), `server.mjs` (loopback HTTP server and worker lifecycle), `miniapp/client/*` (dashboard UI).
- READMEs: `README.md` (English) and `README.zh-CN.md` (Simplified Chinese), linked at the top, with Mermaid flowcharts, usage instructions, `## Tested environment`, `## Data & access`, and the Apache-2.0 license at the bottom.

</details>
