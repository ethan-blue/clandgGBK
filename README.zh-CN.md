# clandgGBK（中文）

[返回入口](./README.md) | [English](./README.en.md)

## 项目用途
本仓库用于发布 clangd 的 GBK 相关修复，重点解决：
- Hover 注释乱码
- 宏场景（宏替换体、宏内再引用）下的 Hover 识别不稳定

## 版本信息
- 基线版本：`clangd 23.0.0git`
- 平台：`windows x64 (x86_64-pc-windows-msvc)`
- 推荐构建类型：`RelWithDebInfo`
- 参考基线 commit（llvm-project）：`24799f17429838bd17c16c43e7ed0e85cff78fd7`

## 仓库内容
- `patches/clangd_gbk_hover_fix.patch`：补丁文件
- `patches/clangd_gbk_hover_fix_USAGE.md`：补丁应用和构建步骤
- `files/...`：改动文件快照（共 5 个）

## VS Code 使用
在 `settings.json` 配置自编译 clangd：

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

更新后执行：
- `Clangd: Restart language server`
- 如遇 `LNK1168`，先结束进程：`taskkill /F /IM clangd.exe`

## 开源许可
- 本仓库内容基于 llvm-project 修改。
- llvm-project 许可证：`Apache License 2.0 with LLVM Exceptions`。
- 二次分发请遵守上游许可证和归属要求。

上游仓库：
- https://github.com/llvm/llvm-project

## 说明
- 本仓库是工程定制发布，不是 LLVM 官方发布。
- 上游版本变化后，补丁可能需要重新适配。
