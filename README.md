# DevPack Pro — 10 个实战增强版 Claude Code 插件

[English](README.en.md) | 中文

开源插件里需求最硬的 10 个概念（官方市场合计 300 万+ 安装验证），逐个重写并补上原版的短板。全部原创提示词，MIT 许可，**10/10 实测**。

## 目录

| # | 插件 | 改造自（安装量） | 核心增强 |
|---|---|---|---|
| 1 | [simplify-pro](plugins/simplify-pro/) | code-simplifier (21–34万) | 测试验证+回滚+量化报告，已实战 v1.1 |
| 2 | [commit-pro](plugins/commit-pro/) | commit-commands (17万) | 约定式提交+破坏性变更检测+PR 正文+changelog |
| 3 | [review-pro](plugins/review-pro/) | code-review (26–43万) | 严重度×置信度打分，先验证再报告，杀误报 |
| 4 | [context-pro](plugins/context-pro/) | claude-md-management (28万) | token 预算纪律+矛盾检测，兼容 AGENTS.md |
| 5 | [design-pro](plugins/design-pro/) | frontend-design (56–110万) | 反 AI 味设计规范+中文排版规则 |
| 6 | [feature-dev-pro](plugins/feature-dev-pro/) | feature-dev (25万) | 探索/架构/实现三 agent + 权衡文档 |
| 7 | [security-review-pro](plugins/security-review-pro/) | security-guidance (24万) | OWASP 映射清单+密钥泄露扫描 |
| 8 | [session-notes-pro](plugins/session-notes-pro/) | remember (5万) | 零 hooks 依赖，/recap + /handoff |
| 9 | [test-writer-pro](plugins/test-writer-pro/) | 测试类需求（Playwright 18万佐证） | 行为钉死测试+框架自动识别 |
| 10 | [debug-pro](plugins/debug-pro/) | Superpowers 调试工作流 (48万套件) | 假设树+根因契约，禁贴创可贴修复 |

> ✅ **10/10 全部实测**：每个插件都在真实代码上跑过并有可复现产物（红→绿闭环、审查报告、审计报告、架构文档、设计报告）。测试场与报告样例见 `docs/` 与各插件 README。

## 安装

```bash
/plugin marketplace add <你的GitHub用户名>/devpack-pro
/plugin install simplify-pro@devpack-pro    # 或任意单个
```

## 定价建议

- **免费层**：GitHub 全部开源（分发 + 口碑），官方目录逐个提交搏曝光
- **Pro 捆绑**（Lemon Squeezy / Creem，$49）：10 个插件 + license key 解锁的团队规范包（统一 commit 语言/审查基线/设计 token）
- **单买**（$19）：只想要某一个的买家
- simplify-pro 单品数据最好，拿它当引流主门面

## 法律与口碑

- 所有提示词为原创撰写，未复制上游文本；README 中注明概念出处
- MIT 允许商用改造，但**换皮零改动必被社区识别**——每个插件的增强点就是产品本身
- 上架前建议对每个插件跑一遍 simplify-pro 的实战校验流程（真实项目 + 行为钉死测试）
