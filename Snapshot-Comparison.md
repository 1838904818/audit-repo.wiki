# Snapshot Comparison

Snapshots make repository hygiene changes reviewable instead of relying on memory. They are most useful before and after a migration, release-hardening pass, dependency refresh, or major refactor.

## Create comparable snapshots

Use the same path scope and collection settings both times:

```bash
python scripts/collect_repo_signals.py /path/to/repo \
  --format json \
  --output before.json

# Make or review repository changes.

python scripts/collect_repo_signals.py /path/to/repo \
  --format json \
  --output after.json

python scripts/compare_repo_signals.py before.json after.json --format markdown
```

Store snapshots outside the target repository when possible so the snapshot itself does not affect file counts or worktree state.

## What changes are compared

- Manifests, lockfiles, primary documentation, license, CI, CI action references, dependency update configuration, CODEOWNERS, containers, environment examples, and configured tools.
- Files scanned, configured scan file limit, test-file count, and total comment-style work markers.
- Sensitive-looking filenames and whether their Git tracking state changed.
- Large files added, removed, or resized.

## Attention items

The comparer raises a focused attention item when it sees one of these high-confidence conditions:

- Work markers increased.
- A sensitive-looking filename appeared or became tracked.
- A large file appeared.
- An existing large file grew by at least 5 MiB and at least 50 percent.
- CI, primary documentation, or a license disappeared.
- Test-file count fell from nonzero to zero.
- At least one scan was truncated by `--max-files`.

Attention is a review cue, not proof of a defect or vulnerability.

## Gate automation on attention

```bash
python scripts/compare_repo_signals.py before.json after.json \
  --format markdown \
  --output comparison.md \
  --fail-on-attention
```

The report is written even when the command returns `1`. Reserve this gate for workflows where every attention item should receive human review.

## Comparability limits

The report sets `summary.comparable` to `false` when:

- `--exclude-dir` values differ between snapshots.
- Recorded scan file limits differ, or only one snapshot records the limit.
- Large-file thresholds differ.
- Either collection hit its file limit.

Use a higher `--max-files` value when a report says a scan was truncated. Keep exclusion names and the large-file threshold in a shared script or CI configuration to prevent accidental drift.

The comparer does not reject different root paths, so you must ensure both snapshots represent the same intended scope. New v1.2.0 snapshots retain the complete large-file inventory and mark it complete. When an older snapshot has exactly 20 large-file entries and no completeness marker, the comparer suppresses uncertain additions and removals and reports a limitation. It also suppresses large-file additions and removals when either scan was truncated.

## Snapshot compatibility

Current snapshots use schema version `1`. The comparer accepts a missing schema version as legacy version 1, validates security-relevant field types, and rejects unsupported versions, malformed structures, and non-finite JSON numbers with exit code `2`.

Only JSON collector snapshots are supported; rendered Markdown reports cannot be used as comparison input. Without `--fail-on-attention`, a valid comparison returns `0` even when attention items are present.
