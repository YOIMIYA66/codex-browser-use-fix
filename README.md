<div align="center">

# codex-browser-use-fix

**Windows troubleshooting runbook and PowerShell scripts for repairing Codex Desktop bundled `Browser`, `Chrome`, and `Computer Use` plugins.**

[![Platform: Windows](https://img.shields.io/badge/Platform-Windows%20%C2%B7%20PowerShell-0078D4?style=flat-square)](scripts/check-codex-browser-health.ps1)
[![Scope: Browser / Chrome / CUA](https://img.shields.io/badge/Plugins-Browser%20%C2%B7%20Chrome%20%C2%B7%20CUA-1f232b?style=flat-square)](#30-second-triage-table)
[![Mode: Read-Only First](https://img.shields.io/badge/Recovery-Read--Only%20Check%20%E2%86%92%20Atomic%20Repair-2ea043?style=flat-square)](#quick-start)

**English** · [简体中文](README.zh-CN.md)

[AI Prompt](#one-click-ai-troubleshooting-prompt) · [Triage Table](#30-second-triage-table) · [Decision Flow](#troubleshooting-flow) · [Quick Start](#quick-start) · [Runbooks & Scripts](#runbooks--scripts) · [Fallback Scripts](#manual-fallbacks--legacy-recovery) · [FAQ](#faq)

</div>

---

All paths and examples are sanitized. Replace placeholders such as `<Codex install directory>`, `<version>`, and `%USERPROFILE%` with values from your own machine.

## One-Click AI Troubleshooting Prompt

Using **Codex**, **Claude Code**, **Cursor**, or another local Windows coding agent? Click the copy icon in the top-right corner of the box below and paste it directly to your AI assistant:

```text
Please diagnose and repair my Windows Codex Desktop bundled Browser / Chrome / Computer Use plugins using the runbook and scripts in https://github.com/YOIMIYA66/codex-browser-use-fix.

Follow these strict steps and guardrails:
1. Clone or pull the repo locally, read README.md and the relevant docs/, and start with the read-only health check:
   powershell -ExecutionPolicy Bypass -File .\scripts\check-codex-browser-health.ps1
2. Report the exact versions across all layers (Desktop AppX, active openai-bundled runtime marketplace, EFS encryption attribute, and installed browser / chrome / computer-use cache) before changing anything.
3. Prefer Codex Desktop's native reconciliation first:
   - If config.toml points to a versioned WindowsApps directory or an older manual snapshot, back up %USERPROFILE%\.codex\config.toml first, remove the stale marketplace registration, and ask me to fully quit Codex Desktop (including the system tray icon) and relaunch it.
4. Only if native reconciliation fails after full restart, take the targeted repair path after explaining the plan and getting my approval:
   - Missing Desktop/CUA runtime (bin\<hash> or runtimes\cua_node\<hash>) or missing Chrome Native Host: dry-run .\scripts\repair-codex-chrome-runtime.ps1 -WhatIf first, then run without -WhatIf after approval, and have me fully restart Desktop.
   - Persistent marketplace version drift or EFS error 6000: follow docs/update-safe-bundled-marketplace.md (backup -> robocopy /XJ /COPY:DAT /DCOPY:DAT /A-:E staging -> full SHA-256 verification -> atomic swap -> one-shot codex plugin add).
5. Hard rules — NEVER do the following:
   - Do NOT add the removed `remote_control = true` feature on current Browser / Chrome builds.
   - Do NOT create scheduled tasks that repeatedly run `codex plugin add chrome@openai-bundled`.
   - Do NOT check legacy registry key `com.openai.codex`; verify `com.openai.codexextension` instead.
   - Do NOT rewrite %USERPROFILE%\.codex\config.toml with full `Set-Content` (may corrupt non-ASCII project paths); always validate TOML syntax with Python `tomllib` after any edit.
   - Do NOT delete `plugins\cache\openai-bundled\chrome\latest` upfront while Chrome may lock `extension-host.exe`.
6. Finish by rerunning `check-codex-browser-health.ps1`, verifying `codex debug prompt-input "test browser and chrome plugins"`, and checking live navigation (quoting `--profile-directory="Profile 1"` if Chrome profiles contain spaces). Report backup paths, changed files, and verification output.
```

---

## 30-Second Triage Table

| Symptom | Likely Layer Out of Sync | First Action / Runbook |
|---|---|---|
| `Browser` / `Chrome` disappeared after Codex Desktop update, or `plugin is not installed` | Bundled marketplace still points to an older AppX version or manual snapshot | Run [`check-codex-browser-health.ps1`](scripts/check-codex-browser-health.ps1), remove stale registration, then fully restart Desktop |
| Desktop restarted repeatedly, yet `openai-bundled` or `codex plugin list --json` stays on old plugin versions | AppX → user-side marketplace drift or EFS-encrypted snapshot (Windows error 6000) | Follow [Update-safe bundled marketplace](docs/update-safe-bundled-marketplace.md#follow-up-incident-desktop-did-not-materialize-the-current-marketplace) or [26.901 drift recovery (zh-CN)](docs/26.901-marketplace-drift-and-backup-cleanup.zh-CN.md) |
| Chrome extension & plugin installed, UI shows `Failed to install plugin`, or Google Chrome row is disabled | Missing AppX-derived `%LOCALAPPDATA%\OpenAI\Codex\bin\<hash>` / `runtimes\cua_node\<hash>` or Native Host | Run [`repair-codex-chrome-runtime.ps1 -WhatIf`](scripts/repair-codex-chrome-runtime.ps1) → [Chrome Native Host repair](docs/chrome-native-host-runtime-repair.md) · [26.721 → 26.727 postmortem (zh-CN)](docs/26.721-to-26.727-browser-recovery.zh-CN.md) |
| Native Host manifest and registry look healthy, but `@chrome` cannot connect to Chrome | Wrong Native Host key checked (`com.openai.codex` vs `com.openai.codexextension`), Chrome closed, or unquoted profile name | Check `com.openai.codexextension`, launch Chrome with quoted `--profile-directory`, and run [live verification](docs/26.810-chrome-live-verification.zh-CN.md) |
| Legacy build still shipping `browser-use@openai-bundled` with `remote_control` feature | Old `browser-use` cache or `config.toml` entry missing | Expand [Legacy `browser-use` recovery](#manual-fallbacks--legacy-recovery) below |

---

## Troubleshooting Flow

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/troubleshooting-flow-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/troubleshooting-flow-light.svg" />
    <img src="docs/assets/troubleshooting-flow-light.svg" alt="Codex Desktop Browser and Chrome troubleshooting decision flow" width="100%" />
  </picture>
</p>

<sub>Automatically adapts to your GitHub light or dark theme.</sub>

---

## Quick Start

### 1. Run the Read-Only Health Check

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\check-codex-browser-health.ps1
```

The script compares your installed `OpenAI.Codex` AppX package against the registered `openai-bundled` runtime marketplace, checks EFS encryption flags, and verifies `browser`, `chrome`, and `computer-use` versions across package, runtime, and installed cache layers.

### 2. Let Codex Desktop Reconcile Natively First

Current Codex Desktop builds own the `openai-bundled` lifecycle and automatically materialize an AppX-specific runtime workspace:

```text
%USERPROFILE%\.codex\.tmp\bundled-marketplaces\openai-bundled-appx-<desktop-version>
```

If `config.toml` still points at a versioned `WindowsApps` install directory or a manual `%USERPROFILE%\.codex\marketplaces\openai-bundled\<old-version>` snapshot:

1. Back up `%USERPROFILE%\.codex\config.toml`.
2. Remove the stale marketplace registration:
   ```powershell
   codex plugin marketplace remove openai-bundled
   ```
3. Fully quit Codex Desktop (including the system tray icon), relaunch it, and rerun `check-codex-browser-health.ps1`.

> [!IMPORTANT]
> - **Do not** add `remote_control = true` on current `Browser` / `Chrome` builds; `remote_control` was removed from current CLI builds and applies only to legacy `browser-use`.
> - **Do not** schedule recurring `codex plugin add chrome@openai-bundled` jobs; CLI install does not replace Desktop's Native Messaging Host reconciliation.
> - **Do not** check legacy registry key `com.openai.codex`; the current Chrome Native Host name is **`com.openai.codexextension`**.

### 3. Run Targeted Repair (Only When Native Sync Fails)

- **Missing Desktop / CUA runtime (`bin\<hash>` or `runtimes\cua_node\<hash>`)** — dry-run first, then apply:
  ```powershell
  powershell -ExecutionPolicy Bypass -File .\scripts\repair-codex-chrome-runtime.ps1 -WhatIf
  powershell -ExecutionPolicy Bypass -File .\scripts\repair-codex-chrome-runtime.ps1
  ```
  The script stages files via `robocopy /A-:E /XJ`, validates SHA-256 and zero EFS encryption, moves directories atomically, and runs smoke tests on `codex.exe`, `node.exe`, and `node_repl.exe`. Fully quit and restart Codex Desktop afterward so it can reconcile `com.openai.codexextension`.
- **Marketplace drift after repeated restarts** — follow the one-shot staged recovery in [Update-safe bundled marketplace](docs/update-safe-bundled-marketplace.md#follow-up-incident-desktop-did-not-materialize-the-current-marketplace).

### 4. Verify Plugin Loading & Live Navigation

```powershell
codex debug prompt-input "test browser and chrome plugins" | Select-String -Pattern "browser:browser|chrome:Chrome|failed to load plugin|plugin is not installed"
```

Expected signals:

```text
browser:browser -> ...\plugins\cache\openai-bundled\browser\latest\skills\browser\SKILL.md
chrome:Chrome   -> ...\plugins\cache\openai-bundled\chrome\latest\skills\chrome\SKILL.md
```

If launching Chrome manually to test `@chrome`, quote profile names that contain spaces (unquoted `--profile-directory=Profile 1` can open the wrong profile):

```powershell
Start-Process -FilePath "C:\Program Files\Google\Chrome\Application\chrome.exe" -ArgumentList '--profile-directory="Profile 1" --new-window about:blank'
```

Confirm both in-app `Browser` and external `Chrome` extension can open `https://example.com/` and read title `"Example Domain"`.

---

## Runbooks & Scripts

| File | Purpose |
|---|---|
| [`scripts/check-codex-browser-health.ps1`](scripts/check-codex-browser-health.ps1) | Read-only check comparing AppX, runtime marketplace, EFS attributes, and `browser` / `chrome` / `computer-use` versions |
| [`scripts/repair-codex-chrome-runtime.ps1`](scripts/repair-codex-chrome-runtime.ps1) | `-WhatIf`-capable atomic recovery and smoke test for Desktop `bin\<hash>` and `runtimes\cua_node\<hash>` |
| [`docs/update-safe-bundled-marketplace.md`](docs/update-safe-bundled-marketplace.md) | Update-safe marketplace lifecycle, EFS error 6000 diagnosis, and one-shot staged recovery |
| [`docs/chrome-native-host-runtime-repair.md`](docs/chrome-native-host-runtime-repair.md) | Repair runbook when Chrome plugin installs but Native Host manifest/registry key are missing |
| [`docs/26.721-to-26.727-browser-recovery.zh-CN.md`](docs/26.721-to-26.727-browser-recovery.zh-CN.md) | Postmortem (zh-CN): why the Google Chrome row turns disabled after `26.721 → 26.727` |
| [`docs/26.810-chrome-live-verification.zh-CN.md`](docs/26.810-chrome-live-verification.zh-CN.md) | Live end-to-end verification checklist (zh-CN) on `26.810` across all version layers |
| [`docs/26.901-marketplace-drift-and-backup-cleanup.zh-CN.md`](docs/26.901-marketplace-drift-and-backup-cleanup.zh-CN.md) | Postmortem (zh-CN): `26.901` marketplace drift, atomic switch, and backup cleanup |
| [`browser-use-plugin-tutorial.html`](browser-use-plugin-tutorial.html) | Standalone HTML version of the guide |

---

## Manual Fallbacks & Legacy Recovery

<details>
<summary><strong>Last-resort fallback: hash-aware Browser / Chrome plugin cache sync & TOML check</strong></summary>

Use this only when Codex Desktop repeatedly fails to generate a matching runtime marketplace after full restarts.

Check the installed AppX plugin versions first:

```powershell
$package = Get-AppxPackage -Name OpenAI.Codex | Sort-Object Version -Descending | Select-Object -First 1
$browserPlugin = Join-Path $package.InstallLocation "app\resources\plugins\openai-bundled\plugins\browser"
$chromePlugin = Join-Path $package.InstallLocation "app\resources\plugins\openai-bundled\plugins\chrome"
Get-Content (Join-Path $browserPlugin ".codex-plugin\plugin.json") -Raw
Get-Content (Join-Path $chromePlugin ".codex-plugin\plugin.json") -Raw
```

Sync `browser` and `chrome` by SHA-256 without deleting `latest` upfront (prevents partial-delete failure if `extension-host.exe` is locked by Chrome):

```powershell
$ErrorActionPreference = "Stop"

$package = Get-AppxPackage -Name OpenAI.Codex | Sort-Object Version -Descending | Select-Object -First 1

function Get-Sha256Hex {
  param([Parameter(Mandatory = $true)][string]$Path)
  (Get-FileHash -LiteralPath $Path -Algorithm SHA256).Hash
}

function Sync-TreeByHash {
  param(
    [Parameter(Mandatory = $true)][string]$Source,
    [Parameter(Mandatory = $true)][string]$Destination
  )

  New-Item -ItemType Directory -Force -Path $Destination | Out-Null
  $srcRoot = (Resolve-Path -LiteralPath $Source).Path.TrimEnd('\')
  $dstRoot = (Resolve-Path -LiteralPath $Destination).Path.TrimEnd('\')
  $failed = @()

  Get-ChildItem -LiteralPath $srcRoot -Force -Recurse -Directory | ForEach-Object {
    $rel = $_.FullName.Substring($srcRoot.Length).TrimStart('\')
    New-Item -ItemType Directory -Force -Path (Join-Path $dstRoot $rel) | Out-Null
  }

  Get-ChildItem -LiteralPath $srcRoot -Force -Recurse -File | ForEach-Object {
    $sourcePath = $_.FullName
    $rel = $sourcePath.Substring($srcRoot.Length).TrimStart('\')
    $target = Join-Path $dstRoot $rel
    New-Item -ItemType Directory -Force -Path (Split-Path -Parent $target) | Out-Null

    $sameHash = $false
    if (Test-Path -LiteralPath $target) {
      try {
        $sameHash = (Get-Sha256Hex $sourcePath) -eq (Get-Sha256Hex $target)
      } catch {
        $sameHash = $false
      }
    }

    if (-not $sameHash) {
      try {
        [System.IO.File]::WriteAllBytes($target, [System.IO.File]::ReadAllBytes($sourcePath))
      } catch {
        $failed += [pscustomobject]@{ source = $sourcePath; target = $target; error = $_.Exception.Message }
      }
    }
  }

  if ($failed.Count -gt 0) {
    $failed | ConvertTo-Json -Depth 4
    throw "Failed to sync $($failed.Count) file(s). Close Chrome/Codex and rerun if hashes differ."
  }
}

foreach ($plugin in @("browser", "chrome")) {
  $pluginSrc = Join-Path $package.InstallLocation "app\resources\plugins\openai-bundled\plugins\$plugin"
  $manifestPath = Join-Path $pluginSrc ".codex-plugin\plugin.json"

  if (!(Test-Path -LiteralPath $manifestPath)) {
    Write-Warning "Skipped missing package plugin: $plugin"
    continue
  }

  $version = (Get-Content -LiteralPath $manifestPath -Raw | ConvertFrom-Json).version
  Sync-TreeByHash -Source $pluginSrc -Destination "$env:USERPROFILE\.codex\.tmp\bundled-marketplaces\openai-bundled\plugins\$plugin"
  Sync-TreeByHash -Source $pluginSrc -Destination "$env:USERPROFILE\.codex\plugins\cache\openai-bundled\$plugin\$version"
  Sync-TreeByHash -Source $pluginSrc -Destination "$env:USERPROFILE\.codex\plugins\cache\openai-bundled\$plugin\latest"
}

codex features list | Select-String -Pattern "plugins|browser_use|in_app_browser|computer_use"
codex debug prompt-input "test browser and chrome plugins" | Select-String -Pattern "browser:browser|chrome:Chrome|failed to load plugin|plugin is not installed"
```

Keep these plugin entries in `%USERPROFILE%\.codex\config.toml`:

```toml
[plugins."chrome@openai-bundled"]
enabled = true

[plugins."browser@openai-bundled"]
enabled = true
```

> Avoid rewriting the entire `config.toml` with PowerShell `Set-Content` when `[projects.'...']` contains non-ASCII paths. Always back up and validate TOML syntax afterward:

```powershell
Copy-Item "$env:USERPROFILE\.codex\config.toml" "$env:USERPROFILE\.codex\config.toml.bak-before-browser-plugin-repair" -Force

@'
import pathlib, tomllib
p = pathlib.Path.home() / ".codex" / "config.toml"
tomllib.loads(p.read_text(encoding="utf-8-sig"))
print("config toml ok")
'@ | python -
```

</details>

<details>
<summary><strong>Legacy compatibility: older Codex builds shipping <code>browser-use@openai-bundled</code></strong></summary>

Applies **only** when your Codex build still ships `openai-bundled\plugins\browser-use` and `codex features list` still lists `remote_control`.

1. **Mirror `openai-bundled` to `%USERPROFILE%\.codex\.tmp\bundled-marketplaces\openai-bundled`** (binary copy avoids WindowsApps attribute issues):
   ```powershell
   $src = "<Codex install directory>\app\resources\plugins\openai-bundled"
   $dst = "$env:USERPROFILE\.codex\.tmp\bundled-marketplaces\openai-bundled"
   New-Item -ItemType Directory -Force -Path $dst | Out-Null
   $srcRoot = (Resolve-Path -LiteralPath $src).Path.TrimEnd('\')
   $dstRoot = (Resolve-Path -LiteralPath $dst).Path.TrimEnd('\')

   Get-ChildItem -LiteralPath $srcRoot -Force -Recurse -Directory | ForEach-Object {
     $rel = $_.FullName.Substring($srcRoot.Length).TrimStart('\')
     New-Item -ItemType Directory -Force -Path (Join-Path $dstRoot $rel) | Out-Null
   }
   Get-ChildItem -LiteralPath $srcRoot -Force -Recurse -File | ForEach-Object {
     $rel = $_.FullName.Substring($srcRoot.Length).TrimStart('\')
     $target = Join-Path $dstRoot $rel
     New-Item -ItemType Directory -Force -Path (Split-Path -Parent $target) | Out-Null
     [System.IO.File]::WriteAllBytes($target, [System.IO.File]::ReadAllBytes($_.FullName))
   }
   ```

2. **Re-register marketplace and populate `browser-use\<version>` cache**:
   ```powershell
   $ErrorActionPreference = "Stop"

   $marketplace = "$env:USERPROFILE\.codex\.tmp\bundled-marketplaces\openai-bundled"
   $pluginSrc = Join-Path $marketplace "plugins\browser-use"
   $manifestPath = Join-Path $pluginSrc ".codex-plugin\plugin.json"
   $configPath = "$env:USERPROFILE\.codex\config.toml"

   if (!(Test-Path -LiteralPath $manifestPath)) {
     throw "browser-use manifest not found: $manifestPath"
   }

   $version = (Get-Content -LiteralPath $manifestPath -Raw | ConvertFrom-Json).version
   $cacheDst = "$env:USERPROFILE\.codex\plugins\cache\openai-bundled\browser-use\$version"
   New-Item -ItemType Directory -Force -Path $cacheDst | Out-Null

   $srcRoot = (Resolve-Path -LiteralPath $pluginSrc).Path.TrimEnd('\')
   $dstRoot = (Resolve-Path -LiteralPath $cacheDst).Path.TrimEnd('\')
   Get-ChildItem -LiteralPath $srcRoot -Force -Recurse -Directory | ForEach-Object {
     $rel = $_.FullName.Substring($srcRoot.Length).TrimStart('\')
     New-Item -ItemType Directory -Force -Path (Join-Path $dstRoot $rel) | Out-Null
   }
   Get-ChildItem -LiteralPath $srcRoot -Force -Recurse -File | ForEach-Object {
     $rel = $_.FullName.Substring($srcRoot.Length).TrimStart('\')
     $target = Join-Path $dstRoot $rel
     New-Item -ItemType Directory -Force -Path (Split-Path -Parent $target) | Out-Null
     [System.IO.File]::WriteAllBytes($target, [System.IO.File]::ReadAllBytes($_.FullName))
   }

   codex plugin marketplace remove openai-bundled
   codex plugin marketplace add $marketplace

   $config = Get-Content -LiteralPath $configPath -Raw
   if ($config -notmatch '(?m)^\[plugins\."browser-use@openai-bundled"\]') {
     Add-Content -LiteralPath $configPath -Value @'

[plugins."browser-use@openai-bundled"]
enabled = true
'@
   }

   $features = codex features list
   if ($features | Select-String -Pattern "^remote_control\s") {
     codex features enable remote_control
   }
   codex debug prompt-input "test browser use" | Select-String -Pattern "browser-use:browser|Browser Use|failed to load plugin|plugin is not installed"
   ```

Fully restart Codex Desktop after verifying.

</details>

---

## FAQ

<details>
<summary><strong>Why do Browser / Chrome plugins break after Codex updates?</strong></summary>

Codex AppX updates change the versioned `WindowsApps` install directory and derived runtime bundle hashes. If `config.toml` points to an older install directory or a manual snapshot, or if Desktop fails to materialize `bin\<hash>` / `runtimes\cua_node\<hash>`, bundled plugins become stale or unavailable.

</details>

<details>
<summary><strong>Why does Codex use <code>.codex\.tmp\bundled-marketplaces</code>, and is <code>.tmp</code> safe?</strong></summary>

`.codex\.tmp\bundled-marketplaces` is Codex Desktop's own runtime workspace for materializing bundled plugins (typically `openai-bundled-appx-<desktop-version>`). `.tmp` may be cleaned or recreated by Codex as part of its normal lifecycle — always allow native Desktop reconciliation via a full restart before using manual fallbacks.

</details>

<details>
<summary><strong>Why don't AppX, plugin, and global CLI versions match?</strong></summary>

Desktop AppX, bundled plugins (`browser` / `chrome` / `computer-use`), Desktop-owned runtime, and global `codex --version` are independent version layers. Verify alignment *within* each layer (AppX manifest vs runtime marketplace manifest vs installed plugin cache) instead of expecting identical numbers across layers.

</details>

<details>
<summary><strong>Why does <code>check-extension-installed.js --json</code> show a profile that doesn't match live Chrome?</strong></summary>

`selectedProfileDirectory` comes from Chrome Local State and is only a hint, not proof of the running Chrome process's active profile. Rely on live extension backend metadata and a real navigation test to `https://example.com/`.

</details>
