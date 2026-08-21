# audit-repo Wiki

`audit-repo` is a read-only-by-default Codex Skill for turning reproducible repository signals into an evidence-backed, prioritized health audit. It also includes standard-library-only Python tools for collecting inventory and comparing snapshots over time.

Current stable release: **[v1.6.0](https://github.com/1838904818/audit-repo/releases/tag/v1.6.0)**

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

- Detects repository structure, manifests, lockfiles, tests, CI, automation, policies, ownership, large files, work markers, and sensitive-looking filenames.
- Uses project documentation and checked-in configuration to select narrow, project-native checks.
- Requires evidence and context before turning inventory signals into findings.
- Prioritizes verified findings from P0 through P3 and recommends concrete actions.
- Compares JSON snapshots and highlights high-confidence changes that deserve review.

## What's new in v1.6.0

- Export snapshot comparisons as portable SARIF 2.1.0 for code-scanning and artifact workflows.
- Map attention items to SARIF warnings and comparison limitations to notes without presenting either as a confirmed vulnerability.
- Make the one-command runner write `comparison.sarif` whenever a baseline is supplied.
- Expose the SARIF path from the composite GitHub Action while retaining JSON, Markdown, gate, and comparability outputs.

## Trust model

- The Skill audits without changing the target repository unless the user explicitly requests fixes.
- The collector writes only when `--output` is supplied; otherwise it prints to standard output.
- Sensitive-looking filenames are detected without reading or printing their contents.
- Ordinary text files up to 1 MB may be read to count comment-style `TODO`, `FIXME`, `HACK`, and `XXX` markers.
- Every scan mode keeps the built-in dependency/build exclusions and skips file and directory symlinks.
- `tracked` intentionally omits every untracked file; use `filesystem` when broad discovery, including ignored files, is the goal.
- The tools do not install project dependencies or contact network services. Git metadata checks use bounded local `git` commands when Git is available.

Collector output is inventory, not a vulnerability scan or an automatic verdict. Every material finding still needs verification in the repository's context.

## Project links

- [Source repository](https://github.com/1838904818/audit-repo)
- [Latest release](https://github.com/1838904818/audit-repo/releases/latest)
- [Issue tracker](https://github.com/1838904818/audit-repo/issues)
- [Private security reporting](https://github.com/1838904818/audit-repo/security/advisories/new)
