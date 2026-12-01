# Emacs Configuration — Agent Guide

Single-file personal Emacs config. No application, no CI, no separate build system; `init.el` is the only generated artifact. (No `.github/workflows`, no `opencode.json`, no lint/test scripts.)

## Source of truth

- **`init.org`** is the **only** source of truth. Org-mode babel `emacs-lisp` blocks tangle into `init.el`. Header line 3: `:header-args:emacs-lisp: :tangle yes :padline no`.
- **`init.el` is generated and must never be edited directly.** Change `init.org`, then tangle.
- Blocks marked `:tangle no` are instructions-only and are excluded from `init.el`.

## Agent working directory

Never leave the project working directory when using any tools (shell, file edits, glob, grep, etc.). All operations must stay within the repository root — this includes generated scripts, automation actions (shell commands, code actions), and background processes. Never `cd` to another directory, never reference paths outside the repo, and never use relative or absolute paths that escape the worktree.

## How to change something

1. **Document first.** Before editing any source block, add documentation or adopt existing documentation that explains what the block does, why it exists, and how it fits into the surrounding configuration.
2. Edit `init.org` — add or modify the `emacs-lisp` code block.
3. Regenerate `init.el` (see Rebuild).
4. Restart Emacs or evaluate the relevant buffer.

## Rebuild

- `emacs --batch init.org -f org-babel-tangle` — regenerate `init.el` non-interactively (documented in `README.org`). Interactive equivalent: `M-x org-babel-tangle` in `init.org`.
- `README.org` also documents a fresh-environment test (`emacs -q` with a temporary empty `--init-directory`, `-l init.el`); see its Test section.
- Do **not** run batch tangle while an Emacs session has `init.org` open (`.#init.org` lock file) or with uncommitted `init.org` changes; `init.org` may already have user edits. Check `git status` first.
- Emacs artifacts `.#init.org` (lock), `#init.org#` (autosave), `*~` (backups) are not source; never edit or delete them. `.gitignore` ignores only `*~`.

## Setup gotchas

- `~/.emacs` must **not** exist — it takes precedence over `~/.emacs.d/init.el` and causes unexpected behaviour.
- `org-agenda-files` points at `$HOME/.emacs.d/org-agenda-files` (`(concat user-emacs-directory "org-agenda-files")`); it is **auto-created empty at startup**, is per-user, and lives outside the repo. Users populate it with their own agenda file paths.
- `use-package-always-ensure` is `t` — all `use-package` declarations auto-install from ELPA/MELPA if missing. It is set inside the `gnu-elpa-keyring-update` `use-package` block (`:custom`), not globally beforehand.
- `gnu-elpa-keyring-update` keeps the GNU ELPA GPG keyring current; `package-check-signature` is `'allow-unsigned`. On a fresh environment keys are already expired, so installing `gnu-elpa-keyring-update` fails on signatures — temporarily `(setq package-check-signature nil)`, install it, then re-enable. The rescue snippet is a `:tangle no` block (~line 119), not shipped in `init.el`.
- Package archives, in order: **GNU ELPA → NonGNU ELPA → MELPA** (`package-archives`).
- All packages are declared with `use-package`. `diminish` hides noise minor modes; diminished here: which-key, ivy, counsel, auto-revert, projectile, visual-line.
- `ensure-system-package` is intentionally **not** used; system-wide tools (e.g. OpenCode) are installed externally (`init.org` line ~537).

## Org / Babel conventions

- `org-babel-load-languages` enables: `emacs-lisp`, `plantuml`, `shell`, `python`.
- Flycheck via `global-flycheck-mode`, but `flycheck-global-modes` is `(not org-mode)` — **Flycheck disabled in `org-mode`**; edit source blocks in a separate buffer in their native major mode with Flycheck re-enabled.
- `org-plantuml-jar-path` = `plantuml-jar-path`; PlantUML `plantuml-default-exec-mode` `jar`, output `png`.

## External dependencies (not auto-installed; required for full functionality)

| Feature | Dependency |
|---|---|
| PlantUML | JRE — `java` executable + JAR at `~/opt/plantuml.jar` (`plantuml-jar-path`; `plantuml-java-command` not customized) |
| Bash LSP | Node.js ≥ 20 or ≥ 22, `bash-language-server`, **ShellCheck** |
| Java LSP | JDK 17+ and Maven (`mvn --version`); `lsp-java` fetches eclipse.jdt.ls |
| Lua LSP | `lua-language-server` (npm) |
| YAML LSP | `yaml-language-server` (npm) |
| ACP agent shell | OpenCode, installed system-wide |

- **LSP prefix is `C-c l`** (`lsp-keymap-prefix`), not the default `s-l`.

## Agent Client Protocol (ACP)

- `agent-shell` configured with OpenCode: `agent-shell-preferred-agent-config` → `(agent-shell-opencode-make-agent-config)`, so `M-x agent-shell` starts OpenCode directly.
- `.agent-shell/transcripts/` — ACP session transcripts; `.agent-shell/screenshots/` — screenshots. (Repo artifacts; do not repurpose.)

## Files

| File | Purpose |
|---|---|
| `init.org` | Authoritative source (Org mode) |
| `init.el` | Generated tangled output — never edit |
| `init.org_archive` | Org-archived sections from `init.org`, kept in repo |
| `README.org` | Install + build + test instructions |
| `AGENTS.md` | This file |
| `.gitignore` | Ignores `*~` only |
