# Automation Recipes

These recipes assume a verified, version-pinned `audit-repo` checkout is available. Avoid downloading an unpinned branch during a trusted CI job.

## Use the GitHub Action

The shortest GitHub Actions setup uses the repository's composite Action. Pin the released version:

```yaml
- uses: 1838904818/audit-repo@v1.8.2
  id: audit
  with:
    scan-mode: tracked
    scope-id: whole-repository
    output-dir: ${{ runner.temp }}/audit-repo
```

The runner must provide Python 3.10 or newer. CI tests Python 3.10 and 3.14 on Linux, Windows, and macOS, plus Python 3.11 through 3.13 on Linux. The Action does not install project dependencies. It exposes `snapshot`, `report`, `comparison`, `sarif`, `attention-count`, `comparable`, `tool-version`, and `scan-semantics-version` outputs so the calling workflow can publish files, upload SARIF, or record provenance without parsing JSON.

For an approved JSON baseline, add `baseline`, `fail-on-attention: "true"`, and `require-comparable: "true"`. Newline-separated values are accepted by `include-paths`, `exclude-paths`, and `exclude-dirs`.

## Use the one-command runner

Outside GitHub Actions, or from a checked-out Skill, create both JSON and Markdown outputs with one command:

```bash
python "$AUDIT_REPO/scripts/check_repo.py" . \
  --scan-mode tracked \
  --scope-id whole-repository \
  --output-dir "$RUNNER_TEMP/audit-repo"
```

Add `--baseline approved.json --fail-on-attention --require-comparable` for a gated comparison. The runner writes `snapshot.json`, `report.md`, and, for comparisons, both `comparison.json` and `comparison.sarif`.

The runner removes only these four managed paths before a new run. Other entries in the output directory are preserved; a directory occupying a managed path causes exit code `2` and is never removed recursively.

## Export SARIF directly

```bash
python "$AUDIT_REPO/scripts/compare_repo_signals.py" \
  approved.json current.json \
  --format sarif \
  --output "$RUNNER_TEMP/audit-repo.sarif"
```

Attention items are SARIF warnings; comparison limitations are notes. They remain evidence signals that need repository-context review, not automatic vulnerability findings. Keep `--fail-on-attention` and `--require-comparable` on the comparison command when the workflow also needs enforcement.

## Save an audit artifact

```bash
AUDIT_REPO="$HOME/.agents/skills/audit-repo"
AUDIT_REPORT="$RUNNER_TEMP/repository-audit.md"
python "$AUDIT_REPO/scripts/collect_repo_signals.py" . \
  --scan-mode tracked \
  --scope-id whole-repository \
  --format markdown \
  --output "$AUDIT_REPORT"
```

The Markdown file is suitable for a build artifact, issue attachment, or GitHub Actions job summary:

```bash
cat "$AUDIT_REPORT" >> "$GITHUB_STEP_SUMMARY"
```

Using `$RUNNER_TEMP` keeps generated reports outside the checkout. This avoids changing filesystem counts or making Git worktree metadata dirty.

## Keep collection settings stable

Put the full command in a repository script instead of repeating options manually:

```bash
python "$AUDIT_REPO/scripts/collect_repo_signals.py" . \
  --scan-mode tracked \
  --scope-id whole-repository \
  --format json \
  --max-files 100000 \
  --exclude-dir generated \
  --exclude-dir test-fixtures \
  --large-file-mib 10 \
  --output "$RUNNER_TEMP/current-audit.json"
```

Stable settings make snapshots directly comparable. `tracked` omits all untracked files but still includes an ignored file that was explicitly force-added to Git. Use `filesystem` instead when accidental ignored or untracked files are part of the coverage goal.

## Review regressions in CI

Keep an approved baseline outside generated/build directories, collect the current state, and compare:

```bash
python "$AUDIT_REPO/scripts/collect_repo_signals.py" . \
  --scan-mode tracked \
  --scope-id whole-repository \
  --exclude-path ".audit/*" \
  --format json \
  --output "$RUNNER_TEMP/current-audit.json"

python "$AUDIT_REPO/scripts/compare_repo_signals.py" \
  .audit/approved-audit.json "$RUNNER_TEMP/current-audit.json" \
  --format markdown \
  --output "$RUNNER_TEMP/audit-comparison.md" \
  --require-comparable \
  --fail-on-attention
```

Create the approved baseline with the same `.audit/*` exclusion before committing it under `.audit/`; this keeps the baseline from becoming part of its own scan. Exit code `1` means at least one requested gate failed: attention is required or the comparison is not directly comparable. Exit code `2` means the input was invalid or execution/output failed. Upload the report from `$RUNNER_TEMP` even on failure so the limitation or attention message remains available.

## Compare a release branch with main

Create one snapshot from each clean checkout using identical options and the same stable scope ID, write both to a neutral temporary directory, then compare them with `--require-comparable`. The scope ID confirms that different absolute checkout roots represent the same intended scope. Never use it to equate different subdirectories or sparse and full checkouts.

## Audit multiple packages in a monorepo

Keep a single monorepo root and use repeatable root-relative path globs plus a distinct stable scope ID for each logical package. This avoids absolute-root ambiguity while keeping each baseline explicit:

```bash
python "$AUDIT_REPO/scripts/collect_repo_signals.py" . \
  --scan-mode tracked \
  --scope-id api-package \
  --include-path "packages/api/*" \
  --exclude-path "packages/api/generated/*" \
  --format json \
  --output "$RUNNER_TEMP/api.json"

python "$AUDIT_REPO/scripts/collect_repo_signals.py" . \
  --scan-mode tracked \
  --scope-id web-package \
  --include-path "packages/web/*" \
  --format json \
  --output "$RUNNER_TEMP/web.json"
```

Globs are case-sensitive and match the full root-relative POSIX path; `*` can match `/`, and exclusions win. Compare `api-package` only with another `api-package` snapshot collected with identical patterns, and likewise for `web-package`.

## Protect sensitive output

The tool never prints sensitive file contents, but reports may still reveal repository paths and filenames. Apply the same access controls and retention rules you use for CI logs and internal repository metadata.
