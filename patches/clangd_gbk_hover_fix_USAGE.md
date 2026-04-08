# clangd GBK Hover Fix 使用说明

## 1. 目标
仅提交 clangd 相关改动，不上传整个二进制或无关目录。

## 2. 补丁文件
- 补丁路径：`D:\Temp\Git\llvm-project-main_2\llvm-project-main\tmp\clangd_gbk_hover_fix.patch`
- 生成基线：llvm-project commit `24799f17429838bd17c16c43e7ed0e85cff78fd7`

## 3. 建议流程（Fork + 本地分支）

### 3.1 Fork 上游仓库
在 GitHub 上 Fork：`llvm/llvm-project`

### 3.2 克隆你的 fork（干净仓库）
```bat
git clone https://github.com/<你的用户名>/llvm-project.git D:\Temp\Git\llvm-project-fork
cd /d D:\Temp\Git\llvm-project-fork
git remote add upstream https://github.com/llvm/llvm-project.git
git fetch upstream
git checkout -b feat/clangd-gbk-hover-fix upstream/main
```

> 若要和补丁基线严格一致，可改为：
```bat
git checkout -b feat/clangd-gbk-hover-fix 24799f17429838bd17c16c43e7ed0e85cff78fd7
```

### 3.3 应用补丁
```bat
git apply --check D:\Temp\Git\llvm-project-main_2\llvm-project-main\tmp\clangd_gbk_hover_fix.patch
git apply D:\Temp\Git\llvm-project-main_2\llvm-project-main\tmp\clangd_gbk_hover_fix.patch
```

### 3.4 查看改动文件
```bat
git status --short
```
预期 5 个文件：
- `clang-tools-extra/clangd/CodeCompletionStrings.h`
- `clang-tools-extra/clangd/CodeCompletionStrings.cpp`
- `clang-tools-extra/clangd/Hover.cpp`
- `clang-tools-extra/clangd/unittests/CodeCompletionStringsTests.cpp`
- `clang-tools-extra/clangd/unittests/HoverTests.cpp`

### 3.5 构建与测试
```bat
call "D:\Program\Develop\Microsoft Visual Studio\Installer\VC\Auxiliary\Build\vcvars64.bat"
cmake -S llvm -B build\RelWithDebInfo -G Ninja -DCMAKE_BUILD_TYPE=RelWithDebInfo -DLLVM_ENABLE_PROJECTS="clang;clang-tools-extra" -DCMAKE_C_FLAGS="/utf-8" -DCMAKE_CXX_FLAGS="/utf-8"
cmake --build build\RelWithDebInfo --target clangd -j 8

cmake -S llvm -B build\Debug -G Ninja -DCMAKE_BUILD_TYPE=Debug -DLLVM_ENABLE_PROJECTS="clang;clang-tools-extra" -DCMAKE_C_FLAGS="/utf-8" -DCMAKE_CXX_FLAGS="/utf-8"
cmake --build build\Debug --target ClangdTests -j 8
build\Debug\tools\clang\tools\extra\clangd\unittests\ClangdTests.exe --gtest_filter=Hover.All:Hover.PresentPlainTextDocumentationPreservesLines:Hover.PresentPlainTextDocumentationRepairsGBKMojibake:Hover.MacroInlineCommentRepairsGBKMojibake
```

### 3.6 提交与推送
```bat
git add clang-tools-extra/clangd/CodeCompletionStrings.h clang-tools-extra/clangd/CodeCompletionStrings.cpp clang-tools-extra/clangd/Hover.cpp clang-tools-extra/clangd/unittests/CodeCompletionStringsTests.cpp clang-tools-extra/clangd/unittests/HoverTests.cpp
git commit -m "[clangd] Fix GBK hover docs and macro fallback behavior"
git push -u origin feat/clangd-gbk-hover-fix
```

## 4. VS Code 使用
```json
"clangd.path": "D:\\Temp\\Git\\llvm-project-fork\\build\\RelWithDebInfo\\bin\\clangd.exe",
"clangd.arguments": [
  "--background-index=false",
  "--header-insertion=never",
  "--completion-style=detailed",
  "--log=error"
]
```

改完后执行：
- `Clangd: Restart language server`
- 如链接失败先执行：`taskkill /F /IM clangd.exe`
