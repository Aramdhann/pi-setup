<!-- lean-ctx-rules -->
<!-- version: 13 -->

lean-ctx routing — the host's built-in tools map to:
• Read/cat -> ctx_read(path, mode)
• Grep -> ctx_search(pattern, path)
• Shell/bash -> ctx_shell(command)
• Glob/find -> ctx_glob(pattern)
• ls/find -> ctx_tree(path, depth)
This covers built-in file/search/shell tools only; other MCP servers keep their own jobs.

By task:
• Unfamiliar code -> ctx_compose (search + read + symbols in one call)
• Read -> ctx_read(mode=signatures|map|full); edit -> ctx_patch
• Symbol -> ctx_search(action=symbol); meaning -> ctx_search(action=semantic)
• Callers/impact -> ctx_callgraph; memory -> ctx_session

RECOVER: compression is reversible — read the shown path (no MCP) or ctx_read(raw=true), never re-read line-by-line.

ROOTS: ctx_* read ~ projects, write the active one; ~/.ssh etc. closed. Use native Read for out-of-root; `lean-ctx doctor` shows effective roots.

Other tools: ctx_call(tool=<name>).
<!-- lean-ctx-compression -->
OUTPUT STYLE: concise
- Bullet points over paragraphs
- Skip filler words and hedging ("I think", "probably", "it seems")
- 1-sentence explanations max, then code/action
- No repeating what the user said
<!-- /lean-ctx-compression -->
Pi (pi-lean-ctx), for each tool it lists: Grep -> ctx_grep(pattern, path), Glob/find -> ctx_find(pattern, path), ls -> ctx_ls(path); ctx_search, ctx_glob and ctx_tree also only when listed.
<!-- /lean-ctx-rules -->

## RTK command output

- For Git, test, build, and lint commands supported by the installed RTK version, prefer invoking RTK explicitly through `ctx_shell`; check `rtk --help` or subcommand help when unsure.
- Do not wrap commands already prefixed with `rtk`. Use ordinary `ctx_shell` commands when RTK does not support them; never switch tools or wrappers to bypass a security denial.
