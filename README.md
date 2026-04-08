# clandgGBK

> clangd GBK Hover 修复发布仓库（中英双语）  
> clangd GBK Hover fix release repository (Chinese & English)

## 中文说明

### 1. 项目简介
本仓库用于发布一套 **clangd 定制修复**，主要解决 GBK 工程中的：
- Hover 注释乱码问题（函数/声明/宏注释）
- 宏相关场景下的 Hover 识别不稳定问题（如宏替换体、宏内再引用宏名）

### 2. 版本信息
- 基线：`clangd 23.0.0git`
- 平台：`windows x64 (x86_64-pc-windows-msvc)`
- 建议构建类型：`RelWithDebInfo`
- 参考补丁基线 commit：`24799f17429838bd17c16c43e7ed0e85cff78fd7`（llvm-project）

### 3. 仓库内容
- `patches/clangd_gbk_hover_fix.patch`：可直接应用到 llvm-project 的补丁
- `patches/clangd_gbk_hover_fix_USAGE.md`：补丁应用与构建说明
- `files/...`：本次修改涉及的 5 个源码文件快照（便于审阅）

### 4. 快速使用（VS Code）
在 `settings.json` 中配置：

```json
{
  "clangd.path": "D:\\\\Temp\\\\Git\\\\llvm-project-main_2\\\\llvm-project-main\\\\build\\\\RelWithDebInfo\\\\bin\\\\clangd.exe",
  "clangd.arguments": [
    "--background-index=false",
    "--header-insertion=never",
    "--completion-style=detailed",
    "--log=error"
  ]
}
```

修改后执行：
- `Clangd: Restart language server`
- 如链接失败（`LNK1168`），先执行：`taskkill /F /IM clangd.exe`

### 5. 开源与许可
- 本仓库补丁基于 LLVM/Clang 项目（llvm-project）修改。
- llvm-project 使用 **Apache License 2.0 with LLVM Exceptions**。
- 请在分发/二次发布时，遵循上游许可证与归属要求。

上游仓库：
- https://github.com/llvm/llvm-project

### 6. 免责声明
- 本仓库为工程定制版本发布，不代表 LLVM 官方版本。
- 定制行为可能随上游版本变化而需要重新适配。

---

## English

### 1. Overview
This repository publishes a **custom clangd fix set** focused on GBK-based codebases:
- Fixes mojibake/garbled hover documentation (functions/declarations/macros)
- Improves hover stability in macro-heavy cases (macro expansions and nested macro references)

### 2. Version
- Base: `clangd 23.0.0git`
- Platform: `windows x64 (x86_64-pc-windows-msvc)`
- Recommended build type: `RelWithDebInfo`
- Patch baseline commit: `24799f17429838bd17c16c43e7ed0e85cff78fd7` (llvm-project)

### 3. Repository Layout
- `patches/clangd_gbk_hover_fix.patch`: patch to apply on llvm-project
- `patches/clangd_gbk_hover_fix_USAGE.md`: usage/build guide
- `files/...`: snapshots of the 5 modified source files for review

### 4. Quick Setup (VS Code)
Use your custom binary via:

```json
{
  "clangd.path": "D:\\\\Temp\\\\Git\\\\llvm-project-main_2\\\\llvm-project-main\\\\build\\\\RelWithDebInfo\\\\bin\\\\clangd.exe",
  "clangd.arguments": [
    "--background-index=false",
    "--header-insertion=never",
    "--completion-style=detailed",
    "--log=error"
  ]
}
```

After update:
- Run `Clangd: Restart language server`
- If linking fails (`LNK1168`), kill running process first: `taskkill /F /IM clangd.exe`

### 5. Open Source & License
- This work is a patch set on top of LLVM/Clang (llvm-project).
- llvm-project is licensed under **Apache License 2.0 with LLVM Exceptions**.
- Please comply with upstream licensing and attribution requirements when redistributing.

Upstream:
- https://github.com/llvm/llvm-project

### 6. Disclaimer
- This is a project-specific custom build, not an official LLVM release.
- Rebase/adaptation may be required as upstream evolves.
