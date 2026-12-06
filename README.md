# Aideo-ZH｜Aideo 音乐播放器简体中文社区版

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011-0078D6?logo=windows&logoColor=white)](https://github.com/dubyswisst-boop/Aideo-ZH)
[![License](https://img.shields.io/badge/License-GPL--3.0--or--later-blue.svg)](LICENSE)
[![Tauri](https://img.shields.io/badge/Tauri-2.x-24C8DB?logo=tauri)](https://tauri.app/)
[![Rust](https://img.shields.io/badge/Rust-Backend-000000?logo=rust)](https://www.rust-lang.org/)

**Aideo-ZH** 是基于上游开源项目 [Aideo Music Player](https://github.com/Alirull18/Aideo-Music-Player) 构建的非官方简体中文社区衍生版本，主要维护中文本地化、中文字体与界面显示适配，以及本仓库明确记录的社区修改。

> **非官方声明：** Aideo-ZH 并非上游作者发布或认可的官方中文版。上游代码、品牌、原始贡献和相关版权仍归各自权利人所有。本项目保留上游署名，并遵守适用的 GPL-3.0-or-later 许可要求。

**项目入口：** [下载与发行版本](https://github.com/dubyswisst-boop/Aideo-ZH/releases) · [文档索引](docs/README.md) · [问题反馈](https://github.com/dubyswisst-boop/Aideo-ZH/issues) · [上游项目](https://github.com/Alirull18/Aideo-Music-Player)

## 项目概览

Aideo 是面向 Windows 桌面环境的音乐播放器，采用 Tauri、Rust、React、TypeScript 与 Vite。上游项目提供本地音乐库、在线音乐源、音频输出控制、歌词、可视化和音乐发现等功能；Aideo-ZH 在此基础上维护简体中文体验。

本仓库的中文适配重点包括：

- **界面本地化：** 主页、导航、音乐库、专辑、搜索、播放界面、迷你模式、剧院模式、桌面歌词、排行榜、收听分析、下载、标签编辑、设置、首次设置向导、音频控制中心、Aideo Lab、通知和弹窗。
- **动态文字：** 对已识别的 JSX 静态文字、模板文字和辅助功能显示属性进行转换；动态文案通过明确的翻译调用处理。
- **用户内容保护：** 歌曲标题、歌手、专辑元数据、文件路径、用户输入和用户歌单名称不应被当作界面翻译内容。
- **原生与前端适配：** 中文配置、内置词典和外部语言包按既定加载规则协作；具体覆盖范围和限制见[中文语言包说明](docs/CHINESE_LANGUAGE_PACK.md)。

语言包维护文档记录的词典规模为 **2,463 个键**。覆盖率检查用于验证已识别的界面入口，不代表所有第三方服务、运行时错误或用户内容都会被翻译。

## 版本与发行状态

请区分以下两个版本标识：

- 当前源码中的 `package.json` 与 `src-tauri/Cargo.toml` 版本为 **0.9.12**，对应上游应用代码版本。
- 本仓库已有中文版 GitHub Release 标签 **v1.0.0**，它是仓库发行标签。

这两个标识目前并未统一。安装包显示的应用版本不应仅根据 GitHub Release 标签推断；版本号对齐需要单独审查，不能在普通文档整理中擅自批量升级。

### Windows 安装包与签名状态

Windows 构建工作流区分未签名测试构建和受审批门禁保护的签名候选构建。当前仓库的签名审计记录尚未证明存在可用的公众信任 Authenticode 签名身份；未签名测试产物不能被描述为已签名的正式安装包。

- 下载前请阅读对应 Release 的说明，并核对其产物类型与 SHA-256。
- 名称含 `UNSIGNED-TEST-ONLY` 的构建产物仅供测试，不是正式签名版本。
- 不要为了安装未签名包而关闭 Smart App Control、Defender 或其他 Windows 安全机制。
- 签名政策、资格判断和实际拦截证据见[Windows 签名政策](docs/WINDOWS_SIGNING.md)与[安装包拦截审计](docs/WINDOWS_INSTALLER_REVIEW.md)。

## 下载与安装

1. 打开 [GitHub Releases](https://github.com/dubyswisst-boop/Aideo-ZH/releases)。
2. 阅读目标版本的发行说明，确认该版本是否为正式发布、测试构建或其他候选产物。
3. 仅下载发行说明明确列出的 Windows x64 安装包；若提供 SHA-256 清单，应先校验。
4. 安装前确认 Windows 安全提示与签名状态。若系统阻止未签名文件，请停止并核实，不要绕过安全保护。

中文版使用独立 Tauri 配置 `src-tauri/tauri.zh.conf.json`，其中应用标识为 `com.aideo.community.zh`，深链协议为 `aideozh://`，并关闭上游自动更新端点及 updater artifact 生成。请勿把上游英文版安装包、更新源或更新密钥与本社区版本混为一谈。

## 从源码构建

### 环境要求

- Windows 10/11 x64 构建环境。
- Node.js 22（语言检查脚本使用 Node.js 类型剥离能力）。
- Rust stable 与 MSVC x64 工具链。
- Protocol Buffers Compiler（protoc）25.1；GitHub Actions 工作流会安装该版本。
- 可正常访问 npm 与 Cargo 依赖源，或准备好相应缓存。

### 安装依赖与检查

在仓库根目录执行：

```powershell
npm ci
npm run check:locales
npx tsc --noEmit
npm test
cargo check --locked --manifest-path src-tauri/Cargo.toml
cargo test --locked --manifest-path src-tauri/Cargo.toml
```

### 构建中文版 NSIS 安装包

```powershell
npm run tauri -- build --config src-tauri/tauri.zh.conf.json --bundles nsis --target x86_64-pc-windows-msvc --ci --no-sign
```

上面的命令显式生成**未签名测试构建**。正式签名候选必须经过独立批准的签名身份、完整 PE 签名验证、时间戳、恶意软件扫描和安装冒烟检查；不得把跳过签名的构建改名为正式签名版本。

## 仓库结构

| 路径 | 用途 |
| --- | --- |
| `src/` | React / TypeScript 前端 |
| `src-tauri/` | Tauri、Rust 后端及平台集成 |
| `locales/` | 外部语言包资源 |
| `scripts/` | 本地化检查、Windows 签名与发行验证脚本 |
| `tools/` | 功能补丁应用器和专项预览/测试工具 |
| `docs/` | 用户说明、维护政策、签名审计、测试记录与历史归档 |
| `.github/workflows/` | GitHub Actions 构建和检查工作流 |

根目录保留的部分 `.cmd` / `.ps1` 文件是历史补丁入口或兼容包装器。在完成调用关系、使用说明和备份路径审计前，不应直接删除或批量移动。

## 文档

从[文档索引](docs/README.md)进入：

- [中文语言包与本地化维护](docs/CHINESE_LANGUAGE_PACK.md)
- [功能补丁包使用说明与验证边界](docs/FEATURE_PATCH_README.md)
- [Windows 签名政策](docs/WINDOWS_SIGNING.md)
- [Windows 安装包拦截根因与整改审计](docs/WINDOWS_INSTALLER_REVIEW.md)
- [SignPath 资格核实记录](docs/SIGNPATH_ELIGIBILITY.md)
- [仓库维护与分支管理规范](docs/REPOSITORY_MAINTENANCE.md)

## 质量与贡献

提交修改前，请按变更范围运行相应检查。涉及界面文案时，至少运行 `npm run check:locales`、TypeScript 检查和前端测试；涉及 Rust/Tauri 时，还应运行 Cargo 检查与测试。

建议通过 Pull Request 提交变更，并说明：

- 修改目的、影响范围和用户可见行为；
- 执行过的检查、测试结果及尚未验证的部分；
- 是否影响应用标识、深链、数据目录、更新端点、签名、安装行为或第三方服务；
- 是否包含许可证、上游版权或第三方组件变更。

详细规则见[仓库维护规范](docs/REPOSITORY_MAINTENANCE.md)。不要在 Issue、PR、日志或提交中放入 API 密钥、访问令牌、证书私钥或个人数据。

## 隐私与许可证

隐私说明见 [PRIVACY.md](PRIVACY.md)。其中列出的可选账号同步、Last.fm / ListenBrainz、MusicBrainz、Discord 和更新检查等数据处理，应结合应用设置与实际启用状态理解。

本仓库包含的上游代码按仓库 [LICENSE](LICENSE) 中的 GPL-3.0-or-later 许可及相关版权声明分发。再分发或修改时，请保留适用的许可证文本、版权声明和上游署名。
