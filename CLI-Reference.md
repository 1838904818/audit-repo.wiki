# CLI Reference

Run commands from an `audit-repo` checkout or replace `scripts/...` with the absolute path to the installed Skill.

## Collect repository signals

```bash
python scripts/collect_repo_signals.py [path] [options]
```

`path` defaults to the current directory.

| Option | Default | Meaning |
| --- | --- | --- |
| `--format markdown\|json` | `markdown` | Select human-readable or structured output. |
| `--max-files N` | `50000` | Stop after scanning N files; must be positive. |
| `--exclude-dir NAME` | none | Ignore this directory name anywhere in the tree. Repeat for multiple names. |
| `--large-file-mib MIB` | `5` | Set the positive, finite large-file threshold; files equal to the threshold count. |
| `--output PATH` | stdout | Create or overwrite a UTF-8 output file. |

Examples:

```bash
# Human-readable inventory
python scripts/collect_repo_signals.py /path/to/repo --format markdown

# JSON snapshot with monorepo-specific exclusions
python scripts/collect_repo_signals.py /path/to/repo \
  --format json \
  --exclude-dir generated \
  --exclude-dir fixtures-large \
  --large-file-mib 10 \
  --output snapshot.json
```

The collector reports:

- Git branch, worktree state, and tracked file count when local Git metadata is available.
- Language counts, manifests, lockfiles, documentation, licenses, tests, CI, action references, dependency-update configuration, containers, and environment examples.
- Configured tools, package scripts, Make targets, contribution/security policies, and CODEOWNERS.
- Comment-style work markers, up to 20 largest files above the threshold, and sensitive-looking filenames.

Default directory exclusions are `.git`, `.hg`, `.svn`, `.cache`, `.idea`, `.next`, `.tox`, `.venv`, `.vscode`, `__pycache__`, `build`, `coverage`, `dist`, `node_modules`, `target`, `vendor`, and `venv`. Directory symlinks and file symlinks are not followed.

`--exclude-dir` is a case-insensitive directory-name match, not a glob or relative path. For example, `--exclude-dir generated` skips every directory named `generated` below the scan root.

Reporting uses bounded heuristics: language totals are file counts rather than lines of code; work markers are counted only in non-test, non-sensitive files with known text suffixes and size at most 1,000,000 bytes; Markdown large-file output contains at most the 20 largest matches while JSON retains the complete scanned inventory; and example lists may be capped. Treat absence from a capped human-readable list as uncertainty, not proof of absence.

Collector exit codes:

| Code | Meaning |
| --- | --- |
| `0` | Collection completed. |
| `2` | Invalid path/option or output write failure. |

## Compare JSON snapshots

```bash
python scripts/compare_repo_signals.py before.json after.json [options]
```

| Option | Default | Meaning |
| --- | --- | --- |
| `--format markdown\|json` | `markdown` | Select report format. |
| `--output PATH` | stdout | Create or overwrite a UTF-8 output file. |
| `--fail-on-attention` | off | Return exit code 1 when high-confidence attention items exist. |

Exit codes:

| Code | Meaning |
| --- | --- |
| `0` | Comparison completed; this remains the default even when attention items exist. |
| `1` | Attention items exist and `--fail-on-attention` was supplied. |
| `2` | A snapshot is missing, malformed, unsupported, or output cannot be written. |

See [Snapshot Comparison](Snapshot-Comparison) for comparability rules and attention conditions.

## Build a release archive

This maintainer command packages only runtime files and writes a matching SHA-256 file:

```bash
python scripts/package_skill.py --version v1.2.3 --output-dir dist
```

The version must resemble `v1.2.3` or `1.2.3`. GitHub Releases run the full Windows/Linux and Python 3.10/3.13 test matrix before invoking this command.

## Safety boundaries

- Collection is read-only except for a path explicitly supplied with `--output`.
- Comparison reads only the two supplied JSON files and optionally writes `--output`.
- Sensitive-looking file contents are skipped entirely.
- Sensitive-path detection covers common environment files, credentials, private keys, key stores, cloud and developer CLI credential locations, and Terraform state; these are inventory signals rather than automatic vulnerabilities.
- Ordinary UTF-8-compatible text files up to 1 MB may be read for comment-style work markers.
- Project dependencies are not installed and project commands are not run by the standalone collector.
