# 欢迎来到 `livestream-agent-skills` Wiki

这里是 **李康（[@likanghebei](https://github.com/likanghebei)）** 构建的 **直播电商 Agent Skills 与专家包** 官方文档中心，适用于 **WorkBuddy / CodeBuddy** 等智能体环境，同时作为 [Grok for Builders](https://grok.com/builders) 申请的公开作品集。

> Public documentation for livestream e-commerce Agent Skills & Expert Packs covering **Douyin**, **WeChat Channels / WeChat Shop**, **Kuaishou**, and **Taobao Live**.

---

## 文档目录

| 页面 | 内容说明 |
|---|---|
| [安装与配置指南](Installation-Guide) | Windows 与 macOS/Linux 插件目录路径、目录命名注意事项、Python/FFmpeg 辅助脚本依赖 |
| [专家包总览与选型](Packs-Overview) | 6 个可安装专家包 + 1 份个人数字分身公开说明的定位对比与选型建议 |
| [实战工作流与示例](Workflows-and-Use-Cases) | 九人团队包的 4 条核心业务流（起盘、违规处置、内容素材、场次复盘）及高频 Prompt 示例 |
| [隐私脱敏与维护规范](Sanitization-and-Maintenance) | 脱敏红线、单包与团队包真源映射关系、本地与 CI 自动化质量校验 |

---

## 核心特色

- **实战驱动**：覆盖起号冷启、货盘分层、千川/ADQ/微信豆/磁力金牛投流、单品话术、中控场控、违规申诉与整改、短视频口播、广告素材逐秒诊断全链路。
- **工程化质检**：全仓 6 个专家包均接入 GitHub Actions 自动校验（`plugin.json`、`SKILL.md` Frontmatter、内部相对链接、隐私防泄露扫描与 Python 单元测试）。
- **零外部依赖脚本**：核心 ROI 测算、话术合规扫描、包校验器均仅依赖 Python 3.8+ 标准库（仅视频抽帧与转写脚本按需依赖本地 `ffmpeg` / `faster-whisper`）。
- **严格隐私脱敏**：绝不含真实聊天语料、客户账目、微信号或本机路径。
