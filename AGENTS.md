# Vaelcode Agents

- Follow the global `neotales-workflow` and `blood` skills.
- **Language rule:** Blood primary; **no Rust** in this repo; C / C++ / Zig only for things Blood cannot handle.
- **Workspace layout:** `pkgs/` (`core`, `explorer`, `remote`, `syntax`, `input`, `ui`, `lsp`, `ext`, `snippets`, `git`, `term`, `app`), `builtins/`, `themes/`, `eng/`.
- **Architecture & milestone handoff:** See `$NEOTALES_WORK_DIR/atlas/ideas/vaelcode.md` (and query Knowledge Compiler MCP).
- **Default branch:** `dev` (branch off `dev`, never `main`/`master`).
- **Verification gate:** `blood check && blood lint && blood test && blood build`.
