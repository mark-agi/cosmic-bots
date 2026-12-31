# 奇点 · Cosmic Bots 0.2.24

## 核心更新

- **全 5 端原生安装包统一发布**：覆盖 macOS（Apple Silicon & Intel）、Windows x64（NSIS 瘦身单包）、Linux x86_64（AppImage & Debian/Ubuntu `.deb`），单包内置国内直连 / 国际云端自动路由。
- **邮箱验证码登录与跨应用授权闭环修复**：全面升级至邮箱验证码通道与稳定会话续期，修复部分场景下外部客户端授权回跳失败问题。
- **模型列表与无审查/免费分组同步**：新增并实时同步国内/海外双站模型目录与推理档位，修复模型切换缓存卡死与免费专区回切异常。
- **自更新与稳定性优化**：延续原地 SHA-256 校验自更新、C Dive（Apple Silicon）快捷入口与更稳定的长会话上下文管理。

## 安装包与 SHA-256 校验

| 平台 | 文件 | 大小 | SHA-256 |
| :--- | :--- | :---: | :--- |
| macOS (Apple Silicon) | `Cosmic-Bots-0.2.24-arm64.dmg` | 336.8 MiB | `d9d5238ac894e4cc669944bde522692241b22da3cc9709bd3732066cc95270bc` |
| macOS (Intel x64) | `Cosmic-Bots-0.2.24-x64.dmg` | 353.8 MiB | `021fbee1ca7817b2ae31a6bed550fa3766cc1fc39d6412cf13f1a48fe1099448` |
| Windows x64 (NSIS) | `Cosmic-Bots-0.2.24-setup.exe` | 367.3 MiB | `f4c8a320b5489d0179c8a07d6e5ed3c02dc412be50961abca90f12030f66f69d` |
| Linux x86_64 (AppImage) | `Cosmic-Bots-0.2.24-x86_64.AppImage` | 317.3 MiB | `cf5f23f99df9b39267d88ea378c2ac79a36dc22045667852a811f00ced35a7ac` |
| Linux amd64 (Debian/Ubuntu) | `Cosmic-Bots-0.2.24-amd64.deb` | 270.5 MiB | `4573d7946db9693781f0be942deac412193f6ddb7597641c7b98cf4899e45fea` |
