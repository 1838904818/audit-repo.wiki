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

Common dependency, cache, virtual environment, coverage, and build directories are skipped in every scan mode. File and directory symlinks are not followed. Extra names supplied through `--exclude-dir` and paths matched by `--exclude-path` are also skipped. An inclusion glob never overrides an exclusion.

The selected scan mode also matters: `tracked` omits every untracked file, while `git-visible` omits ignored untracked files. Use `filesystem` for the broadest discovery of reachable files present on disk. Enumeration errors, paths becoming unavailable during analysis, and Git-enumerated paths missing from the worktree are recorded as incomplete-scan reasons.

## Which scan mode should I use?

- Use `filesystem` to discover ignored and untracked files as well as tracked files.
- Use `git-visible` for tracked files plus non-ignored untracked files under the checkout's effective Git ignore rules.
- Use `tracked` for stable CI baselines. It excludes all untracked files but includes an ignored file if it was explicitly force-added and is tracked by Git.

Both Git-based modes require a Git working tree. Their narrower coverage should be stated when presenting audit results.

## What does “scan truncated” mean?

The repository contained more files than `--max-files` allowed. The collected inventory is incomplete, comparisons are marked as limited, and `scan-truncated` attention is raised. Rerun with a higher positive limit.

## Why is a snapshot comparison not directly comparable?

The two snapshots differ in logical scope or collection configuration, or at least one inventory may be incomplete. Common causes are different or one-sided scan-semantics versions, scan modes, path globs, scope IDs, roots without a shared non-empty scope ID, directory exclusions, file limits, large-file thresholds, a truncated scan, missing Git-enumerated working-tree files, or an incomplete legacy large-file list.

Recollect both snapshots with identical options and complete working trees. Different CI checkout paths are acceptable only when both snapshots use the same non-empty scope ID and truly represent the same logical content. The ID is an assertion, not an override that makes different scopes equivalent.

Comparability checks cover the configuration recorded in each snapshot. New snapshots carry a maintained scan-semantics version, but they cannot fingerprint global Git ignore rules; repeat `git-visible` comparisons must also use the same effective Git configuration.

## What does `--require-comparable` do?

It returns exit code `1` when a valid comparison has limitations and `summary.comparable` is false. Combine it with `--fail-on-attention` in CI; either gate can then return `1`. Exit code `2` still means invalid input or an execution/output error.

## Why did `--fail-on-attention` return 1?

The comparison completed successfully but found a change requiring review. Read the generated report. Exit code `2` instead indicates invalid input or an execution/output error.

## Can I use the scripts without Codex?

Yes. Python 3.10 or newer is sufficient and no third-party package is required. CI tests Python 3.10 and 3.14 on Linux, Windows, and macOS, plus Python 3.11 through 3.13 on Linux. The Skill adds project-aware interpretation, native check selection, evidence verification, and prioritization.

## Does the collector automatically run my tests or build?

No. The standalone collector only inventories files and bounded local Git metadata. When using the Skill, Codex may select narrow commands already declared by the project, but it does not install dependencies, start persistent services, publish, deploy, or auto-fix during the read-only audit.

## Can I compare Markdown reports?

No. Generate both inputs with `collect_repo_signals.py --format json`. Markdown is intended for people; JSON is the supported snapshot format.

## Can I export comparison results as SARIF?

Yes. Use `compare_repo_signals.py before.json after.json --format sarif --output comparison.sarif`, or use the one-command runner with a baseline. Attention items become SARIF warnings and limitations become notes. They are review signals, not confirmed vulnerabilities. SARIF cannot be used as a comparison input.

## Does it work outside a Git repository?

Yes, with the default `filesystem` mode. Git-specific fields report that repository metadata is unavailable, and sensitive-looking filename tracking status may be unknown. `git-visible` and `tracked` require a Git working tree and return exit code `2` when one is unavailable.

## How do I report a security issue?

Use [GitHub private vulnerability reporting](https://github.com/1838904818/audit-repo/security/advisories/new). Do not open a public issue containing exploit details, credentials, or private repository data.
