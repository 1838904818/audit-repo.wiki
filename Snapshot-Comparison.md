# Snapshot Comparison

Snapshots make repository hygiene changes reviewable instead of relying on memory. They are most useful before and after a migration, release-hardening pass, dependency refresh, or major refactor.

The current release is [v1.10.7](https://github.com/1838904818/audit-repo/releases/tag/v1.10.7), published from main commit [`479d552d17be6ef2c897819647440d643053ef44`](https://github.com/1838904818/audit-repo/commit/479d552d17be6ef2c897819647440d643053ef44). The release ZIP SHA-256 is `321c835d668f043cf1740c71dc5d523ac8dea9629ddadba60212c47027918779`, and the checksum sidecar SHA-256 is `c25ccdd356793a1ea93d2da5f0fa9f3bf9af17bf70bcd61fae25dadeac83bfc8`. v1.10.7 is the first immutable audit-repo Release and includes a GitHub-signed build-provenance attestation.

## Create comparable snapshots

Use the same logical path scope and collection settings both times. A project-qualified scope ID lets equivalent CI checkouts use different absolute roots:

```bash
python scripts/collect_repo_signals.py /path/to/repo \
  --scan-mode tracked \
  --scope-id acme/widget:whole-repository \
  --format json \
  --output /outside/repo/before.json

# Make or review repository changes.

python scripts/collect_repo_signals.py /path/to/repo \
  --scan-mode tracked \
  --scope-id acme/widget:whole-repository \
  --format json \
  --output /outside/repo/after.json

python scripts/compare_repo_signals.py \
  /outside/repo/before.json /outside/repo/after.json \
  --format markdown
```

Store snapshots outside the target repository when possible so the snapshot itself does not affect file counts. Worktree cleanliness is deliberately reported as `unknown` rather than invoking broader Git status machinery. Collect each side from a quiescent checkout: collection spans multiple filesystem operations, so concurrent writers can invalidate the point-in-time evidence even when all recorded comparison settings match.

## What changes are compared

- Manifests, lockfiles, primary documentation, license, CI, CI action references, dependency update configuration, CODEOWNERS, containers, environment examples, and configured tools.
- Logical scan scope: scan-semantics version, scan mode, include/exclude path globs, scope ID, absolute root, excluded directory names, and configured file limit.
- Files scanned, test-file count, and total comment-style work markers.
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
  --require-comparable \
  --fail-on-attention
```

The report is written before either gate is evaluated. `--fail-on-attention` returns `1` when attention items exist. `--require-comparable` also returns `1` when limitations mean the pair is not directly comparable; with both options, either condition fails the gate. Exit code `2` remains reserved for invalid input or execution/output errors. Use both gates in CI so a changed scope cannot silently bypass an attention gate.

## Pin the baseline's exact bytes

The one-command runner can verify an independently obtained expected SHA-256 before it parses or compares a baseline:

```bash
python scripts/check_repo.py /path/to/repo \
  --baseline /trusted/approved.json \
  --baseline-sha256 "$EXPECTED_BASELINE_SHA256" \
  --output-dir /outside/repo/audit-results \
  --require-comparable --fail-on-attention
```

The digest covers the exact raw bytes, including JSON whitespace, a byte-order mark, trailing newlines, and newline style. A match proves only that the file has the expected bytes. It does not prove authorship, freshness, review status, safety, comparability, or unambiguous JSON semantics, and it does not replace `--require-comparable`. A baseline and digest both supplied by the same untrusted pull-request checkout—or a digest calculated from that baseline in the same job—are not independent evidence. Obtain the expected digest through maintainer-controlled configuration or a separately verified artifact.

The runner opens the baseline once, verifies that the opened target is a regular file no larger than 64 MiB, and reads at most the limit plus one byte through that same file descriptor. A symbolic link is accepted when its opened target is an in-limit regular file; directories, devices, pipes, other special files, and oversized regular files are rejected. The runner checks the optional digest, parses those same accepted bytes as strict UTF-8 JSON, and keeps the validated object in memory. Digest format errors, mismatch, missing/unreadable input, non-regular input, oversized input, and invalid snapshots return `2` before managed-output creation or cleanup, default Action temporary-directory allocation, or GitHub Action output.

The one-descriptor, bounded read prevents path replacement between metadata checks and content reads and prevents file growth from bypassing the 64 MiB bound. Errors render untrusted snapshot, scan-root, and managed-output path context as one ASCII-only line capped at 500 characters, preventing control characters or long names from forging additional CI log lines or workflow commands.

## Runner preflight and current snapshot bytes

v1.10.1 introduced shared collection-option, scan-root, and Git-working-tree preflight between the runner and collector. Invalid limits, large-file thresholds, globs, scope IDs, roots, or Git-mode targets return `2` before managed-output creation or cleanup, default Action temporary-directory allocation, or GitHub Action output.

v1.10.2 extends that same preflight to `--exclude-dir`. Each exclusion must be one non-empty directory name; whitespace-only values, `/`, `\`, the exact dot segments `.` and `..`, and control characters are rejected. Matching remains case-insensitive, and a leading `-` remains valid when joined to the option, for example `--exclude-dir=--cache`. Existing managed reports and Action state survive these preflight failures; failures after preflight are outside that guarantee.

v1.10.3 requires unique JSON object keys at every nesting level. Standalone comparison inputs, runner baselines, and captured collector stdout use the same strict parser, so no entry point silently chooses first-value or last-value semantics. A duplicate-key runner baseline returns `2` before output creation or cleanup, default Action temporary-directory allocation, or GitHub Action output; a matching digest does not bypass that rejection.

v1.10.4 applies the same pre-output fail-closed timing to oversized and non-regular runner baselines. The optional digest and strict parser consume the same bytes captured by the single bounded read, so neither a second open nor a second baseline read can select different content.

Once preflight succeeds, the runner clears stale managed files, captures the collector's JSON stdout as bytes, strictly parses those exact bytes, and writes the same bytes to `snapshot.json`. This eliminates a write-then-reopen parse step and binds the comparison object and `snapshot.json` to the same captured bytes. Collector stdout is parsed after cleanup, so a duplicate-key or other invalid collector result remains a later failure outside the prior-output preservation guarantee. Collection is still not atomic; keep concurrent untrusted writers out of the checkout.

## Comparability limits

The report sets `summary.comparable` to `false` when:

- Scan modes, include globs, exclude globs, or scope IDs differ.
- Recorded scan-semantics versions differ, or only one snapshot records the version.
- Absolute roots differ without the same non-empty scope ID.
- `--exclude-dir` values differ between snapshots.
- Recorded scan file limits differ, or only one snapshot records the limit.
- Large-file thresholds differ.
- Either collection hit its file limit.
- Either snapshot has non-empty `scan_incomplete_reasons`, such as a Git-enumerated file that was missing from the working tree.
- A legacy snapshot may contain only a top-20 large-file inventory.

Use a higher `--max-files` value when a report says a scan was truncated. Keep the scan mode, scope ID, include/exclude patterns, excluded directory names, file limit, and large-file threshold in a shared script or CI configuration to prevent accidental drift.

A shared non-empty, project-qualified scope ID is an explicit assertion that different absolute roots represent the same repository and logical content. Do not reuse it across repositories, packages, or subdirectories. The legacy value `repository` is treated as unset and cannot authorize a cross-root comparison. A truncated scan is always incomplete. Git-based modes also record an incomplete-scan reason when Git enumerates a path that is absent from the working tree, which catches missing materialized files common in sparse checkouts; this is a coverage check, not a promise to identify every sparse-checkout configuration. Do not compare an incomplete checkout with a full checkout as if coverage were equivalent.

Not every limitation invalidates every signal. For example, if two scans used different positive file limits but neither was truncated, high-confidence logical changes can still be evaluated even though the settings mismatch remains visible and `summary.comparable` is false. Likewise, a large-file threshold mismatch prevents reliable additions and removals, while growth of a file present in both snapshots can still be evaluated; it does not invalidate unrelated documentation or CI changes. Scope changes and incomplete scans suppress high-confidence alerts that could be artifacts of changed coverage.

Version 1.2.0 and newer snapshots retain the complete large-file inventory and mark it complete. When an older snapshot has 20 or more large-file entries and no completeness marker, the comparer suppresses uncertain additions and removals and reports a limitation. It also suppresses large-file additions and removals when either scan was truncated.

## Snapshot compatibility

Current snapshots still use schema version `1`. Version 1.7.0 added `tool_version` and `scan_semantics_version`: differing tool releases remain comparable when their semantics version matches, while changed or one-sided semantics metadata is a limitation. Version 1.7.1 preserves both provenance records in comparison JSON, Markdown, and SARIF. Version 1.7.2 rejects empty, overlong, non-string, or control-character version metadata before report generation.

v1.9.0 advances scan semantics from 1 to 2 because manifest, lockfile, CI, test, and GitHub Action-reference classification changed. A v1.8.x baseline is therefore intentionally not directly comparable with a v1.9.0 snapshot, even at the same root. Review the classification changes and regenerate the approved baseline before restoring a comparability gate.

v1.9.1 advances scan semantics from 2 to 3 because Windows junctions and other reparse points are now excluded in every scan mode. A v1.9.0 baseline is intentionally not directly comparable with a v1.9.1 snapshot. Review the traversal boundary and regenerate the approved baseline before restoring a comparability gate.

v1.10.0 adds optional exact-byte baseline SHA-256 verification without changing snapshot schema 1 or scan semantics 3. v1.9.1 and v1.10.0 snapshots remain comparable when all recorded collection settings and logical scopes match.

v1.10.1 centralizes collection preflight and hardens argument forwarding without changing snapshot schema 1 or scan semantics 3. v1.9.1, v1.10.0, and v1.10.1 snapshots remain comparable when all recorded collection settings and logical scopes match.

v1.10.2 validates excluded directory names without changing snapshot schema 1 or scan semantics 3. Compatibility is limited to snapshots whose recorded settings are identical and still accepted by v1.10.2. Review and replace any newly rejected legacy exclusion, then collect a new approved baseline and current snapshot with the same accepted setting before restoring a comparability gate.

v1.10.3 rejects duplicate JSON object keys at every nesting level without changing snapshot schema 1 or scan semantics 3. Unambiguous snapshots remain compatible under the existing accepted settings-and-scope rules. Any stored snapshot containing duplicate object keys is invalid and must be regenerated from a reviewed, trusted source before comparison.

v1.10.4 limits external snapshots and runner baselines to regular files no larger than 64 MiB without changing snapshot schema 1 or scan semantics 3. Previously accepted regular, unambiguous snapshots within that bound remain compatible under the existing accepted settings-and-scope rules. Larger files and directories, devices, pipes, or other non-regular stored inputs must be replaced before comparison.

v1.10.5 normalizes LF- and CRLF-separated Action multiline inputs and strengthens the workflow-reference pin contract without changing snapshot schema 1 or scan semantics 3. These CI and forwarding changes do not alter valid snapshot signals; snapshots remain compatible when their recorded collection settings and logical scopes match and both inputs satisfy the existing v1.10.4 acceptance boundary.

v1.10.6 hardens the workflow-reference contract against YAML anchors, aliases, or tags that could obscure a dependency key, without changing snapshot schema 1 or scan semantics 3. This repository-contract change does not alter collection or comparison output; snapshots remain compatible under the same recorded-settings, logical-scope, and input-acceptance conditions as v1.10.5.

v1.10.7 rejects flow-style explicit mapping keys that resolve to `uses`, makes the GitHub Release immutable, and adds a GitHub-signed build-provenance attestation without changing snapshot schema 1 or scan semantics 3. These workflow and release-supply-chain changes do not alter collection or comparison output; snapshots remain compatible under the same recorded-settings, logical-scope, and input-acceptance conditions as v1.10.6.

Two legacy snapshots that both lack semantics metadata remain mutually comparable under legacy rules. The comparer accepts a missing schema version on a structurally valid legacy collector snapshot and infers historical defaults (`filesystem`, no path globs, no scope ID) when the newer scope fields are absent. The former implicit scope value `repository` provides no cross-root equivalence. Generic JSON objects, unsupported versions, malformed structures, duplicate object keys at any depth, duplicate large-file or sensitive-file paths, excessive count values, and non-finite JSON numbers are rejected with exit code `2`.

Comparability describes the scope information recorded in the snapshots. Effective global Git ignore configuration is not fingerprinted, so repeat `git-visible` comparisons must still use the same Git configuration. Incrementing the scan-semantics version is a maintained compatibility signal, not a byte-for-byte fingerprint of every collector rule.

Only JSON collector snapshots are supported; rendered Markdown reports cannot be used as comparison input. Without `--fail-on-attention`, a valid comparison returns `0` even when attention items are present. Without `--require-comparable`, limitations are reported but do not by themselves change the exit code.
