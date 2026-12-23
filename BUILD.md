# BUILD.md：在 Intel Mac 上从源码构建 DeepSeek Harness 桌面应用

实测环境：macOS 15.7.7（x86_64）、Node 24.24.0、pnpm 11.28.5、Apple clang 17。

## 1. 准备工具链

```bash
# Node ≥24.22.3（nvm 用户直接 nvm install 24）
nvm install 24
corepack prepare pnpm@11.28.5 --activate

# Xcode Command Line Tools 必须完整（含 libc++ 头文件）
# 若 C++ 编译报 "'algorithm' file not found"，说明 CLT 损坏，重装：
#   sudo rm -rf /Library/Developer/CommandLineTools
#   xcode-select --install
```

## 2. 获取源码并安装依赖

```bash
git clone https://github.com/deepseek-ai/deepseek-harness.git
cd deepseek-harness
pnpm install --frozen-lockfile   # 约 4-10 分钟
```

> 注意：仓库根 package.json 要求 `pnpm@11.28.5`（packageManager 字段），建议用 corepack 激活指定版本。

## 3. 打包（无证书，免签名流程）

```bash
pnpm run package:desktop:mac:x64:unsigned
```

Intel Mac 用 `:x64`，Apple Silicon 用 `:arm64`（或 `:arm64:unsigned`）。产物：

```
apps/desktop/.desktop-build/targets/mac-x64/unsigned-artifacts/deepseek-harness-<版本>-mac-x64-unsigned.dmg
```

打包过程约 15-25 分钟，含 11 个构建关卡（host/client/web 编译、原生插件、运行时冒烟测试）。

## 4. （可选）补装 Computer Use helper

本地未签名构建**不包含** Computer Use helper（官方 CI 从内部物科打进去），导致运行后「自动电脑操作」插件报
`cuaAccess Service unavailable`。补装方法：从公开 npm 拉官方公证组件放进应用：

```bash
npm pack @deepseek-ai/dsh-cua-macos@<与app同版本>
tar xzf deepseek-ai-dsh-cua-macos-*.tgz
cp -R package "/Applications/DeepSeek Harness.app/Contents/Resources/app.asar.unpacked/dsh/node_modules/@deepseek-ai/dsh-cua-macos"
xattr -cr "/Applications/DeepSeek Harness.app/Contents/Resources/app.asar.unpacked/dsh/node_modules/@deepseek-ai/dsh-cua-macos"
```

重启应用后重新启用插件即可。

## 5. 已知坑

- **国内网络**：pnpm/Electron 下载建议配镜像（如 `ELECTRON_MIRROR=https://npmmirror.com/mirrors/electron/`；npm registry 配 npmmirror）
- **灵犀/WPS 等 Agent 环境变量污染**：`PYTHONHOME`/`PYTHONPATH`/`ELECTRON_RUN_AS_NODE` 会破坏 electron-builder 和 Electron 自身，构建时 unset
- tarball 无 `.git` 时打包脚本报错 → `git init && git commit` 补一个本地仓库即可
