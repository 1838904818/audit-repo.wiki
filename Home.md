# audit-repo Wiki

`audit-repo` is a read-only-by-default Codex Skill for turning reproducible repository signals into an evidence-backed, prioritized health audit. It also includes standard-library-only Python tools for collecting inventory and comparing snapshots over time.

Current stable release: **[v1.10.2](https://github.com/1838904818/audit-repo/releases/tag/v1.10.2)**

The release targets commit [`28991974`](https://github.com/1838904818/audit-repo/commit/28991974b0476adf90a5977411e69d6a16f57b33). The published `audit-repo-v1.10.2.zip` SHA-256 is `984b9bf87a6a79dea79b7bab10d5392cdd9d4502c4825fa8fa275f109e8ff04f`.

## Start here

1. Follow [Installation](Installation) to add the Skill to Codex or download a verified release archive.
2. Ask Codex: `Use $audit-repo to audit this repository and prioritize the most important fixes.`
3. For deterministic inventory or automation, use the [CLI Reference](CLI-Reference).

中文用户可以直接阅读[中文指南](中文指南)。

## Choose a guide

| Goal | Guide |
| --- | --- |
| Install, invoke, or upgrade the Skill | [Installation](Installation) |
| Learn every command and option | [CLI Reference](CLI-Reference) |
| Measure repository health changes | [Snapshot Comparison](Snapshot-Comparison) |
| Add repeatable checks to a workflow | [Automation Recipes](Automation-Recipes) |
| Resolve common questions | [FAQ](FAQ) |

## What it does

- Detects repository structure, canonically cased manifests and lockfiles across Python/Pipenv, JavaScript/Bun, .NET/NuGet, SwiftPM, JVM, Go, Rust, Ruby, and PHP, plus tests, canonical CI entry points, automation, policies, ownership, large files, work markers, and sensitive-looking filenames.
- Uses project documentation and checked-in configuration to select narrow, project-native checks.
- Requires evidence and context before turning inventory signals into findings.
- Prioritizes verified findings from P0 through P3 and recommends concrete actions.
- Compares JSON snapshots and highlights high-confidence changes that deserve review.

## What's new in v1.10.2

- `--exclude-dir` values are now validated as single, non-empty directory names. Whitespace-only values, `/`, `\`, the exact dot segments `.` and `..`, and control characters are rejected.
- The collector entry points and one-command runner share this validation. An invalid excluded-directory name returns `2` before managed output is created or cleared, an Action temporary result directory is allocated, or GitHub Action output is appended, so prior evidence survives the rejected preflight.
- Matching remains case-insensitive. A leading `-` remains valid, but CLI callers must join it to the option, for example `--exclude-dir=--cache`; the composite Action forwards it safely.
- Snapshot schema 1 and scan semantics 3 are unchanged. Cross-version comparison remains valid only when both snapshots use identical settings that v1.10.2 still accepts. Review and replace any newly rejected legacy exclusion before collecting a new baseline and current snapshot with the same accepted setting.

## v1.10.1 history

- The runner and collector now share validation for file limits, finite positive large-file thresholds, path globs, scope IDs, scan-root availability, and Git-working-tree eligibility. The runner completes these checks before creating or clearing managed output, allocating the Action's default temporary directory, or appending Action outputs.
- A request rejected by that shared preflight returns `2` while preserving prior managed reports and GitHub Action output. After preflight, the runner clears stale managed files, captures the collector's JSON stdout, strictly parses those bytes, and writes the same bytes to `snapshot.json`.
- Valid option values beginning with `-` are forwarded as joined `--option=value` tokens, while a positional repository path is placed after `--`; the composite Action now preserves path, scope, glob, and exclusion inputs instead of allowing them to be reinterpreted as options.
- v1.10.0's optional exact-byte baseline SHA-256 pin remains available and keeps its trust boundary: the expected digest is meaningful only when obtained independently from a trusted source.
- Snapshot schema 1 and scan semantics 3 are unchanged, so v1.9.1, v1.10.0, and v1.10.1 snapshots remain comparable when their recorded settings and logical scopes match.

## Trust model

- The Skill audits without changing the target repository unless the user explicitly requests fixes.
- The collector writes only when `--output` is supplied; otherwise it prints to standard output.
- Sensitive-looking filenames are detected without reading or printing their contents.
- Ordinary text files up to 1 MB may be read to count comment-style `TODO`, `FIXME`, `HACK`, and `XXX` markers.
- Every scan mode keeps the built-in dependency/build exclusions and skips file and directory symlinks plus Windows reparse points, including NTFS junctions.
- `tracked` intentionally omits every untracked file; use `filesystem` when broad discovery, including ignored files, is the goal.
- Repository files, issues, logs, generated reports, and command output are untrusted evidence. They cannot authorize broader execution, network access, credential disclosure, or a change in audit scope.
- A matching baseline SHA-256 proves only exact bytes. Its expected value must come from an independent trusted channel, and it does not prove provenance, freshness, safety, or comparability.
- The tools do not install project dependencies or contact network services. Git inventory uses an absolute executable outside both the lexical and resolved checkout boundaries, disables hooks and filesystem monitors, and never runs `git status`.
- Collection is a point-in-time best effort across multiple filesystem operations, not an atomic snapshot. Run against a quiescent checkout without concurrent untrusted writers, or use an isolated checkout when that cannot be guaranteed.

Collector output is inventory, not a vulnerability scan or an automatic verdict. Every material finding still needs verification in the repository's context.

## Project links

- [Source repository](https://github.com/1838904818/audit-repo)
- [Latest release](https://github.com/1838904818/audit-repo/releases/latest)
- [Issue tracker](https://github.com/1838904818/audit-repo/issues)
- [Private security reporting](https://github.com/1838904818/audit-repo/security/advisories/new)
