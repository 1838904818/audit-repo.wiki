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
| `--scan-mode filesystem\|git-visible\|tracked` | `filesystem` | Choose broad filesystem discovery or a Git-derived file set. |
| `--include-path GLOB` | none | Include matching root-relative paths; repeat for multiple globs. |
| `--exclude-path GLOB` | none | Exclude matching root-relative paths; repeat for multiple globs. Exclusions win. |
| `--scope-id ID` | none | Record a stable logical scope identifier for comparisons across different checkout roots. |
| `--max-files N` | `50000` | Stop after scanning N files; must be positive. |
| `--exclude-dir NAME` | none | Ignore this directory name anywhere in the tree. Repeat for multiple names. |
| `--large-file-mib MIB` | `5` | Set the positive, finite large-file threshold; files equal to the threshold count. |
| `--output PATH` | stdout | Create or overwrite a UTF-8 output file. |

Examples:

```bash
# Human-readable inventory
python scripts/collect_repo_signals.py /path/to/repo --format markdown

# Stable, package-scoped JSON snapshot for CI
python scripts/collect_repo_signals.py /path/to/repo \
  --scan-mode tracked \
  --include-path "packages/api/*" \
  --exclude-path "packages/api/generated/*" \
  --scope-id api-package \
  --format json \
  --exclude-dir fixtures-large \
  --large-file-mib 10 \
  --output snapshot.json
```

### Scan modes

| Mode | Files considered | Best suited to |
| --- | --- | --- |
| `filesystem` | Reachable files present below the root, including ignored and untracked files, subject to exclusions. | Broad local discovery, especially accidentally created sensitive-looking files. |
| `git-visible` | Tracked files plus non-ignored untracked files reported by Git. | Working-tree review without build artifacts and other ignored files. |
| `tracked` | Tracked files only, including ignored files that were explicitly force-added to Git. | Stable CI baselines and repeatable release comparisons. |

`git-visible` and `tracked` require a Git working tree. `git-visible` follows the checkout's effective Git ignore rules, including repository and configured ignore sources; it does not merely parse one `.gitignore` file. `tracked` deliberately omits every untracked file, even when it looks sensitive.

Every mode applies the built-in directory exclusions listed below and skips both file and directory symlinks. An inclusion does not override a built-in or explicit exclusion.

### Path and directory scope

`--include-path` and `--exclude-path` use case-sensitive Python `fnmatchcase` semantics against each complete, root-relative POSIX path. In particular, `*` can match `/`; quote globs so the shell does not expand them. Exclusions win when a path matches both lists. Patterns must be non-empty relative POSIX globs: absolute paths, drive prefixes, backslashes, NUL/control characters, and `..` path segments are rejected.

`--scope-id` is a 1-200-character logical name with non-whitespace content and no control characters. Use the same ID only when two different absolute checkout roots truly represent the same logical scope. It does not change which files are scanned.

The collector reports:

- Git branch, worktree state, and tracked file count when local Git metadata is available.
- Scan completeness, including `scan_incomplete_reasons` when enumeration fails, a path becomes unavailable during analysis, or a Git-enumerated path is missing from the working tree.
- Language counts, manifests, lockfiles, documentation, licenses, tests, CI, action references, dependency-update configuration, containers, and environment examples.
- Configured tools, package scripts, Make targets, contribution/security policies, and CODEOWNERS.
- Comment-style work markers, up to 20 largest files above the threshold, and sensitive-looking filenames.

Default directory exclusions are `.git`, `.hg`, `.svn`, `.cache`, `.idea`, `.next`, `.tox`, `.venv`, `.vscode`, `__pycache__`, `build`, `coverage`, `dist`, `node_modules`, `target`, `vendor`, and `venv`. They apply in all scan modes.

`--exclude-dir` is a case-insensitive directory-name match, not a glob or relative path. For example, `--exclude-dir generated` skips every directory named `generated` below the scan root.

Reporting uses bounded heuristics: language totals are file counts rather than lines of code; work markers are counted only in non-test, non-sensitive files with known text suffixes and size at most 1,000,000 bytes; Markdown large-file output contains at most the 20 largest matches while JSON retains the complete scanned inventory; and example lists may be capped. Treat absence from a capped human-readable list as uncertainty, not proof of absence.

Collector exit codes:

| Code | Meaning |
| --- | --- |
| `0` | Collection completed. |
| `2` | Invalid path/option, unavailable required Git working tree, or output write failure. |

## Compare JSON snapshots

```bash
python scripts/compare_repo_signals.py before.json after.json [options]
```

| Option | Default | Meaning |
| --- | --- | --- |
| `--format markdown\|json\|sarif` | `markdown` | Select human-readable, structured, or SARIF 2.1.0 output. |
| `--output PATH` | stdout | Create or overwrite a UTF-8 output file. |
| `--fail-on-attention` | off | Return exit code 1 when high-confidence attention items exist. |
| `--require-comparable` | off | Return exit code 1 when the snapshots have comparison limitations. |

Exit codes:

| Code | Meaning |
| --- | --- |
| `0` | Comparison completed; this remains the default even when attention items exist. |
| `1` | A requested gate failed: attention items exist with `--fail-on-attention`, or limitations exist with `--require-comparable`. |
| `2` | A snapshot is missing, malformed, unsupported, or output cannot be written. |

See [Snapshot Comparison](Snapshot-Comparison) for comparability rules and attention conditions.

SARIF output maps high-confidence attention items to `warning` results and comparison limitations to `note` results. These entries are repository-change signals that require verification, not confirmed vulnerabilities. The comparer still accepts JSON collector snapshots only; SARIF is an output format, not a snapshot input format.

## Build a release archive

This maintainer command packages only runtime files and writes a matching SHA-256 file:

```bash
python scripts/package_skill.py --version v1.2.3 --output-dir dist
```

The version must resemble `v1.2.3` or `1.2.3`. GitHub Releases verify Python 3.10 and 3.14 on Linux, Windows, and macOS before invoking this command. Regular CI additionally covers every Python minor version from 3.10 through 3.14.

## Safety boundaries

- Collection is read-only except for a path explicitly supplied with `--output`.
- Comparison reads only the two supplied JSON files and optionally writes `--output`.
- Put generated snapshots outside the scan root (for example, in `$RUNNER_TEMP`) so they do not affect filesystem inventory or Git worktree state.
- Sensitive-looking file contents are skipped entirely.
- Sensitive-path detection covers common environment files, credentials, private keys, key stores, cloud and developer CLI credential locations, and Terraform state; these are inventory signals rather than automatic vulnerabilities.
- Ordinary UTF-8-compatible text files up to 1 MB may be read for comment-style work markers.
- Project dependencies are not installed and project commands are not run by the standalone collector.
