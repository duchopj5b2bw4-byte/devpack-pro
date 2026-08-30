# 演示视频脚本（小红书/B站竖屏 60–90 秒）

> 素材全部现成：`simplify-pro-testbed`、`debug-pro-testbed`、落地页。逐镜头给命令和预期画面，照着录即可。录完发布位：小红书（标题见 promo 文件）/ B站 / 掘金视频区。

**前期准备（录之前跑一遍热身，避免现场翻车）**
```bash
cd simplify-pro-testbed && git log --oneline        # 确认三个提交还在
npm test                                            # 8/8 绿
cd ../debug-pro-testbed && npm test                 # 1/1 绿
```

---

## 镜头 1｜Hook（0–5 秒，决定完播率）

**口播**："AI 写的代码越改越烂？我写了个插件，它改代码之前先跑测试，改砸了自己回滚。"

**画面**：终端全屏，手动输入 `/simplify-pro:simplify`（用大字号终端，字号调到 18+，录屏区域只留终端）。

---

## 镜头 2｜Simplify 实战（5–25 秒）

**操作**：在 simplify-pro-testbed 里执行（如未安装插件，直接说"这是插件输出"并 cat 提前存好的报告；已安装则真跑 `/simplify-pro:scan src` + `/simplify-pro:simplify`）：

```bash
/simplify-pro:scan src
```

**预期画面**：热点表——discount.js 嵌套 7、LOC 35 标红。

```bash
/simplify-pro:simplify
```

**预期画面**：批处理输出 + 最终报告表（LOC 111→78、嵌套 7→2、Checks 8/8）。

**口播**："官方 34 万安装的简化插件是盲改。我的每批改动后自动跑测试，失败自动回滚——这是报告，行数、嵌套、验证状态全有。"

---

## 镜头 3｜Review 抓真 bug（25–40 秒）

**操作**：`/review-pro:review`

**预期画面**：报告表定格在 P1 那行——"礼物收据声称不显示价格，却打印了 $80.00"。

**口播**："审查插件全部带置信度打分，每条发现必须写出具体故障场景，低于 80% 不进主报告。它还抓到一个我自己都没发现的真 bug。"

---

## 镜头 4｜Debug 红转绿（40–55 秒）

**操作**：切到 debug-pro-testbed：

```bash
cd ../debug-pro-testbed
npm test          # 先展示 fail 状态？——已修好，所以录之前用 git stash 还原 bug：
# 录制前准备：git stash list 里预存一份"未修复"版本，镜头里 pop 出来跑红 → stash 回去跑绿
```

**预期画面**：`not ok` 红 → 一行修复 → `pass 1 fail 0` 绿。

**口播**："修 bug 有契约：先复现（红）、写清楚机制、修复后测试转绿，空 catch 和 sleep 蒙混是被明令禁止的。"

---

## 镜头 5｜CTA（55–70 秒）

**画面**：落地页 https://duchopj5b2bw4-byte.github.io/devpack-pro/ 缓慢下滚（数据区 → 插件表 → 定价）。

**口播**："10 个插件全部这么测过来的，报告全开源。装一行命令，GitHub 仓库在简介。"

**字幕/置顶评论固定**：
```
GitHub: github.com/duchopj5b2bw4-byte/devpack-pro
安装: /plugin marketplace add duchopj5b2bw4-byte/devpack-pro
```

---

## 备选镜头（B站长视频可加）

- **install 实录**：Plugin Management → Discover → `+` → 装 devpack-pro → `/` 菜单出现 10 组命令
- **test-writer 段**：`node -e "console.log(require('./src/parseDuration').parseDuration('-1h'))"` 输出 60（"负号被吃了——测试钉住它，报告里标疑似 bug 而不是擅自修"）
- **context-pro 段**：审计报告 11% 准确率那页

## 发布清单

- [ ] 封面：报告表截图 + 大字"AI 改代码，先跑测试再说话"
- [ ] 简介区：GitHub 链接 + 安装命令（同上两行）
- [ ] 标签：#ClaudeCode #AI编程 #程序员 #效率工具 #开源
- [ ] B站加分区：编程 → AI；小红书发布时间 12:00 或 20:00（技术内容晚间更优）
