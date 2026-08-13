# Automation Recipes

These recipes assume a verified, version-pinned `audit-repo` checkout is available. Avoid downloading an unpinned branch during a trusted CI job.

## Save an audit artifact

```bash
AUDIT_REPO="$HOME/.agents/skills/audit-repo"
python "$AUDIT_REPO/scripts/collect_repo_signals.py" . \
  --format markdown \
  --output repository-audit.md
```

The Markdown file is suitable for a build artifact, issue attachment, or GitHub Actions job summary:

```bash
cat repository-audit.md >> "$GITHUB_STEP_SUMMARY"
```

## Keep collection settings stable

Put the full command in a repository script instead of repeating options manually:

```bash
python "$AUDIT_REPO/scripts/collect_repo_signals.py" . \
  --format json \
  --max-files 100000 \
  --exclude-dir generated \
  --exclude-dir test-fixtures \
  --large-file-mib 10 \
  --output current-audit.json
```

Stable settings make snapshots directly comparable.

## Review regressions in CI

Keep an approved baseline outside generated/build directories, collect the current state, and compare:

```bash
python "$AUDIT_REPO/scripts/collect_repo_signals.py" . \
  --format json \
  --output current-audit.json

python "$AUDIT_REPO/scripts/compare_repo_signals.py" \
  approved-audit.json current-audit.json \
  --format markdown \
  --output audit-comparison.md \
  --fail-on-attention
```

Exit code `1` means attention is required; exit code `2` means the comparison could not be trusted. Treat these outcomes differently in automation logs.

## Compare a release branch with main

Create one snapshot from each clean checkout using identical options, then compare the JSON files from a neutral working directory. This avoids contaminating either repository with generated snapshots and makes changes such as removed CI, tests, policies, or new large files easy to review.

## Audit multiple packages in a monorepo

Run the collector once at the monorepo root for shared policies and automation, then run it on selected package directories for package-level manifests and tests:

```bash
python "$AUDIT_REPO/scripts/collect_repo_signals.py" . --format json --output root.json
python "$AUDIT_REPO/scripts/collect_repo_signals.py" packages/api --format json --output api.json
python "$AUDIT_REPO/scripts/collect_repo_signals.py" packages/web --format json --output web.json
```

Do not compare snapshots from different scopes as though they represented a before/after pair.

## Protect sensitive output

The tool never prints sensitive file contents, but reports may still reveal repository paths and filenames. Apply the same access controls and retention rules you use for CI logs and internal repository metadata.
