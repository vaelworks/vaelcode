# Vaelcode (`vcode`)

A terminal-first code editor and IDE written in **Blood** on `batatui` (`orhun/batatui`): VS Code
ergonomics out of the box, full mouse support, native Vim/Neovim mode, decoupled Yazi-style file
manager (`pkgs/explorer`), persistent remote sessions (`pkgs/remote` over SSH/WSL/Docker/Rex),
`VaelShell` terminal integration, and built-in `VaelJS` extensions.

## Stack & Language Rules

- **Primary language:** Blood (see `.blood-version`).
- **No Rust** in this repository. Use C / C++ / Zig only for low-level native FFI where Blood
  cannot handle the requirement natively.
- **Reuse first-party Blood packages:** upstream Blood `std`/`pkg`, `neotales/blood`, `batatui`,
  `VaelJS`, and `VaelShell`.

## Status

Initial repository scaffold (`dev`). Architecture and milestone plan live in Atlas (`ideas/vaelcode.md`).
