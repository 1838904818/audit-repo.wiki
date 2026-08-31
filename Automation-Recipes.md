# Automation Recipes

These recipes assume a verified, version-pinned `audit-repo` checkout is available. Avoid downloading an unpinned branch during a trusted CI job.

The current release is [v1.10.7](https://github.com/1838904818/audit-repo/releases/tag/v1.10.7), published from main commit [`479d552d17be6ef2c897819647440d643053ef44`](https://github.com/1838904818/audit-repo/commit/479d552d17be6ef2c897819647440d643053ef44). The ZIP SHA-256 is `321c835d668f043cf1740c71dc5d523ac8dea9629ddadba60212c47027918779`; the checksum sidecar SHA-256 is `c25ccdd356793a1ea93d2da5f0fa9f3bf9af17bf70bcd61fae25dadeac83bfc8`. Verify the downloaded archive before extraction.

## Use the GitHub Action

The shortest GitHub Actions setup uses the repository's composite Action. Pin the released version:

```yaml
- uses: 1838904818/audit-repo@v1.10.7
  id: audit
  with:
    scan-mode: tracked
    scope-id: ${{ github.repository }}:whole-repository
```

The runner must provide Python 3.10 or newer. CI tests Python 3.10 and 3.14 on Linux, Windows, and macOS, plus Python 3.11 through 3.13 on Linux. The Action does not install project dependencies and starts Python in isolated mode. When `output-dir` is omitted, it creates a unique directory under `RUNNER_TEMP` instead of writing into the audited checkout. It exposes `snapshot`, `report`, `comparison`, `sarif`, `attention-count`, `comparable`, `tool-version`, and `scan-semantics-version` outputs so the calling workflow can publish files, upload SARIF, or record provenance without parsing JSON.

For an approved JSON baseline, add `baseline`, an independently managed `baseline-sha256`, `fail-on-attention: "true"`, and `require-comparable: "true"`. Validate the configured digest explicitly because an unset Actions variable expands to an empty value, which means no digest pin was requested:

```yaml
- name: Validate baseline digest configuration
  shell: bash
  env:
    EXPECTED_BASELINE_SHA256: ${{ vars.AUDIT_BASELINE_SHA256 }}
  run: |
    [[ "$EXPECTED_BASELINE_SHA256" =~ ^[0-9A-Fa-f]{64}$ ]] || exit 2

- uses: 1838904818/audit-repo@v1.10.7
  with:
    baseline: .audit/approved-audit.json
    baseline-sha256: ${{ vars.AUDIT_BASELINE_SHA256 }}
    scan-mode: tracked
    scope-id: ${{ github.repository }}:whole-repository
    exclude-paths: |
      .audit/*
    fail-on-attention: "true"
    require-comparable: "true"
```

Policy inputs accept only the exact strings `true` and `false`; enabling either gate without a non-empty baseline is rejected before the output directory or managed artifacts change. The digest covers exact raw bytes and is meaningful only when its expected value comes from maintainer-controlled settings or another channel independent of the baseline. A digest calculated from the same untrusted baseline in the job does not authenticate it. A match does not prove authorship, freshness, review status, safety, or comparability, so keep provenance verification and `require-comparable`. The `include-paths`, `exclude-paths`, and `exclude-dirs` inputs accept LF- or CRLF-separated values. The Action removes only the terminating CR from each CRLF line; an embedded control character remains invalid and fails closed.

The v1.10.5 repository contract checks every workflow `uses:` entry, including named external steps and reusable workflows. External references must be unquoted canonical values pinned to a complete 40-character hexadecimal commit SHA. Non-canonical indentation, flow-style mappings, quoted mapping keys, and explicit mapping-key syntax fail closed. Text such as `uses:` inside a YAML block scalar is excluded from this policy surface so a script or description does not create a false action reference.

GitHub officially supports YAML anchors and aliases in Actions workflows. v1.10.6 therefore fails closed when anchors, aliases, or tags could disguise a dependency-bearing `uses` mapping key. Safe anchors used for whole-job mappings or ordinary `env` and matrix values remain accepted. Block-scalar script or description bodies are still excluded from the dependency surface even when the scalar header carries an anchor or tag, so their text is not mistaken for a workflow dependency.

v1.10.7 also rejects explicit mapping-key syntax inside flow collections, including `{ ? uses: owner/project@main }`, because a YAML parser can turn it into a real dependency key. It is the first repository Release protected by GitHub release immutability: the tag and assets cannot be changed after publication, and `gh release verify v1.10.7` validates GitHub's signed attestation for the tag object and both asset digests.

v1.10.3 rejects duplicate JSON object keys at every nesting level in any snapshot input. A matching `baseline-sha256` only proves the ambiguous file's exact bytes; it cannot decide which duplicate value was intended and does not make the snapshot valid. In the composite Action, duplicate-key rejection with either an existing explicit `output-dir` or omitted `output-dir` occurs before managed output or `GITHUB_OUTPUT` changes: existing files remain byte-for-byte unchanged, no default temporary result is allocated, and public Action outputs remain empty. Regenerate an older ambiguous snapshot from a trusted source instead of choosing one duplicate value from the untrusted file.

v1.10.4 requires every external comparison snapshot and runner baseline to open as a regular file no larger than 64 MiB. A symbolic link remains valid only when the target reached by the opened descriptor is an in-limit regular file. The reader checks that same descriptor with `fstat` and reads no more than one byte beyond the limit, so replacing the path after open or growing the file after the initial size check cannot bypass the bound. The runner computes the optional digest and performs strict JSON parsing from the same captured bytes; a size, type, digest, or parse rejection occurs before managed output changes, default temporary-result allocation, or `GITHUB_OUTPUT` writes.

Error context derived from untrusted snapshot, scan-root, and managed-output paths is rendered as ASCII, with control characters escaped and each value limited to 500 characters. A crafted filename therefore cannot create another CI log line or workflow command.

Each non-empty `exclude-dirs` line must be one directory name, not a path. Empty Action-input lines are ignored, but whitespace-only values, `/` or `\` path separators, `.` and `..`, and control characters are rejected. Matching remains case-insensitive. A leading hyphen is valid; the Action and CLI forward it as one token such as `--exclude-dir=--cache` so it cannot be parsed as another option.

Scope IDs are unset by default. Set one only when equivalent checkouts at different resolved roots need comparison, and qualify it with the repository or project identity. The legacy value `repository` is treated as unset and cannot authorize cross-root comparison.

## Use the one-command runner

Outside GitHub Actions, create both JSON and Markdown outputs with one command. The example uses the standard Skill installation path; set `AUDIT_REPO` explicitly when using another verified checkout:

```bash
AUDIT_REPO="${AUDIT_REPO:-$HOME/.agents/skills/audit-repo}"
AUDIT_TMP="${RUNNER_TEMP:-${TMPDIR:-/tmp}}"
python "$AUDIT_REPO/scripts/check_repo.py" . \
  --scan-mode tracked \
  --scope-id acme/widget:whole-repository \
  --output-dir "$AUDIT_TMP/audit-repo"
```

Add `--baseline approved.json --baseline-sha256 "$EXPECTED_BASELINE_SHA256" --fail-on-attention --require-comparable` for a digest-pinned gated comparison. The runner writes `snapshot.json`, `report.md`, and, for comparisons, both `comparison.json` and `comparison.sarif`.

The runner and collector share validation for file limits, large-file thresholds, include/exclude globs, excluded directory names, scope IDs, scan-root availability, and Git-mode worktree eligibility. The runner completes that shared preflight before it creates or clears managed output or appends Action outputs, so an invalid exclusion exits with status `2` while existing reports and `GITHUB_OUTPUT` remain unchanged. The three-platform composite-Action matrix covers both an existing explicit output directory and omitted `output-dir`: it checks byte-for-byte preservation and verifies that the default path allocates no temporary results, while all public Action outputs remain empty.

The runner also preflights all four managed paths before a new run. Other entries in the output directory are preserved; a directory occupying one managed path causes exit code `2` without deleting any sibling artifact. Baseline digest/parse failures occur before output allocation or mutation, and the Action does not allocate its unique default directory until that preflight succeeds. Output paths that traverse a symbolic link or Windows reparse point anywhere inside the scanned root or its entire containing Git worktree are rejected before managed output is removed. In Action mode, `GITHUB_OUTPUT` must not equal or alias the baseline or a managed artifact.

After stale managed files are cleared, the runner asks the collector for JSON on standard output. The parent process parses those exact bytes first and then writes the same bytes unchanged to `snapshot.json`; a nonzero collector subprocess status is normalized to runner exit code `2` and cannot be mistaken for exit code `1`, which remains reserved for a requested policy gate.

Run collection against a quiescent checkout. Filesystem evidence is gathered across multiple operations, so a concurrent writer can invalidate earlier path, identity, or size observations; use an isolated checkout when concurrent changes cannot be excluded.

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
  --scope-id acme/widget:whole-repository \
  --format markdown \
  --output "$AUDIT_REPORT"
```

The Markdown file is suitable for a build artifact, issue attachment, or GitHub Actions job summary:

```bash
cat "$AUDIT_REPORT" >> "$GITHUB_STEP_SUMMARY"
```

Using `$RUNNER_TEMP` keeps generated reports outside the checkout, so filesystem inventory does not count its own output. Worktree cleanliness is intentionally reported as `unknown`; the collector does not run `git status`.

## Keep collection settings stable

Put the full command in a repository script instead of repeating options manually:

```bash
python "$AUDIT_REPO/scripts/collect_repo_signals.py" . \
  --scan-mode tracked \
  --scope-id acme/widget:whole-repository \
  --format json \
  --max-files 100000 \
  --exclude-dir generated \
  --exclude-dir test-fixtures \
  --exclude-dir=--cache \
  --large-file-mib 10 \
  --output "$RUNNER_TEMP/current-audit.json"
```

Stable settings make snapshots directly comparable. `tracked` omits all untracked files but still includes an ignored file that was explicitly force-added to Git. Use `filesystem` instead when accidental ignored or untracked files are part of the coverage goal.

## Review regressions in CI

Keep an approved baseline outside generated/build directories, collect the current state, and compare:

```bash
python "$AUDIT_REPO/scripts/collect_repo_signals.py" . \
  --scan-mode tracked \
  --scope-id acme/widget:whole-repository \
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

Create the approved baseline with the same `.audit/*` exclusion before committing it under `.audit/`; this keeps the baseline from becoming part of its own scan. In pull-request automation, load that file from the protected base ref rather than trusting the proposed checkout's copy. Exit code `1` means at least one requested gate failed: attention is required or the comparison is not directly comparable. Exit code `2` means the input was invalid or execution/output failed. Upload the report from `$RUNNER_TEMP` even on failure so the limitation or attention message remains available.

v1.9.0 advances scan semantics to version 2. Snapshots produced by v1.8.x intentionally compare with a limitation, even at the same root. Review the new classification rules and regenerate the approved baseline before re-enabling `--require-comparable`.

v1.9.1 advances scan semantics to version 3 because Windows reparse-point traversal is now excluded consistently with symbolic links. A v1.9.0 baseline therefore also produces a deliberate limitation; review the boundary change and regenerate it before restoring the gate.

v1.10.0 adds the optional digest pin. v1.10.1 adds shared fail-closed collection preflight and safer argument forwarding without changing snapshot schema 1 or scan semantics 3. Existing v1.9.1 and v1.10.0 baselines remain compatible when all other settings and logical scope match.

v1.10.2 validates excluded directory names without changing snapshot schema 1 or scan semantics 3. Snapshots made with identical settings that v1.10.2 still accepts remain comparable; review and replace a newly rejected legacy exclusion before collecting its next comparison snapshot.

v1.10.3 keeps snapshot schema 1 and scan semantics 3. Non-ambiguous snapshots with identical settings that v1.10.3 accepts remain compatible; any legacy snapshot containing a duplicate object key is now rejected at every level and must be regenerated from trusted source data before comparison.

v1.10.4 also keeps snapshot schema 1 and scan semantics 3. Previously accepted, unambiguous regular snapshots no larger than 64 MiB remain compatible under the same settings-and-scope rules; replace larger or non-regular stored inputs before comparison.

v1.10.5 keeps snapshot schema 1 and scan semantics 3. LF/CRLF Action-input normalization and the stricter workflow `uses:` pin contract do not change snapshot comparability.

v1.10.6 keeps snapshot schema 1 and scan semantics 3. Its anchor, alias, and tag hardening changes only the repository workflow-pin contract; v1.10.5 LF/CRLF Action-input behavior remains supported, and valid snapshot comparability is unchanged.

v1.10.7 keeps snapshot schema 1 and scan semantics 3. Flow explicit-key rejection and immutable Release verification affect repository supply-chain controls only; valid snapshot comparability remains unchanged.

## Compare a release branch with main

Create one snapshot from each checkout using identical options and the same project-qualified scope ID, write both to a neutral temporary directory, then compare them with `--require-comparable`. The scope ID asserts that different absolute checkout roots represent the same intended scope. Never use it to equate different repositories, subdirectories, or sparse and full checkouts. The legacy value `repository` is treated as unset for cross-root authorization.

## Audit multiple packages in a monorepo

Keep a single monorepo root and use repeatable root-relative path globs plus a distinct stable scope ID for each logical package. This avoids absolute-root ambiguity while keeping each baseline explicit:

```bash
python "$AUDIT_REPO/scripts/collect_repo_signals.py" . \
  --scan-mode tracked \
  --scope-id acme/monorepo:api-package \
  --include-path "packages/api/*" \
  --exclude-path "packages/api/generated/*" \
  --format json \
  --output "$RUNNER_TEMP/api.json"

python "$AUDIT_REPO/scripts/collect_repo_signals.py" . \
  --scan-mode tracked \
  --scope-id acme/monorepo:web-package \
  --include-path "packages/web/*" \
  --format json \
  --output "$RUNNER_TEMP/web.json"
```

Globs are case-sensitive and match the full root-relative POSIX path; `*` can match `/`, and exclusions win. Compare `acme/monorepo:api-package` only with another snapshot using that exact qualified ID and identical patterns, and likewise for the web package.

## Protect sensitive output

The tool never prints sensitive file contents, but reports may still reveal repository paths and filenames. Apply the same access controls and retention rules you use for CI logs and internal repository metadata.
