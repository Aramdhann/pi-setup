# Personal Pi setup

Portable snapshot of this laptop's **global Pi configuration**. Restore instructions: [SETUP.md](SETUP.md).

This is a configuration backup, **not an installable Pi package**. Clone it and follow SETUP.md; do not run `pi install` on this repository.

## Contents

- `config/pi-agent/settings.json`: existing display/model preferences; ten package sources, with npm tracking `latest` and captured Git commits retained as release-resolution fallbacks.
- `config/pi-agent/extensions/pi-rtk-optimizer/config.json`: current RTK extension options.
- `config/pi-agent/AGENTS.md`: global lean-ctx tool routing and RTK instructions, restored to `~/.pi/agent/AGENTS.md`.
- `config/pi-agent/extensions/pi-lean-ctx/config.json`: additive mode, embedded MCP enabled, lean tool profile, shell routing disabled.
- [`knowledge/lean-ctx.md`](knowledge/lean-ctx.md): current context setup, billion-context removal, maintenance, and security limits.
- `config/pi-agent/pi-droid-styling.json`: saved styling preferences (no matching standalone styling extension was found; may be inactive).
- `config/pi-agent/models.example.json`: custom 9router model definitions, with endpoint and credential replaced by placeholders.
- `skills/context7-mcp/SKILL.md`: manually installed documentation-lookup guidance.
- `skills/karpathy-guidelines/SKILL.md`: upstream skill from https://github.com/multica-ai/andrej-karpathy-skills at commit `2c606141936f1eeef17fa3043a72095b4765b9c2` (declares MIT license).
- `skills/global/`: snapshots of standalone global skills `find-skills`, `migrate-radix-to-base`, and `shadcn`; inventory and refresh instructions in [`skills/global/README.md`](skills/global/README.md). `context7-mcp` and `karpathy-guidelines` are already tracked at top level. Package-provided skills stay package-managed.

Ponytail and other package-provided skills/extensions come from configured packages, not copied dependency trees. Standalone global skills from `~/.agents/skills/` are snapshotted separately under `skills/global/` to make updates and reviews easy without duplicating package-provided skills. No custom global prompt templates, custom themes, or standalone extension source files were found. Global `AGENTS.md` is now captured; the previous snapshot's absence note is obsolete. No `SYSTEM.md`, `APPEND_SYSTEM.md`, or keybindings file was captured.

## Installed inventory

| Resource | Captured version / revision |
| --- | --- |
| Pi (`@earendil-works/pi-coding-agent`) | `1.9.1` (release manifest) |
| Node.js | `22.22.0` (historical capture; not rechecked) |
| npm | `10.9.4` (historical capture; not rechecked) |
| RTK binary | `0.46.0` (historical capture; not rechecked) |
| Ponytail | `14f133a35df6c6e629faaec19135c0aa79d05665` |
| pi-rtk-optimizer | `d155d253cb2f1358e34e717d47a82ebccb08cb8e` |
| @ff-labs/pi-fff | `0.11.0` |
| @upstash/context7-pi | `0.2.0` |
| @narumitw/pi-usage | `0.71.1` |
| pi-web-access | `0.48.0` |
| pi-cc-extensions | `9c06da222662a84b6cfafe8c33ef9bef6871b943` |
| cc-safety-net | `2.9.4` |
| anti-slop | `aff9f88931fd0b168d4d350e6a94c17cd9682c7e` |
| pi-lean-ctx | `3.12.17` |
| lean-ctx binary | `3.12.17` |

Default restore targets **latest stable compatible releases**, not these captured versions. npm sources use `@latest`; verify that upstream marks a stable release as latest. Git commits remain fallback references until a stable release tag is verified during restore; do not treat an unpinned default branch as stable. See [SETUP.md](SETUP.md#version-policy-latest-stable) for release resolution and compatibility exceptions. Live laptop settings were not changed.

## Context setup

lean-ctx replaces the previously captured billion-context integration. `billion-context` is no longer declared in global Pi settings; do not restore it alongside lean-ctx. The leftover local npm directory is not an enabled package declaration. See [`knowledge/lean-ctx.md`](knowledge/lean-ctx.md) for configuration, global AGENTS.md, and verification details.

## New packages

- **pi-web-access** adds `web_search`, `source_check`, `fetch_content`, and `get_search_content` for web research and URL/PDF/video/GitHub content retrieval. Keyless search is available through Exa MCP; optional provider credentials belong in private local configuration, never this repository.
- **pi-cc-extensions** adds Claude Code-style tool output, rich diffs, a custom footer, `/ccstyle` settings, `/context` inspection, session references, and bundled CC Dark/CC Light themes. It can display quota information from `@narumitw/pi-usage`.

- **cc-safety-net** checks Pi tool calls to block destructive commands and secret-file access before execution. `/cc-safety-net` provides help with blocks, rules, and diagnostics. It is not a sandbox: it does not contain processes, set filesystem permissions, or monitor network egress. No Safety Net policy or logs are included in this snapshot.

- **anti-slop** includes these six previously captured skills: `antislop` (core), `antislop-ui`, `antislop-copywriting`, `antislop-human`, `antislop-layoutmobile`, and `antislop-code`. They cover UI, prose, accessibility, responsive layout, and code-comment hygiene. These are behavioral guidance, not runtime enforcement; use `/skill:antislop` explicitly when needed. UI direction still comes from your own `DESIGN.md` or brand brief. No separate antislop mode preference is included in this snapshot.

Neither `~/.pi/agent/web-search.json` nor `~/.pi/agent/pi-cc-extensions.json` existed when these packages were captured; no package-specific preferences were copied. Configure them locally if needed. The older `pi-droid-styling.json` remains a separate, potentially inactive preference file.

## Security and limits

Never commit credentials, `auth.json`, real `models.json`, `models-store.json`, shell profiles, private endpoints, session transcripts, logs, caches, or databases. `.gitignore` is a guardrail, not a secret scanner. Review every update before pushing, including Markdown and JSON files.

This is a manual snapshot, not automatic synchronization. After changing Pi setup, update relevant files, captured inventory, and verified Git release references deliberately, review diff, then commit and push. Project-local Pi settings, external MCP client configs, provider server deployments, shell setup, and machine-wide tools are outside this backup. Configure provider authentication separately on each device.

Skills are behavioral guidance, not enforcement. Installing Ponytail does not prove it will be active automatically in every future session; inspect startup state or explicitly invoke `/skill:ponytail`. Karpathy is available through `/skill:karpathy-guidelines`.
