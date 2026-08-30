# Design Review — index.html（design-pro 审查模式实测）

审查对象：`index.html`（AI 生成的中文 SaaS 落地页）。分级：`AI-slop 默认` / `与系统不一致` / `可访问性` / `打磨`。每条给出可直接抄写的替换值。

## AI-slop 默认（最高优先级）

| 位置 | 问题 | 替换值 |
|---|---|---|
| `.hero` | 紫蓝渐变主视觉（135deg #7c3aed→#2563eb）——AI 默认审美第一特征 | 单一品牌色实底 `#1d4ed8`，或同色系极弱渐变 `#1e40af→#2563eb`（tone-on-tone） |
| `.btn`（两处） | 橙红渐变按钮——与 hero 渐变构成两套互相打架的强调色系统 | 单一 accent `#1d4ed8`；hero 上用白底深字按钮反色 |
| `.card` | 全站统一 24px 圆角白卡 + 紫色大阴影，等宽三列网格 ×2（features 和 stats 结构完全雷同） | 圆角收敛为一档 `12px`；阴影改中性 `0 1px 3px rgba(0,0,0,.1), 0 8px 24px rgba(0,0,0,.06)`；stats 改三列数据行（数字左对齐 + 说明小字），打破卡片阵列 |
| 导航/卡片标题 | emoji 当图标（🚀⭐💰📚📋📅📊💬📁🔌） | 统一 16px/1.5px 描边线性图标一套（如 lucide），颜色 currentColor |
| `* { transition: all 0.3s }` | 全局 transition-all——性能与克制双输 | 只对交互元素：`transition: background-color .15s ease-out, border-color .15s ease-out, transform .15s ease-out`；删掉 `*` 上那条 |

## 与系统不一致

- **两套间距节奏混用**：`13px 17px`（nav）与 8/16/24/64/96 并存 → 统一 4px 基准节奏：nav `padding: 16px 24px`，gap 取 16/24/48 档
- **圆角三档混用**：9999px 药丸按钮、24px 卡片、无圆角 footer → 收敛为 `6px / 12px` 两档，按钮跟卡片走 12px
- **强调色职责混乱**：`.card h3` 用紫色当层级手段 → 层级靠字号+字重（20px/600 vs 14px/400），颜色回归 `#111827`

## 可访问性（阻塞级）

- `.hero p` `opacity: .55` 压在渐变上 → 白字对比度不达 4.5:1 → `opacity: .92`
- `.card p` `#9ca3af` on white ≈ 2.5:1 → 正文灰下限 `#6b7280`（4.6:1）
- 全页无 `:focus-visible` → 增加 `:focus-visible { outline: 2px solid #1d4ed8; outline-offset: 2px }`
- `.btn` 8×16 padding 实际高度 ~32px，触控目标 < 44px → `padding: 12px 20px`
- `.nav a` 无 hover/focus 区分且点击区仅文字 → `padding: 8px 12px` 补足

## 中文排版（CJK 规则）

- `.hero h1` `letter-spacing: 0.08em` 用在中文上 → **删除**（CJK 禁字距）
- 中文正文 `line-height: 1.4` → `1.8`（中文正文 1.7–1.9）
- 字体栈 `"Inter", sans-serif` 无中文回退 → `-apple-system, "Segoe UI", "PingFang SC", "Microsoft YaHei", sans-serif`
- 标点悬挂/避头尾：`text-align: justify` 未用，当前安全；引入分栏时需加 `text-justify: inter-ideograph`

## 打磨

- 缺组件状态：按钮无 hover 实际变化（transition-all 掩盖）、列表类内容无 empty/error 设计稿 → 补 hover `background: rgba(29,78,216,.08)`；组件化时先补 loading/empty/error
- "效率提升 300%" 无来源——文案风险，标注给运营
- `lang="zh-CN"` ✅、语义结构 ✅ ——这两处做对了，保持

**结论**：阻塞项 2（对比度）+ 高优 5（slop 视觉/图标/transition-all），按上表替换值可一次性过。未覆盖：真实多字号渲染（浏览器实测）、移动端断点（页面未写 media query——移动端等于没有设计，建议排期）。
