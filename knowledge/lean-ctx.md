# lean-ctx and global agent instructions

## Captured state

- `pi-lean-ctx@3.12.17` is declared in global Pi settings. The local `lean-ctx` binary reports `3.12.17`.
- `billion-context` is absent from global package declarations. An npm directory remains locally, but its presence alone does not enable the Pi integration. Do not restore the older billion-context declaration or legacy `billion-context-pi` integration alongside this setup.
- `config/pi-agent/AGENTS.md` snapshots `~/.pi/agent/AGENTS.md`. It contains lean-ctx routing guidance (managed block version 13), concise-output rules, and explicit RTK guidance.
- `config/pi-agent/extensions/pi-lean-ctx/config.json` captures `mode: additive`, `enableMcp: true`, `toolProfile: lean`, and `routeShell: false`.

Additive mode preserves native Pi tools alongside `ctx_*`; shell routing is not forced. The embedded MCP bridge supplies caching and advanced tools. Only call tools actually advertised in the session. The AGENTS.md routing block is guidance, not a security boundary or proof that every named tool exists.

## Version policy

Restore the latest stable compatible lean-ctx engine and `pi-lean-ctx` integration. Captured `3.12.17` records the inspected setup, not a mandatory version. The repository's npm declaration uses `@latest`; confirm the dist-tag is stable and check engine/integration compatibility before installing. Avoid prereleases unless explicitly requested. Document any compatibility pin and obtain approval rather than silently downgrading. See SETUP.md for the shared policy, including stable Git release selection.

## Restore and maintain

1. Install the latest stable compatible lean-ctx binary separately; the Pi npm package is the integration, not the engine. See SETUP.md.
2. Restore the extension config and merge the global AGENTS.md after backing up existing files. Keep unrelated instructions and avoid duplicate lean-ctx blocks or RTK sections.
3. Review project-local Pi settings and standalone extensions for another context compressor. Global package removal does not prove project-local integrations are absent.
4. Start a new Pi session, inspect `/lean-ctx`, and run `lean-ctx doctor` in your terminal. Use `lean-ctx verify-cache` for the documented cache self-test; no workload-level savings are implied.
5. When updating, review resolved package versions, the extension config, and the AGENTS.md together. Refresh this snapshot deliberately; do not copy MCP schema caches, databases, sessions, or backup files.

## RTK and shell restrictions

Global AGENTS.md requests explicit RTK for supported Git, test, build, and lint commands through `ctx_shell`. Check RTK subcommand support first; do not double-wrap commands already prefixed with `rtk`.

lean-ctx has its own engine configuration and shell allowlist. These are not captured here. A rejected command must not be retried through another shell tool or wrapper to bypass the restriction. Review effective roots and policy with `lean-ctx doctor`; ask the user to approve any policy change in their own terminal.

During this refresh, `ctx_shell` rejected a version-check pipeline because `pi` was not allowlisted. The pipeline did not run and was not retried through another tool. Installed package manifests and the separate lean-ctx version result were used instead; full restore and interactive checks remain unverified.
