# session-notes-pro

改造自第三方 remember（5 万安装，增速榜第一）。原版要装 hooks 做自动记录，很多用户嫌侵入。增强：**零 hooks、零配置**，`/recap` 从 git diff + 对话生成结构化日报（ shipped/decisions/unfinished/next ），`/handoff` 生成自包含交接提示词——新会话粘贴即可无缝续工，每条声明都能溯源到真实执行过的命令，不写意淫式展望。

用法：会话尾声 `/recap [push]` 收尾存档；换会话/交接前 `/handoff [for: 主题]`。

Pro 版：notes 自动索引周报 + 团队 handoff 模板库。
