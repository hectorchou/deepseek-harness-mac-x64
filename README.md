# DeepSeek Harness 桌面应用（Intel Mac x64 本地编译版）

> **非官方发行版。** 基于 [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) 官方开源源码（MIT License）在 Intel Mac 上本地编译打包。仅供无法直接下载官方桌面包的同硬件环境用户使用，版权归 DeepSeek AI 所有。

## 适用环境

- **Apple Intel（x86_64）Mac**，macOS 14/15（在 macOS 15.7.7 上构建并测试）
- 官方下载源（download.deepseek.com）暂未提供 x64 版本时的替代方案

## 安装

1. 到 [Releases](https://github.com/hectorchou/deepseek-harness-mac-x64/releases) 下载 `deepseek-harness-<版本>-mac-x64-unsigned.dmg`
2. 双击挂载，把 **DeepSeek Harness** 拖入「应用程序」
3. **首次打开被 Gatekeeper 拦截**（本构建未做 Apple 公证），任选其一：
   - 「系统设置 → 隐私与安全性」最下方点「仍要打开」
   - 或终端执行：`xattr -cr "/Applications/DeepSeek Harness.app"`
4. 首次启动配置你的 DeepSeek API Key（密钥仅存本机）

## 与官方版本的差异

| 项 | 说明 |
|---|---|
| 签名 | Ad-hoc 本地签名（非 DeepSeek 公证），因此需手动放行 |
| Computer Use helper | 已内置官方公证版组件（`@deepseek-ai/dsh-cua-macos`，DeepSeek Developer ID 签名），自动更新功能不可用 |
| 更新 | 不自动更新；请关注上游 release 后重新构建 |

## 自己构建（可选）

见 [BUILD.md](BUILD.md)。需要 Node ≥24.22.3、pnpm 11.28.5、完整 Xcode Command Line Tools（含 libc++ 头文件）。

## License

上游源码采用 [MIT License](https://github.com/deepseek-ai/deepseek-harness/blob/main/LICENSE)。本仓库的分发遵循同一许可；DeepSeek、Harness 商标归其所有者所有。
