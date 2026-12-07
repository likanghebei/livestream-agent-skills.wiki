# 专家包总览与选型（Packs Overview）

本仓库共包含 **6 个可安装专家包** 与 **1 份个人数字分身公开说明**。

---

## 应该装团队包还是单专家包？

- **需要一站式全链路操盘（起号、复盘、跨域协同）**：优先安装 **`livestream-commerce-team`**（1 主管 + 8 专岗），单域问题直派专人，跨域需求由主管按预设工作流串场并过四关终检；小团队（2–4 人）也会自动输出兼岗映射表。
- **只想解决某一类高频痛点（轻量化、独立开箱）**：按下方场景选装对应的单专家包即可。

---

## 全部专家包清单

### 1. `livestream-commerce-team`（`v2.0.0`｜Team 型，插件 ID：`livestream-commerce-master`）
- **定位**：九人直播运营团队（主管李康 + 8 位专岗成员）。
- **编制分工**：
  - **李康**（`livestream-master-lead`）：判域、分派、串场、汇编、四关终检、小团队兼岗映射
  - **李峰**（`livestream-operator`）：账号诊断、GMV 目标拆解、冷启陪跑、场次复盘
  - **李琳**（`merchandising-planner`）：货盘分层（A/B/C·D·E/F）、选品测款、价格带与毛利
  - **李涛**（`paid-traffic-buyer`）：千川 / ADQ / 微信豆 / 磁力金牛预算、计划搭建、保本 ROI 与止损
  - **李悦**（`live-script-copywriter`）：单品话术、开场留人、塑品、价格释放、过款编排
  - **李晨**（`live-room-controller`）：开播前点检、中控台本、实时救场、大场排班
  - **李正**（`live-compliance-reviewer`）：违规定级、切片时间戳定位、申诉材料、整改 SOP
  - **李航**（`oral-script-coach`）：前 3 秒钩子、五槽位结构卡、15–25s 投流脚本、发布前体检
  - **李锐**（`video-ad-teardown`）：抽帧联系表、响度/静默探测、词级 ASR 转写、逐秒改法

### 2. `livestream-commerce-operator`（`v3.0.0`｜Single Agent）
- **定位**：单人全能直播操盘手，覆盖账号诊断、货盘排品、投流 ROI、场次复盘与话术合规扫描。
- **亮点**：附带零依赖 `roi_calc.py`、`compliance_scan.py`（含单元测试）与标准 HTML 交付母版。

### 3. `live-script-copywriter`（`v2.0.1`｜Single Agent）
- **定位**：专注直播间单品话术与过款编排，覆盖开场钩子、塑品、价格锚定、憋单逼单、主播手卡及十类目合规改写。

### 4. `live-compliance-reviewer`（`v2.0.0`｜Single Agent）
- **定位**：专注直播违规复盘与平台处罚处置，覆盖处罚定级、切片定位到秒、申诉胜率判断与材料写作、整改 SOP 与账号关联风控。

### 5. `oral-script-coach`（`v2.3.0`｜Single Agent）
- **定位**：专注短视频口播脚本，覆盖爆款拆解五槽位结构卡、前 3 秒钩子设计、逐句审稿与发布前十项体检。

### 6. `video-ad-teardown`（`v3.0.0`｜Single Agent）
- **定位**：专注竖版信息流广告素材跑量诊断，结合 `ffprobe` 基线、前 5 秒高密抽帧、带时间戳联系表与 ASR 转写，输出自包含 HTML 逐秒改法报告。

### 7. `my-digital-twin`（`v3.0.0`｜Public Overview）
- **定位**：个人数字分身与增量自我蒸馏工作流的公开方法论说明。为保护隐私，仓库内**不包含**原始/脱敏聊天语料、真实 few-shot 及本地导出脚本。
