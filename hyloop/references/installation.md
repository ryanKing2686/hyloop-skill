# Installing HyLoop for a local Mac assistant

The 0.2.4 universal connector targets macOS 12 or later on Intel and Apple silicon. Versions 0.2.2 and 0.2.3 target macOS 14 or later. The assistant must run local commands on that Mac, and may have separate system requirements. HyLoop on iPhone requires iOS 18 or later. Four-digit approval requires a phone with the **Connect to Mac** page and pairing protocol 3. Matching app and connector version numbers are unnecessary. No models are required for pairing.

Before a new install, check `sw_vers -productVersion` and `uname -m` on the Mac. For macOS 12–13 use the 0.2.4 universal package. If only an older release is available, explain the version requirement without starting a phone attempt. For an architecture error, use `file` on the installed executable and locate the universal package. A working existing installation can stay in place. Never remove a pairing for an OS, architecture, or network issue.

Use the host's native skill installer/importer when available. Install the entire `hyloop/` folder, not just SKILL.md. Resolve the absolute installed root and invoke its `scripts/hyloop` directly; adding it to PATH or copying it into `~/.local/bin` is unnecessary.

- **Codex:** use its provided Skill installer and the configured skill root. The existing local integration uses `$CODEX_HOME/skills/hyloop` (default `~/.codex/skills/hyloop`); respect a host that reports a different supported root. Do not install duplicate copies into several roots.
- **Claude Code:** personal filesystem skills use `~/.claude/skills/hyloop`; a project-scoped install can use `.claude/skills/hyloop` when that scope is requested.
- **Claude Desktop / Cowork:** use that application's native Skill import/install flow. A Claude Code filesystem directory is not proof the Desktop host loaded the Skill. Confirm both Skill discovery and the desktop bridge's ability to execute the native connector on the Mac. Uploading a Skill ZIP to a cloud runtime alone cannot reach the phone.
- **Other local hosts:** use the host's documented Skill location/import mechanism; do not guess a home-directory location or request broad home access when a specific destination suffices.

Inspect the selected package and its manifest before running it. A package checksum detects mismatch; it does not certify the publisher or make a prebuilt binary fully auditable. Do not suppress macOS security controls. Existing local modifications or unknown files must not be overwritten indiscriminately; use the native updater or stage and compare the selected files. Preserve Keychain and private memory outside the skill package.

The bundled connector is ad-hoc signed. Replacing an older executable may cause macOS to deny access to its saved pairing even though the entry and data format are retained. An isolated old-to-new executable check reproduced this; do not promise a seamless update to an already paired Mac. Keep a working installation until the user is ready to update. If the updated tool reports a Keychain error, follow the existing explicit reconnect recovery in SKILL.md; never delete the old pairing automatically.

After installation run, with the actual installed absolute path:

```sh
"/ABSOLUTE/INSTALLED/hyloop/scripts/hyloop" --version
"/ABSOLUTE/INSTALLED/hyloop/scripts/hyloop" doctor
```

For automatic phone requests verify connector 0.2.3+, `automaticApprovalRequest: true`, `stagedConnection: true`, `pairingProtocol: 3` and `phoneApprovalPairing: true`. On 0.2.2 the separate wait call is required to show phone approval. Keep working installations and pairings. A missing binary means a source checkout or incomplete package: obtain the matching release package or build the connector from the HyLoop source with Swift 6; never claim that merely copying Markdown installed the tool. Core `doctor` does not read Keychain or phone data and does not prove permission to discover the LAN.

Then follow **Install and connect an iPhone** in SKILL.md. The existing four-digit iPhone page starts accepting requests when opened. Leave its connection options alone while it is waiting. For a stalled installation on 0.2.2, update the connector along with the instructions when the user wants to upgrade. Updating just the text leaves the old two-step behavior in place. Do not register MCP or launch digital-self analysis merely because the user requested installation and pairing. Report the installation path, tool readiness, and actual phone connection result separately.

References: [Claude Code filesystem skills](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview), [Claude custom Skill import](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills).
