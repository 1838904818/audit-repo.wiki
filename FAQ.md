# FAQ

## Does audit-repo modify my repository?

The Skill is read-only by default. The collector and comparer write only to a path you explicitly pass with `--output`; otherwise they print to standard output. Codex implements fixes only when you ask for them.

## Does it read secrets?

Sensitive-looking filenames such as `.env`, private keys, and credential files are detected without reading their contents. Their paths may appear in the report so you can verify them safely. Never paste secret values into an issue or audit report.

Ordinary text files up to 1 MB may be read to count comment-style work markers. If a custom sensitive filename is not recognized, exclude its containing directory and report the pattern privately so detection can improve.

## Is this a vulnerability scanner?

No. It inventories repository signals and guides a context-aware audit. A filename, missing policy, or dependency version alone is not proof of a vulnerability.

## Why does the report say the worktree is dirty?

The collector reports the output of local Git status. An untracked `--output` file inside the repository can make the next scan dirty, so store snapshots outside the target repository when possible.

## Why are some directories missing?

Common dependency, cache, virtual environment, coverage, and build directories are skipped by default. File and directory symlinks are not followed. Extra names supplied through `--exclude-dir` are also skipped.

## What does “scan truncated” mean?

The repository contained more files than `--max-files` allowed. The collected inventory is incomplete, comparisons are marked as limited, and `scan-truncated` attention is raised. Rerun with a higher positive limit.

## Why is a snapshot comparison not directly comparable?

The two snapshots used different excluded directory names or large-file thresholds, or at least one scan was truncated. Recollect both snapshots with identical options.

## Why did `--fail-on-attention` return 1?

The comparison completed successfully but found a change requiring review. Read the generated report. Exit code `2` instead indicates invalid input or an execution/output error.

## Can I use the scripts without Codex?

Yes. Python 3.10 or newer is sufficient, and no third-party package is required. The Skill adds project-aware interpretation, native check selection, evidence verification, and prioritization.

## Does the collector automatically run my tests or build?

No. The standalone collector only inventories files and bounded local Git metadata. When using the Skill, Codex may select narrow commands already declared by the project, but it does not install dependencies, start persistent services, publish, deploy, or auto-fix during the read-only audit.

## Can I compare Markdown reports?

No. Generate both inputs with `collect_repo_signals.py --format json`. Markdown is intended for people; JSON is the supported snapshot format.

## Does it work outside a Git repository?

Yes. File inventory still works. Git-specific fields report that repository metadata is unavailable, and sensitive-looking filename tracking status may be unknown.

## How do I report a security issue?

Use [GitHub private vulnerability reporting](https://github.com/1838904818/audit-repo/security/advisories/new). Do not open a public issue containing exploit details, credentials, or private repository data.
