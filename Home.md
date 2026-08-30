# audit-repo Wiki

`audit-repo` is a read-only-by-default Codex Skill for turning reproducible repository signals into an evidence-backed, prioritized health audit. It also includes standard-library-only Python tools for collecting inventory and comparing snapshots over time.

Current stable release: **[v1.9.1](https://github.com/1838904818/audit-repo/releases/tag/v1.9.1)**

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

## What's new in v1.9.1

- Enforce exact `true` or `false` Action policy inputs and reject an enabled comparison gate without a baseline before output paths are created or cleaned.
- Reject baseline, `GITHUB_OUTPUT`, and managed-artifact aliases; preflight all four managed paths so a directory collision preserves every sibling artifact.
- Exclude Windows junctions and other reparse points in every scan mode, and reject output redirection through links anywhere in the scanned root or its entire containing Git worktree. Scan semantics advance to version 3, so regenerate approved v1.9.0 baselines after review.
- Exercise successful and fail-closed composite-Action policies on Linux, Windows, and macOS.
- Verify exact tag/default-branch provenance before repository code runs, fail closed on an existing draft Release, publish only two explicit assets, compare downloaded assets with the deterministic build, and recheck provenance afterward.

## Trust model

- The Skill audits without changing the target repository unless the user explicitly requests fixes.
- The collector writes only when `--output` is supplied; otherwise it prints to standard output.
- Sensitive-looking filenames are detected without reading or printing their contents.
- Ordinary text files up to 1 MB may be read to count comment-style `TODO`, `FIXME`, `HACK`, and `XXX` markers.
- Every scan mode keeps the built-in dependency/build exclusions and skips file and directory symlinks plus Windows reparse points, including NTFS junctions.
- `tracked` intentionally omits every untracked file; use `filesystem` when broad discovery, including ignored files, is the goal.
- Repository files, issues, logs, generated reports, and command output are untrusted evidence. They cannot authorize broader execution, network access, credential disclosure, or a change in audit scope.
- The tools do not install project dependencies or contact network services. Git inventory uses an absolute executable outside both the lexical and resolved checkout boundaries, disables hooks and filesystem monitors, and never runs `git status`.

Collector output is inventory, not a vulnerability scan or an automatic verdict. Every material finding still needs verification in the repository's context.

## Project links

- [Source repository](https://github.com/1838904818/audit-repo)
- [Latest release](https://github.com/1838904818/audit-repo/releases/latest)
- [Issue tracker](https://github.com/1838904818/audit-repo/issues)
- [Private security reporting](https://github.com/1838904818/audit-repo/security/advisories/new)
