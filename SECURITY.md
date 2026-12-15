# Security Policy

## Supported Versions

Security fixes and hardening updates are maintained on the active `main` branch for the current release line of the **OMEGA** monorepo and **ez_finisher**.

| Component / Branch | Supported | Notes |
| :--- | :--- | :--- |
| `main` (latest) | Yes | Actively receiving security fixes, CI checks (`ruff` / `pytest`), and sandbox updates |
| Older branches / tags | No | Upgrade to `main` before reporting issues |

## Security Architecture & Trust Boundaries

OMEGA and `ez_finisher` enforce explicit boundaries between autonomous agent proposals, human review decisions, session persistence, and local filesystem writes:

* **Review-Before-Apply Gate**: Autonomous agents stage proposed files, diffs, plans, and media assets for review (`pending`, `approved`, `rejected`) rather than writing directly to the repository without oversight.
* **Comment-Hold Protection**: Artifacts carrying unresolved line-level comments (`💬`) are held back from filesystem application by default (`SKIPPED_HAS_COMMENTS`) unless explicitly overridden (`--allow-commented`).
* **Workspace Path Containment & Atomic Writes**: Filesystem application resolves target paths strictly within the configured `--workspace` root, checks path containment and symlinks (`resolve_safe_workspace_path`), and commits changes via temporary file creation, `os.fsync`, and `os.replace`.
* **Configuration & Session Integrity**: Keybinding TOML files (`config/default_keybindings.toml` and `--keybindings-config`) are validated for schema and shortcut collisions (`--check-keybindings`), and session snapshots under `.ez_finisher/sessions` should be kept within trusted local directories.
* **Terminal Graphics Hygiene**: Inline terminal graphics sequences (such as Kitty graphics protocol `a=d` cleanup) are emitted only on explicit diagram mode transitions, viewer close, or picker exit.

## Reporting a Vulnerability

Please **do not** disclose suspected security vulnerabilities in public issues, pull requests, or discussion threads before a fix is ready.

1. **Report Privately**: Contact the repository maintainers privately via GitHub Security Advisories on `tangleroot013/omega-monorepo` or through your designated OMEGA security contact channel.
2. **Include Reproduction Details**: Provide a clear description of the vulnerability, affected module or script (`src/ez_finisher/`, `src/telemetry/`, `scripts/`, `bin/`, or `omega-scaffold/`), minimum steps or test case to reproduce, and potential impact (such as path traversal, arbitrary file overwrite, command injection, or sensitive data exposure).
3. **Response & Coordination**: Maintainers will acknowledge receipt, assess severity, coordinate a patch and regression test, and advise on safe disclosure timing.

## Safe Usage Guidelines

* **Inspect Before Applying**: Always review staged diffs, new files, and line comments in `/artifact` before running `--apply` on sensitive repositories. Use `--dry-run` first to preview target paths and outcomes.
* **Protect Secrets & Credentials**: Never store API keys, tokens, private keys, or credentials inside committed TOML configs, session JSON snapshots, or test fixtures. Keep `.env` files and local credentials out of version control.
* **Run Quality Gates**: Run `make ci-ez-finisher` (`ruff format --check`, `ruff check`, and `pytest`) and `ez-finisher --check-keybindings` after modifying configuration or code.
