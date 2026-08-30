# Installation

## Requirements

- Codex or ChatGPT desktop for Skill use.
- Python 3.10 or newer for the standalone tools.
- Git if you choose clone-based installation or use the `git-visible`/`tracked` scan modes.

The Python tools use only the standard library.

## Option 1: ask the built-in installer

In Codex, ask:

```text
Use $skill-installer to install https://github.com/1838904818/audit-repo.
```

This is the simplest installation path.

## Option 2: clone into the user Skill directory

macOS or Linux:

```bash
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/1838904818/audit-repo.git "$HOME/.agents/skills/audit-repo"
```

Windows PowerShell:

```powershell
$skillRoot = Join-Path $HOME ".agents\skills"
New-Item -ItemType Directory -Force -Path $skillRoot | Out-Null
git clone https://github.com/1838904818/audit-repo.git (Join-Path $skillRoot "audit-repo")
```

To upgrade a clone-based installation later:

```bash
git -C "$HOME/.agents/skills/audit-repo" pull --ff-only
```

## Option 3: install a checksummed release archive

Download both `audit-repo-vX.Y.Z.zip` and `audit-repo-vX.Y.Z.zip.sha256` from [Releases](https://github.com/1838904818/audit-repo/releases). Verify before extracting.

The current [v1.10.2 release](https://github.com/1838904818/audit-repo/releases/tag/v1.10.2) targets commit [`28991974`](https://github.com/1838904818/audit-repo/commit/28991974b0476adf90a5977411e69d6a16f57b33). Its `audit-repo-v1.10.2.zip` SHA-256 is `984b9bf87a6a79dea79b7bab10d5392cdd9d4502c4825fa8fa275f109e8ff04f`; compare this value with the downloaded checksum file as well as verifying the archive itself.

Linux:

```bash
version=v1.10.2
sha256sum --check "audit-repo-${version}.zip.sha256"
mkdir -p "$HOME/.agents/skills"
unzip "audit-repo-${version}.zip" -d "$HOME/.agents/skills"
```

macOS:

```bash
version=v1.10.2
shasum -a 256 --check "audit-repo-${version}.zip.sha256"
mkdir -p "$HOME/.agents/skills"
unzip "audit-repo-${version}.zip" -d "$HOME/.agents/skills"
```

Windows PowerShell:

```powershell
$version = "v1.10.2"
$archive = "audit-repo-$version.zip"
$checksum = "audit-repo-$version.zip.sha256"
$expected = ((Get-Content $checksum -Raw).Trim() -split "\s+")[0]
$actual = (Get-FileHash $archive -Algorithm SHA256).Hash
if ($actual.ToLowerInvariant() -ne $expected.ToLowerInvariant()) {
    throw "SHA-256 checksum mismatch"
}
$skillRoot = Join-Path $HOME ".agents\skills"
New-Item -ItemType Directory -Force -Path $skillRoot | Out-Null
Expand-Archive $archive -DestinationPath $skillRoot
```

For an upgrade, extract into a temporary directory first, verify that it contains one top-level `audit-repo` directory, and replace the existing installation only after preserving any local changes.

## Invoke the Skill

Codex CLI or IDE extension:

```text
Use $audit-repo to audit this repository and prioritize the most important fixes.
```

You can also open `/skills` and select it. In ChatGPT desktop, type `@` and choose **Audit Repo**.

Codex may invoke the Skill automatically for repository health, release readiness, maintainability, security posture, technical debt, and audit comparison requests.

## Verify an installation

Check that these runtime files exist under `$HOME/.agents/skills/audit-repo`:

```text
SKILL.md
README.md
CHANGELOG.md
LICENSE
agents/openai.yaml
scripts/check_repo.py
scripts/collect_repo_signals.py
scripts/compare_repo_signals.py
references/check-selection.md
references/rubric.md
```

Then run:

```bash
python "$HOME/.agents/skills/audit-repo/scripts/collect_repo_signals.py" --help
```

Codex detects installed Skill changes automatically. If the Skill is still missing from the picker, restart Codex and confirm that `SKILL.md` is directly inside the `audit-repo` directory rather than nested one level deeper.
