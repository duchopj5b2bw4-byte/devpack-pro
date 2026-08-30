# Dogfood receipts — 实测证据存档

本目录存放插件开发过程中的实测报告原件。**每份报告按原样存档，包括其中的错误和后续勘误**——我们认为"报告会腐烂、错误要公开修"比"只展示完美结果"更能说明插件的可靠性。全部报告经历过一轮独立 fresh-agent 复测（与作者零共享上下文）。

| 报告 | 插件 | 独立复测结果 |
|---|---|---|
| [debug-report.md](debug-report.md) | debug-pro | ✅ 复测通过：另一个独立 agent 用新 planted bug（UTC 帧混用）验证了假设树/红→绿纪律 |
| [security-review.md](security-review.md) | security-review-pro | ⚠️ 复测发现 3 处作者错误（见下方勘误），但独立 agent 评价"提示词可用且覆盖面超过本报告" |
| [claude-md-audit.md](claude-md-audit.md) | context-pro | ⚠️ 复测发现 1 处作者事实错误（lockfile 断言），已按 Unverifiable 档勘误 |
| [design-review.md](design-review.md) | design-pro | ✅ 复测通过：另一独立 agent 按同规范审查落地页，方法论一致 |

## Errata（独立复测发现的作者错误，公开修正）

**security-review.md**：
1. 行号整体漂移 7–8 行（写报告时引用了旧版文件）
2. 断言"密钥已进 git 历史"——测试目录无 .git，该断言不可证
3. "`new URL` 抛异常会 500 并回栈"——**错**。独立 agent 用 10 个恶意输入实测：WHATWG 解析器对 origin-form 路径宽容，未找到可触发崩溃的输入

**claude-md-audit.md**：
1. 断言"仓库存在 package-lock.json"——**错**。目录无任何 lockfile，pnpm 指令应归 Unverifiable（无证据不判定）而非 Contradicted

## 独立复测中 agent 产出超过原报告的部分（已吸收进插件修复）

- security-review-pro agent 额外发现：/user 端点无鉴权 + SELECT *、非常数时间比较、Content-Type 缺失
- context-pro agent 提出第 5 分类 Unverifiable + "既有审计文档不是事实来源"规则 → 已进 v1.1.0
- 全部缺口清单见仓库根 CHANGELOG.md 的两轮测试记录

> 时间戳：2026-08-30。报告原件对应测试场快照，不复现最新仓库状态——这本身就是"报告会过期"原则的活例。
