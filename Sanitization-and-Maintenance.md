# 隐私脱敏与维护规范（Sanitization & Maintenance）

## 1. 隐私与脱敏红线

本仓库为公开作品集，**严格禁止**包含以下任何信息：

- 真实微信聊天语料、真实对话 few-shot、腾讯文档正文
- 真实客户/达人账号名、店铺名、经营账目与后台截图/读数
- 微信号、内部账号标识、API Token、个人凭证或本机绝对路径
- 本地聊天导出与解析脚本

所有经营示例数值均为演示口径或行业经验基线，不对应任何真实主体。详细脱敏范围可查阅 [`livestream-commerce-operator/SANITIZATION-NOTES.md`](https://github.com/likanghebei/livestream-agent-skills/blob/main/livestream-commerce-operator/SANITIZATION-NOTES.md)。

---

## 2. 单包与团队包同步约定

仓库内团队包（`livestream-commerce-team`）与 5 个单专家包共享核心领域方法论，维护时遵循 [`CONTRIBUTING.md`](https://github.com/likanghebei/livestream-agent-skills/blob/main/CONTRIBUTING.md) 中的真源映射表：

- 平台规则、违规红线、通用指标口径变更时，双向核对团队包与对应单包；
- 团队协作协议（`handoff-protocol.md`）仅维护在团队包内；
- 单包独有的交付母版与脚本按各自版本独立演进。

---

## 3. 自动化质量校验（CI）

每次向 `main` 分支推送或提交 Pull Request，GitHub Actions（[`.github/workflows/ci.yml`](https://github.com/likanghebei/livestream-agent-skills/blob/main/.github/workflows/ci.yml)）会自动执行 5 项检查：

1. **全仓 6 包元数据与死链检查**：校验所有 `plugin.json`、`SKILL.md` Frontmatter 及内部相对路径链接。
2. **隐私脱敏扫描**：自动拦截本机路径、敏感标识、Token 与私有备份标记。
3. **Python 语法编译检查**：校验全仓所有 `.py` 脚本无语法错误。
4. **团队包深度规范校验**：运行 `livestream-commerce-team/scripts/validate_pack.py`。
5. **单元测试**：运行 `livestream-commerce-team/tests` 与 `livestream-commerce-operator/tests` 全部测试用例。

---

## 4. 版权说明（License）

作者尚未为本仓库指定开源许可证（All Rights Reserved）。如需商用、修改或二次分发，请先联系仓库所有者 [@likanghebei](https://github.com/likanghebei)。
