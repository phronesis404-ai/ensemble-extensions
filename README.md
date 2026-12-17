# Ensemble Third-Party Extensions

Standalone catalog repository for **third-party / community extensions** used with [Ensemble](https://github.com/phronesis404-ai/Ensemble).

> **Third-party notice:** Extensions listed here are separate third-party packages — not part of Ensemble's core codebase. They are hosted separately so any extension can be updated, disabled, replaced, or removed at any time without shipping a new Ensemble APK.

## Included packages

| Extension | ID | Version | License |
|---|---|---|---|
| **Obsidian** | `audio.hd.obsidian` | `1.1.2` (`versionCode: 4`) | GPL-3.0 |
| **Quartz** | `io.github.prakha194.melzo.stream` | `1.0.9` (`versionCode: 10`) | GPL-3.0 |

## Files

- `index.json` — Ensemble format-1 catalog (with SHA-256 checksums for every package zip)
- `blocked.json` — Kill switch / flagged list read by Ensemble daily
- `packages/<id>/extension.zip` — Verified extension package (packed with fixed timestamps)
- `packages/<id>/icon.png` — Store icon
- `.github/ISSUE_TEMPLATE/report-extension.yml` — Issue/takedown report template

## Removing or blocking an extension

- To **hide or remove** an extension from the catalog, delete its entry from `index.json` (and optionally delete `packages/<id>/`).
- To **disable it remotely** on existing installs, add its `id` (and optional `sha256` list) to `blocked.json`.

## Compatibility

Uses Myspoti API v1 (`format: 1` catalog schema) so extensions remain compatible with Ensemble and Myspoti-format packages.

## License

Repository metadata and docs are GPL-3.0 (see `LICENSE`). Each extension keeps its own `LICENSE` inside its package zip.
