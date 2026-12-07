# 安装与配置指南（Installation Guide）

## 1. 获取仓库

```bash
git clone https://github.com/likanghebei/livestream-agent-skills.git
```

也可以直接前往 [Releases 页面](https://github.com/likanghebei/livestream-agent-skills/releases) 下载对应版本的源码压缩包。

---

## 2. 安装专家包到 WorkBuddy / CodeBuddy

将你需要使用的专家包目录复制到客户端的专家插件目录，然后**重启客户端**，即可在「专家中心 → 我的专家」中看到并使用：

- **Windows**：
  ```text
  %USERPROFILE%\.workbuddy\plugins\marketplaces\my-experts\plugins\
  ```
- **macOS / Linux**：
  ```text
  ~/.workbuddy/plugins/marketplaces/my-experts/plugins/
  ```

### 目录命名注意事项（重要）

每个专家包的 `.codebuddy-plugin/plugin.json` 中的 `name` 字段是唯一标识：

- 5 个单专家包直接按原目录名复制即可：`livestream-commerce-operator`、`live-script-copywriter`、`live-compliance-reviewer`、`oral-script-coach`、`video-ad-teardown`。
- **九人团队包**：仓库内目录名为 `livestream-commerce-team/`，其 `plugin.json` 内的插件 ID 为 `livestream-commerce-master`。复制到插件目录时，请命名为 **`livestream-commerce-master/`**。
- `my-digital-twin/` 仅为公开说明文档，不包含私有语料与可执行安装文件。

---

## 3. 可选脚本环境依赖

大部分方法论与规则资产为纯 Markdown，**无需任何本地环境即可使用**。若需调用附带的辅助脚本：

| 专家包 | 脚本 | 环境要求 |
|---|---|---|
| `livestream-commerce-operator` | `roi_calc.py`、`compliance_scan.py` | Python 3.8+（零外部依赖） |
| `livestream-commerce-team` | `roi_calc.py`、`checkup_metrics.py`、`validate_pack.py` | Python 3.8+（零外部依赖） |
| `livestream-commerce-team` / `video-ad-teardown` | `media_probe.py`、`extract.py` | Python 3.8+、本机安装 `ffmpeg` / `ffprobe` |
| `livestream-commerce-team` / `video-ad-teardown` | `asr.py` | Python 3.8+、`ffmpeg`、`faster-whisper` |

---

## 4. 常见问题排查

- **重启后看不到专家？** 检查复制进去的子目录第一层是否直接包含 `.codebuddy-plugin/plugin.json`（避免多嵌套了一层文件夹）。
- **团队包找不到成员？** 确认目录名已命名为 `livestream-commerce-master`，且没有改名或删减 `agents/`、`skills/`、`avatars/` 目录。
