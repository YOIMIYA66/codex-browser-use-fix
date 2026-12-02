<div align="center">

# codex-browser-use-fix

**面向 Windows 平台 Codex Desktop 内置 `Browser`、`Chrome` 与 `Computer Use` 插件的排障手册与 PowerShell 修复脚本。**

[![Platform: Windows](https://img.shields.io/badge/平台-Windows%20%C2%B7%20PowerShell-0078D4?style=flat-square)](scripts/check-codex-browser-health.ps1)
[![Scope: Browser / Chrome / CUA](https://img.shields.io/badge/适用插件-Browser%20%C2%B7%20Chrome%20%C2%B7%20CUA-1f232b?style=flat-square)](#30-秒症状速查表)
[![Mode: Read-Only First](https://img.shields.io/badge/恢复原则-只读体检%20%E2%86%92%20原子修复-2ea043?style=flat-square)](#快速开始)

[English](README.md) · **简体中文**

[一键给 AI 排障](#一键复制给-ai-排障) · [症状速查表](#30-秒症状速查表) · [排障决策流](#排障决策流) · [快速开始](#快速开始) · [脚本与文档索引](#脚本与文档索引) · [兜底与旧版脚本](#兜底脚本与旧版兼容) · [常见问题](#常见问题)

</div>

---

仓库内所有路径与示例均已脱敏；执行命令时请将 `<Codex安装目录>`、`<version>`、`%USERPROFILE%` 等占位符替换为本机实际路径。

## 一键复制给 AI 排障

正在使用 **Codex**、**Claude Code**、**Cursor** 等本地 AI 编程助手？点击下方代码块右上角的 **复制按钮**，直接发给 AI 即可按本仓库规范自动完成体检与安全修复：

```text
请参照 https://github.com/YOIMIYA66/codex-browser-use-fix 的排障手册与脚本，帮我诊断并修复 Windows 上 Codex Desktop 内置的 Browser / Chrome / Computer Use 插件问题。

请严格遵守以下步骤与安全红线：
1. 先克隆或更新该仓库，阅读 README.zh-CN.md 与相关 docs/ 文档，首先运行只读体检脚本（不要直接改配置）：
   powershell -ExecutionPolicy Bypass -File .\scripts\check-codex-browser-health.ps1
2. 先向我汇报三层版本对照结果（Desktop AppX 版本、当前 openai-bundled runtime marketplace 路径与 EFS 加密属性、已安装 browser / chrome / computer-use 缓存版本），说明具体哪一层失同步。
3. 优先走 Codex Desktop 原生同步：
   - 若 config.toml 仍指向带版本号的 WindowsApps 目录或手工旧快照，先备份 %USERPROFILE%\.codex\config.toml，移除旧注册，再提醒我彻底退出 Codex Desktop（含系统托盘图标）并重启复检。
4. 仅在完整重启后仍无法原生恢复时，先给出方案并经我确认后再执行定向修复：
   - 缺失 Desktop / CUA 运行时（bin\<hash> 或 runtimes\cua_node\<hash>）或 Chrome Native Host 缺失：先运行 .\scripts\repair-codex-chrome-runtime.ps1 -WhatIf 预检，我确认后再实际执行并彻底重启 Desktop。
   - Marketplace 持续版本漂移或 EFS 错误 6000：按 docs/update-safe-bundled-marketplace.md 与 docs/26.901-marketplace-drift-and-backup-cleanup.zh-CN.md 执行「备份 -> robocopy /XJ /COPY:DAT /DCOPY:DAT /A-:E 暂存 -> 全量 SHA-256 校验 -> 原子切换 -> 一次性 codex plugin add」。
5. 严格禁令（绝对不要做）：
   - 不要为当前 Browser / Chrome 插件添加已移除的 `remote_control = true`。
   - 不要创建定时任务反复执行 `codex plugin add chrome@openai-bundled`。
   - 不要用旧注册表键 `com.openai.codex` 判断，必须核对当前 Native Host 名称 `com.openai.codexextension`。
   - 不要用 PowerShell 整体 `Set-Content` 重写含中文路径的 config.toml；任何修改前后都要备份并用 Python `tomllib` 校验 TOML 语法。
   - 不要在 Chrome 可能占用 `extension-host.exe` 时提前删除 `plugins\cache\openai-bundled\chrome\latest`。
6. 修复后重新运行 `check-codex-browser-health.ps1` 与 `codex debug prompt-input "test browser and chrome plugins"` 验证插件加载；如需启动含空格的 Chrome Profile 必须加引号（如 `--profile-directory="Profile 1"`）。最后汇报备份路径、改动文件与验证结果。
```

---

## 30 秒症状速查表

| 故障症状 | 常见失同步层级 | 首选操作 / 对应文档 |
|---|---|---|
| 更新 Codex Desktop 后 `Browser` / `Chrome` 消失，或日志提示 `plugin is not installed` | `openai-bundled` 市场仍指向旧版 AppX 目录或手工旧快照 | 运行 [`check-codex-browser-health.ps1`](scripts/check-codex-browser-health.ps1)，移除旧注册并彻底重启 Desktop |
| 多次完整重启 Desktop 后，市场或 `codex plugin list --json` 仍停留在旧版插件 | AppX → 用户侧市场版本漂移，或目录带 EFS 加密属性（Windows 错误 6000） | 按 [Update-safe bundled marketplace](docs/update-safe-bundled-marketplace.md#follow-up-incident-desktop-did-not-materialize-the-current-marketplace) 或 [26.901 依赖漂移与备份清理](docs/26.901-marketplace-drift-and-backup-cleanup.zh-CN.md) 执行一次性暂存恢复 |
| Chrome 扩展与插件均已安装，但 UI 报 `Failed to install plugin`，或电脑操控里 Google Chrome 整行禁用 | 缺少当前 AppX 对应的 `%LOCALAPPDATA%\OpenAI\Codex\bin\<hash>` / `runtimes\cua_node\<hash>` 或 Native Host | 先 dry-run [`repair-codex-chrome-runtime.ps1 -WhatIf`](scripts/repair-codex-chrome-runtime.ps1) → 参考 [Chrome Native Host 修复](docs/chrome-native-host-runtime-repair.md) · [26.721 → 26.727 中文复盘](docs/26.721-to-26.727-browser-recovery.zh-CN.md) |
| 扩展、manifest 和宿主程序都在，但 `@chrome` 仍连不上 Chrome | 误查旧键 `com.openai.codex`（现为 `com.openai.codexextension`）、Chrome 未启动、或 Profile 名含空格未加引号 | 核对 `com.openai.codexextension`，用带引号的 `--profile-directory` 启动 Chrome，参照 [26.810 Chrome 实连验证](docs/26.810-chrome-live-verification.zh-CN.md) |
| 旧版 Codex 仍随包提供 `browser-use@openai-bundled` 且保留 `remote_control` | 旧版 `browser-use` cache 或 `config.toml` 配置缺失 | 展开下方 [旧版 `browser-use` 兼容恢复](#兜底脚本与旧版兼容) |

---

## 排障决策流

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/troubleshooting-flow-zh-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/troubleshooting-flow-zh-light.svg" />
    <img src="docs/assets/troubleshooting-flow-zh-light.svg" alt="Codex Desktop 浏览器与 Chrome 插件排障决策流" width="100%" />
  </picture>
</p>

<sub>自动适配 GitHub 深色 / 浅色模式。</sub>

---

## 快速开始

### 1. 先跑只读健康检查

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\check-codex-browser-health.ps1
```

该脚本只读不改配置，会自动对比当前 `OpenAI.Codex` AppX 包、已注册的 `openai-bundled` runtime marketplace、EFS 加密状态，以及 `browser` / `chrome` / `computer-use` 在安装包、运行时市场和已安装缓存三层的版本一致性。

### 2. 优先让 Codex Desktop 原生同步

当前版本的 Codex Desktop 会自动维护 AppX 专用 runtime marketplace，例如：

```text
%USERPROFILE%\.codex\.tmp\bundled-marketplaces\openai-bundled-appx-<desktop-version>
```

如果 `config.toml` 仍指向带版本号的 `WindowsApps` 目录或手工复制的 `%USERPROFILE%\.codex\marketplaces\openai-bundled\<旧版本>`：

1. 先备份 `%USERPROFILE%\.codex\config.toml`。
2. 移除旧的 marketplace 注册：
   ```powershell
   codex plugin marketplace remove openai-bundled
   ```
3. **彻底退出 Codex Desktop（含托盘进程）** 后重新打开，再运行一次 `check-codex-browser-health.ps1`。

> [!IMPORTANT]
> - **不要**为当前 `Browser` / `Chrome` 插件添加 `remote_control = true`（该 feature 已在当前 CLI 移除，仅旧版 `browser-use` 使用）。
> - **不要**用计划任务反复执行 `codex plugin add chrome@openai-bundled`；CLI 安装插件不等于 Desktop 完成了 Native Messaging Host 对齐。
> - **不要**只检查旧注册表键 `com.openai.codex`；当前 Chrome Native Host 名称为 **`com.openai.codexextension`**（优先运行插件自带的 `check-native-host-manifest.js`）。

### 3. 定向修复（仅原生同步失败时使用）

- **缺失 Desktop / CUA 运行时（`bin\<hash>` 或 `runtimes\cua_node\<hash>`）**——先 `-WhatIf` 预检，确认后再执行：
  ```powershell
  powershell -ExecutionPolicy Bypass -File .\scripts\repair-codex-chrome-runtime.ps1 -WhatIf
  powershell -ExecutionPolicy Bypass -File .\scripts\repair-codex-chrome-runtime.ps1
  ```
  脚本会通过 `robocopy /A-:E /XJ` 暂存并去加密、全量校验 SHA-256、原子落位，并自动运行 `codex.exe` / `node.exe` / `node_repl.exe` 烟雾测试。完成后请彻底重启 Codex Desktop，让其自动对齐 `com.openai.codexextension`。
- **多次重启后 marketplace 仍滞后**——按 [Update-safe bundled marketplace](docs/update-safe-bundled-marketplace.md#follow-up-incident-desktop-did-not-materialize-the-current-marketplace) 执行一次性暂存校验与原子落位，恢复后只执行一次 `plugin add`，不要建自动同步任务。

### 4. 验证插件加载与真实导航

```powershell
codex debug prompt-input "test browser and chrome plugins" | Select-String -Pattern "browser:browser|chrome:Chrome|failed to load plugin|plugin is not installed"
```

正常应看到：

```text
browser:browser -> ...\plugins\cache\openai-bundled\browser\latest\skills\browser\SKILL.md
chrome:Chrome   -> ...\plugins\cache\openai-bundled\chrome\latest\skills\chrome\SKILL.md
```

如需手动启动目标 Chrome Profile 测试 `@chrome`，Profile 名称包含空格时**必须给参数值加引号**（不加引号可能导致 Chrome 落到错误 Profile）：

```powershell
Start-Process -FilePath "C:\Program Files\Google\Chrome\Application\chrome.exe" -ArgumentList '--profile-directory="Profile 1" --new-window about:blank'
```

最后新开线程实测内置 `Browser` 与外置 `Chrome` 扩展均能打开 `https://example.com/` 并读取标题 `"Example Domain"`。

---

## 脚本与文档索引

| 文件 | 用途说明 |
|---|---|
| [`scripts/check-codex-browser-health.ps1`](scripts/check-codex-browser-health.ps1) | 只读体检脚本：对比 AppX、runtime marketplace、EFS 属性及三插件版本一致性 |
| [`scripts/repair-codex-chrome-runtime.ps1`](scripts/repair-codex-chrome-runtime.ps1) | 支持 `-WhatIf` 的运行时原子修复与 `codex`/`node`/`node_repl` 烟雾测试脚本 |
| [`docs/update-safe-bundled-marketplace.md`](docs/update-safe-bundled-marketplace.md) | 抗更新 marketplace 生命周期、EFS 6000 诊断与一次性暂存恢复指南（EN） |
| [`docs/chrome-native-host-runtime-repair.md`](docs/chrome-native-host-runtime-repair.md) | Chrome 插件已装但 Native Host 缺失时的排查与修复手册（EN） |
| [`docs/26.721-to-26.727-browser-recovery.zh-CN.md`](docs/26.721-to-26.727-browser-recovery.zh-CN.md) | `26.721 → 26.727` 更新后 Google Chrome 整行禁用的完整根因与复盘 |
| [`docs/26.810-chrome-live-verification.zh-CN.md`](docs/26.810-chrome-live-verification.zh-CN.md) | `26.810` 全层级对齐与真实 Chrome 导航验证记录 |
| [`docs/26.901-marketplace-drift-and-backup-cleanup.zh-CN.md`](docs/26.901-marketplace-drift-and-backup-cleanup.zh-CN.md) | `26.901` 依赖漂移、暂存校验原子切换与备份清理复盘 |
| [`browser-use-plugin-tutorial.html`](browser-use-plugin-tutorial.html) | 独立单页 HTML 版教程 |

---

## 兜底脚本与旧版兼容

<details>
<summary><strong>最后兜底：按哈希同步 Browser / Chrome 插件缓存与 TOML 完整性校验</strong></summary>

仅在 Desktop 多次完整重启后仍无法生成匹配当前 AppX 的 runtime marketplace 时使用。

先读取安装包内真实版本：

```powershell
$package = Get-AppxPackage -Name OpenAI.Codex | Sort-Object Version -Descending | Select-Object -First 1
$browserPlugin = Join-Path $package.InstallLocation "app\resources\plugins\openai-bundled\plugins\browser"
$chromePlugin = Join-Path $package.InstallLocation "app\resources\plugins\openai-bundled\plugins\chrome"
Get-Content (Join-Path $browserPlugin ".codex-plugin\plugin.json") -Raw
Get-Content (Join-Path $chromePlugin ".codex-plugin\plugin.json") -Raw
```

按 SHA-256 增量同步 `browser` / `chrome`（不提前删除 `latest`，避免 `extension-host.exe` 被 Chrome 占用时把缓存留在半删除状态）：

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

确认 `%USERPROFILE%\.codex\config.toml` 保留以下启用项：

```toml
[plugins."chrome@openai-bundled"]
enabled = true

[plugins."browser@openai-bundled"]
enabled = true
```

> 不要用整体 `Set-Content` 重写含中文路径的 `config.toml`，否则可能导致 TOML parse error。修改前后请备份并校验：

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
<summary><strong>旧版兼容：仍随包提供 <code>browser-use@openai-bundled</code> 的历史版本恢复</strong></summary>

**仅适用于**本地安装包仍包含 `openai-bundled\plugins\browser-use` 且 `codex features list` 仍列出 `remote_control` 的旧版 Codex。

1. **二进制复制 `openai-bundled` 到稳定目录**（规避 WindowsApps 特殊文件属性）：
   ```powershell
   $src = "<Codex安装目录>\app\resources\plugins\openai-bundled"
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

2. **重新注册市场、补齐 `browser-use\<version>` 缓存并验证**：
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

恢复完成后彻底重启 Codex Desktop。

</details>

---

## 常见问题

<details>
<summary><strong>为什么 Codex 更新后浏览器插件会失效？</strong></summary>

Codex AppX 更新会改变带版本号的 `WindowsApps` 安装目录与运行时目录哈希。如果 `config.toml` 仍指向旧目录或手工快照，或新版 `bin\<hash>` / `runtimes\cua_node\<hash>` 未成功物化，插件就会过期或无法加载。

</details>

<details>
<summary><strong>为什么使用 <code>.codex\.tmp\bundled-marketplaces</code>？<code>.tmp</code> 会被清掉吗？</strong></summary>

这是 Codex Desktop 自身物化 bundled marketplace 的工作区（新版通常为 `openai-bundled-appx-<desktop-version>`）。`.tmp` 被清理或重建属于正常生命周期，因此应优先通过彻底重启让 Desktop 原生重建，仅在自动同步反复失败时再走手工恢复。

</details>

<details>
<summary><strong>为什么 AppX、插件和全局 CLI 版本号不一致？</strong></summary>

Desktop AppX、内置插件（`browser` / `chrome` / `computer-use`）、Desktop 内置运行时与全局 `codex --version` 属于彼此独立的版本层，本就不要求相等。判断健康与否应对比**同一插件**在 AppX、runtime marketplace 和已安装缓存三处是否一致。

</details>

<details>
<summary><strong>为什么 <code>check-extension-installed.js --json</code> 的 Profile 和实际 Chrome 不一致？</strong></summary>

`selectedProfileDirectory` 读取的是 Chrome Local State，仅作参考，不一定等于当前运行中 Chrome 进程的实际 Profile；最终以扩展 backend metadata 与真实访问 `https://example.com/` 的结果为准。

</details>
