# 文档索引

本目录包含 Aideo-ZH 的本地化说明、功能补丁说明、Windows 发行安全资料、测试记录和历史开发记录。

## 当前维护文档

| 文档 | 内容 | 适用对象 |
| --- | --- | --- |
| [中文语言包](CHINESE_LANGUAGE_PACK.md) | 词典范围、转换器行为、动态文字、用户内容保护、构建与验证边界 | 本地化开发者 |
| [功能补丁包说明](FEATURE_PATCH_README.md) | 补丁应用器、版本历史、锚点预检、备份和执行边界 | 使用补丁包的维护者 |
| [仓库维护规范](REPOSITORY_MAINTENANCE.md) | 分支、PR、版本、文档、CI 与发行治理 | 仓库维护者 |
| [Windows 签名政策](WINDOWS_SIGNING.md) | 测试构建、签名候选、签名身份与验证门禁 | 发行维护者 |
| [Windows 安装包审计](WINDOWS_INSTALLER_REVIEW.md) | 实际安装包拦截证据、根因与整改状态 | 发行维护者 |
| [SignPath 资格记录](SIGNPATH_ELIGIBILITY.md) | SignPath Foundation 资格与证据缺口 | 发行维护者 |
| [签名证据 JSON](windows-signing-evidence.json) | 逐 PE 签名与样本摘要机器可读证据 | 审计/发行工具 |

## 测试记录

- [歌词测试](testing/lyrics/README_LYRICS_P0_RACE_VALIDATION.md)：歌词 P0 竞态验证说明。
- [播放器栏测试](testing/playerbar/README_PLAYERBAR_VALIDATION.md)：播放器栏自动隐藏验证。
- [React 侧栏测试](testing/ui/README_REACT_SIDEBAR_TEST.md)：侧栏组件测试说明。
- [UI 预览测试](testing/ui/README_UI_PREVIEW.md)：UI 预览环境说明。
- [UI 状态测试](testing/ui/README_UI_STATE_TEST.md)：UI 状态回归说明。

## 历史开发记录

历史记录按主题归档，供追溯使用；它们不自动代表当前实现状态，也不应替代当前源代码和测试结果。

- [歌词功能历史](history/lyrics/)：歌词搜索、保存范围、中文复制和 CI 修复。
- [播放器栏历史](history/playerbar/)：播放器栏自动隐藏。
- [Stage 4 历史](history/stage4/)：阶段性实现与 URL 修复。
- [UI 预览历史](history/ui-preview/)：预览工具和测试运行器修复。
- [V9 历史](history/v9/)与 [V10 历史](history/v10/)：阶段性界面与布局调整。
- [窗口管理历史](history/window/)：窗口布局和最大化权限调整。

## 文档维护原则

1. 面向用户的当前使用说明放在仓库根目录 README 或本索引链接的当前文档中。
2. 已完成阶段的记录放入 `history/`；保留原始结论、日期、验证范围和未解决事项。
3. 测试说明放入 `testing/`，必须区分自动化测试、静态检查、Windows 实机验证和未执行项目。
4. 不要把“未找到问题”“静态推断”或“未运行”写成通过验收。
5. 文档链接应使用仓库内真实存在的路径；新增或移动文件时同步更新本索引。
