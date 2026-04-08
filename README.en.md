# clandgGBK (English)

[Back to index](./README.md) | [中文说明](./README.zh-CN.md)

## Purpose
This repository publishes a clangd GBK fix package focused on:
- Garbled hover documentation
- Unstable hover behavior in macro-heavy contexts (macro expansion body and nested macro references)

## Version
- Base: `clangd 23.0.0git`
- Platform: `windows x64 (x86_64-pc-windows-msvc)`
- Recommended build type: `RelWithDebInfo`
- Reference baseline commit (llvm-project): `24799f17429838bd17c16c43e7ed0e85cff78fd7`

## Repository Layout
- `patches/clangd_gbk_hover_fix.patch`: patch file
- `patches/clangd_gbk_hover_fix_USAGE.md`: apply/build guide
- `files/...`: snapshots of changed files (5 files)

## VS Code Setup
Point VS Code to the custom clangd build:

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

After changing settings:
- Run `Clangd: Restart language server`
- If `LNK1168` appears, stop running clangd first: `taskkill /F /IM clangd.exe`

## Open Source License
- This work is based on changes over llvm-project.
- llvm-project license: `Apache License 2.0 with LLVM Exceptions`.
- Follow upstream license and attribution requirements when redistributing.

Upstream:
- https://github.com/llvm/llvm-project

## Note
- This is a project-specific custom release, not an official LLVM release.
- Rebase/adaptation may be required when upstream changes.
