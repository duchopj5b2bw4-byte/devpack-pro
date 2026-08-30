# DevPack Pro — Claude Code 工作流插件（免费 3 件套 + Pro 全家桶）

[English](README.en.md) | 中文

免费包含 3 个完整插件（结构对齐官方市场安装量最高的开源概念，逐个补上原版短板，全部原创提示词、MIT）。**10/10 全家桶组件都经过两轮独立 fresh-agent 实测**，实测报告见 [docs/receipts/](docs/receipts/)。

## 免费插件

| 插件 | 改造自（安装量） | 核心增强 |
|---|---|---|
| [simplify-pro](plugins/simplify-pro/) | code-simplifier (21–34万) | 测试验证+失败回滚+量化报告（v1.1 实战：LOC 111→78、嵌套 7→2） |
| [session-notes-pro](plugins/session-notes-pro/) | remember (5万) | 零 hooks，/recap + /handoff，每条声明可溯源 |
| [design-pro](plugins/design-pro/) | frontend-design (56–110万) | 反 AI 味规范+中文排版+组件状态完备性 |

## Pro 全家桶（$49，私有 marketplace）

免费版之上再解锁 **7 个质量插件 + 高级插件 + 团队套件**：

- **review-pro**（审查：严重度×置信度打分，杀误报）
- **debug-pro**（调试：假设树+根因契约，禁贴创可贴）
- **test-writer-pro**（测试：行为钉死+TDD，实测落地过完整特性）
- **security-review-pro**（安全：OWASP 映射+攻击场景强制）
- **context-pro**（记忆：CLAUDE.md/AGENTS.md 逐条验证审计）
- **commit-pro**（提交：破坏性变更检测+PR 正文）
- **feature-dev-pro**（特性：探索→架构→实现，审批门）
- **report-pro**（报表自动化：CSV/JSON→日报周报，零编造数字）
- **ci-gate + team-pack**（CI 门禁 + 团队规范包）

购买后获得私有 marketplace 仓库协作者权限，一条命令安装全部。落地页：https://duchopj5b2bw4-byte.github.io/devpack-pro/

## 安装

```bash
/plugin marketplace add duchopj5b2bw4-byte/devpack-pro
```

## License

免费插件 MIT。Pro 为付费私有软件。
