# 推广文（掘金/知乎主稿）——可直接发

---

## AI 写的代码越改越烂？我把 10 个工作流插件全部实测了一遍

用 Claude Code 写代码三个月，我受够了四件事：**越简化越乱**（AI 帮你"清理代码"，清理完测试挂一片）、**审查报告全是噪音**（10 条发现 8 条误报）、**修 bug 贴创可贴**（空 catch + sleep 大法）、**CLAUDE.md 越养越歪**（里面写着的命令一半不存在）。

于是我干了个狠活：把官方插件市场里安装量最高的 10 个开源工作流逐个重写，补上它们缺的安全网，然后**每个都在真实代码上跑一遍**——不是"应该能用"，是跑给你看。

### 先看实测数据

**1. 简化代码（simplify-pro）**：一个 AI 写的计费模块，LOC 111→78、最大嵌套 7→2。关键不是省行数，而是**每批改动后自动跑测试套件**——我故意做了一次"看起来更优雅"的坏简化，测试当场抓住（7 过 1 挂），自动回滚回 8/8 绿。官方 34 万安装的 code-simplifier 是盲改的，这是本质区别。

**2. 代码审查（review-pro）**：真实 diff 上跑出 1 条 P1——礼物收据一边打印价格一边声称"不显示价格"（测试钉死的自相矛盾行为）。每条发现必须写清攻击/故障场景、置信度低于 80% 不进主报告，还有"已排查无问题"清单。噪音才是 AI 审查没人用的原因。

**3. 修 bug（debug-pro）**：日结报表吞进次日零点订单。流程是复现（先写红的测试）→ 假设树（时区混用？排除。夏令时？排除。**闭区间上边界**？证实）→ 一段机制解释 → 修复 → 测试转绿 → grep 同类隐患。明令禁止空 catch 和 sleep 蒙混。

**4. 安全审查（security-review-pro）**：一个 30 行的 demo server，挖出 2 Critical（SQL 拼接、密钥进 git 历史）+ 1 High（/admin 零鉴权）。规矩是：**写不出攻击场景的不算发现**——治的就是恐吓式报告。

**5. 测试生成（test-writer-pro）**：给无测试的遗留代码钉行为，`formatBytes(true)` 返回 "1 B"、`"-1h"` 丢负号、`"1,5h"` 变 300 分钟——三个疑似 bug 全部**钉住并标注，但不修**。先钉行为再重构，才是安全顺序。

还有 commit-pro（破坏性变更自动检测）、feature-dev-pro（架构方案没批准绝不开写）、context-pro（逐条对着代码验证 CLAUDE.md，我那个测试场 9 条指令准确率 11%）、design-pro（中文排版规则：行高 1.8、禁字距、中文字体栈）、session-notes-pro（零配置的交接文档）。

### 安装

```bash
/plugin marketplace add duchopj5b2bw4-byte/devpack-pro
/plugin install simplify-pro@devpack-pro   # 或任意单个
```

开源在 GitHub：`github.com/duchopj5b2bw4-byte/devpack-pro`，MIT。每个插件的 README 里都写了"改造自哪个上游 + 我们改了什么"，不玩换皮。

### 诚实的部分

10 个插件**全部**在真实代码上跑过，每个都有可复现的实测产物：6 个是全流程闭环（上面全是真数据），4 个是专项验证（安全审查报告、CLAUDE.md 审计、架构审批门、设计审查）。Pro 版（团队规范包/CI 集成）走 license key，免费版无阉割——先让免费版替我说话。

---

# 短版文案

**知乎想法/即刻**：AI 代码的四大烂：越清越乱、审查全噪音、修 bug 贴创可贴、CLAUDE.md 里一半是假命令。我把官方市场安装量最高的 10 个工作流全部重写+实测了一遍，测试数据贴图。开源：github.com/duchopj5b2bw4-byte/devpack-pro

**X/Twitter (EN)**: I rewrote the 10 most-installed Claude Code plugins with the guardrails they ship without — then dogfooded every one. Simplify: LOC 111→78, tests green every batch. Debug: reproduce→hypothesis→red→green, no band-aids. MIT, open source. github.com/duchopj5b2bw4-byte/devpack-pro

**小红书**（标题）: 我把 AI 编程助手的 10 个烂毛病全治了（附实测截图）

> 发布位：掘金 + 知乎专栏 + V2EX 分享创造节点 + X。文末两行固定：GitHub 开源 + 商店链接（LS 上架后补）。

---

# V2EX 分享创造版（语气不同：第一人称、技术向、零营销腔）

**标题**：开源——把官方市场安装量最高的 10 个 Claude Code 工作流重写并全部实测了一遍

用 Claude Code 干活几个月，攒了些不满：简化代码的插件是盲改的（不跑测试）、代码审查误报泛滥、修 bug 爱贴创可贴、CLAUDE.md 养着养着一半是假命令。于是把官方市场里安装量最高的 10 个开源工作流（frontend-design 110 万、code-review 43 万、code-simplifier 34 万……）逐个重写了一遍，每个都补上原版缺的验证环节，并且全部在真实代码上跑过：

- simplify-pro：计费模块 LOC 111→78、嵌套 7→2，每批改动后自动跑测试，故意塞的坏简化被测试当场抓住并回滚
- review-pro：在真实 diff 上抓出一个"礼物收据声称不显示价格却打印价格"的 P1，规则是写不出故障场景的不算发现
- debug-pro：日结报表吞次日零点订单，假设树排查（时区❌ 夏令时❌ 闭区间上边界✅）→ 红测 → 一行修复 → 绿
- security-review-pro：30 行 demo server 挖出 2 Critical + 1 High，每条带可执行攻击场景
- context-pro：把一份真实风格的 CLAUDE.md 审计到 11% 准确率（2 条不存在的命令、2 条与 package-lock.json 矛盾的约定）

结构上就是标准的 plugin/marketplace 目录：每个插件一个 agent/command/skill，提示词全部原创（README 标注了改造自谁），MIT。

GitHub：github.com/duchopj5b2bw4-byte/devpack-pro
落地页（按自家 design-pro 规范做的，欢迎挑刺）：duchopj5b2bw4-byte.github.io/devpack-pro

安装：`/plugin marketplace add duchopj5b2bw4-byte/devpack-pro`

有个 Pro 版（团队规范包 + CI 门禁，$49）养活这个项目，免费版无阉割。欢迎拍砖，尤其欢迎对提示词写法本身的意见。

> 发布提醒：V2EX 发 /go/create 分享创造节点。这个社区反感营销，回帖重点收集技术反馈，Pro 只一句带过。
