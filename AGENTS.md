# Emacs Configuration — Agent Guide

Single-file personal Emacs config. No build, test, or CI — it's an editor configuration, not an application.

## Source of truth

- **`init.org`** is the **only** source of truth. Org-mode babel source blocks tangle into `init.el` (`:header-args:emacs-lisp: :tangle yes`).
- **`init.el`** is generated and must **never** be edited directly. Any change belongs in `init.org`, then tangle.
- Blocks marked `:tangle no` are instructions-only; they are intentionally excluded from the generated `init.el`.

## Agent working directory

Never leave the project working directory when using any tools (shell, file edits, glob, grep, etc.). All operations must stay within the repository root — this includes generated scripts, automation actions (shell commands, code actions), and background processes. Never `cd` to another directory, never reference paths outside the repo, and never use relative or absolute paths that escape the worktree.

## How to change something

1. **Document first.** Before editing any source block, add documentation or adopt existing documentation that explains what the block does, why it exists, and how it fits into the surrounding configuration.
2. Edit `init.org` — add or modify the `emacs-lisp` code block.
3. In Emacs with Org mode: `M-x org-babel-tangle` to regenerate `init.el`.
4. Restart Emacs or evaluate the relevant buffer.

## Setup gotchas

- `~/.emacs` must **not** exist — it takes precedence over `~/.emacs.d/init.el` and causes unexpected behaviour.
- `~/.emacs.d/org-agenda-files` is auto-created at startup; users must populate it with their own agenda file paths.
- `use-package-always-ensure` is `t` — all `use-package` declarations auto-install from ELPA/MELPA if missing.
- On a fresh environment, `gnu-elpa-keyring-update` may fail to install due to expired signatures. Temporarily disable `package-check-signature` to install it first (see `init.org` line ~118).

## Package archives

GNU ELPA → NonGNU ELPA → MELPA (in that order, from `package-archives`).

## External dependencies (required for full functionality)

| Feature | Dependency |
|---|---|
| PlantUML | `java` + JAR at `~/opt/plantuml.jar` |
| Bash LSP | Node.js ≥ 20 or ≥ 22, `bash-language-server` |
| ShellCheck | ShellCheck binary |
| Java LSP | JDK 17+ and Maven |
| Lua LSP | `lua-language-server` (npm) |
| YAML LSP | `yaml-language-server` (npm) |

## Key conventions

- All packages are declared with `use-package`; no custom package loading.
- Minor modes are diminished where they add no visible value (which-key, ivy, counsel, auto-revert, projectile, visual-line).
- Flycheck is disabled in `org-mode`; source blocks are edited in their native mode buffers instead.
- `org-babel-load-languages` enables: `emacs-lisp`, `plantuml`, `shell`, `python`.
- LSP prefix is `C-c l` (not the default `s-l`).

## File list

| File | Purpose |
|---|---|
| `init.org` | Authoritative source (Org mode) |
| `init.el` | Generated, tangled output — never edit directly |
| `README.org` | Installation instructions |
| `.gitignore` | Ignores `*~` (Emacs backup files) |
| `.agent-shell/transcripts/` | ACP agent session transcripts |
| `.org_archive/` | Archived org-mode sections (kept in repo) |
