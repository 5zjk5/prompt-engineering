# Reddit 渠道规则（五步法·第 4 步）

> 只在 SKILL.md 路由判定为「Reddit 渠道」或「全渠道」时读本文件。
> 输入：第 2 步产出的核心动作词表。产出：证据入 `证据记录.xlsx`（规范见 SKILL.md §四）+ 痛点集中在哪。
> 分工：本文件只管**检索与取证**；判定纪律（红线 / 深度下限 / 量级门槛 / 商业闭环 / 衍生核对）一律按 SKILL.md §三 执行。
> 取数通道唯一：**老板浏览器模拟人工**。禁止脚本/爬虫/API/`.json` 端点（2026-12-31 实测已否决，见 SKILL.md 铁律 4）。

## 1. 语言与覆盖

Reddit 只有英语，但**内容覆盖必须收全面**：产品词、痛点词、竞品名、场景词、替代说法**各出检索式并行跑**，每个方向都看到位。

## 2. 谷歌站内搜语法

| 用途 | 写法 | 说明 |
|---|---|---|
| 全站泛搜 | `best mechanical keyboard site:reddit.com` | 关键词放前放后效果一样 |
| 指定某板块 | `site:reddit.com/r/ChatGPT prompt` | **不要写 `site:https://reddit.com`——site: 后面只跟域名/路径，带 https:// 无效** |
| 多板块 | `(site:reddit.com/r/ChatGPT OR site:reddit.com/r/LocalLLaMA) battery issue` | 每个 site: 都要带自己的板块路径，**两个 site: 写成一样 ≠ 多板块** |
| 排除某板块 | `site:reddit.com ai tools -site:reddit.com/r/singularity` | 前缀减号 |
| 时间过滤 | `site:reddit.com best vpn after:2026-01-01` | **时间必须严格过滤最近一年以内** |

**时间过滤两种方式（强制二选一）**：
1. 检索式末尾加 `after:YYYY-MM-DD`——日期**每次调研时现算**（当天日期减一年），不要写死历史日期；
2. 谷歌搜索结果顶部「工具 → 过去一年」（滚动窗口，效果等同）。

> 提醒：谷歌只收录 Reddit 的一部分帖子，站内搜结果不全。谷歌站内搜负责"捞到帖子"，Reddit 站内搜（Top 按历史需求 / New 按近期活跃）负责补盲区，两者都要跑。
> 提取谷歌结果时**忽略"AI 模式回答/AI Mode"行**（常占首行且无 URL），从第一个真实结果算起。

## 3. 场景检索式设计（按 Reddit 用户的说话习惯造句）

从第 2 步核心动作词表出发，按意图套用以下句式模板；每类至少 1-2 个变体，不同板块替换相应关键词。**深度下限要求每方向覆盖 ≥3 类句式**（SKILL.md §三-B）：

| 意图 | 句式模板 | 示例 |
|---|---|---|
| 直接需求 | `is there a tool to {动作}` / `any way to {动作}` / `how do I {动作}` | "is there a tool to remove vocals" |
| 求推荐 | `best {品类} for {场景}` / `what do you use for {场景}` | "best background music remover for youtube" |
| 竞品替代 | `{竞品} alternative` / `like {竞品} but {差异}` / `switched from {竞品}` | "like Moises but free" |
| 价格痛点 | `{竞品} worth it` / `{竞品} too expensive` / `free alternative to {竞品}` | "Moises subscription worth it"（商业闭环 ①付费意愿取证也靠它） |
| 差异化切入 | `{竞品} great but` / `the problem with {竞品}` / `{竞品} stopped working` | "CapCut great but watermark" |
| 情绪/退坑 | `waste of money` / `cancelled my subscription` / `scam` | 配合竞品名搜吐槽面 |
| 人群+场景 | `as a {人群} how do I {动作}` / `{人群} need {品类}` | "as a podcaster how do I clean up audio" |

判读信号（读到帖子后归类用）：
- "Is there a tool that can…" → 直接需求
- "Any free alternative to X?" → 价格痛点 + 竞品验证 + 愿付锚点（商业闭环维度①取证）
- "X is great but it can't…" → 差异化切入点

**帖子少时的加挖套路**（未达 SKILL.md §三-B 停止条件 = 禁止退出）：换板块（大板块挖完挖小垂直板块）、换句式、换人群词、用帖子里的原话反提新词再搜；Reddit 侧挖完还有 X 侧交叉。

## 4. 执行纪律（防风控）

- 每个检索式至少看**前 5-10 个帖子标题**。
- 与产品方向相关的帖子**必须点进详情页读评论**（每个方向至少实读 2-3 帖），评论尽可能多读、重点高赞。
- 只用老板已登录的本地浏览器，模拟真人：导航后等 3-5 秒、滚动、逐帖打开；禁止高频翻页；**禁止任何脚本/`.json` 抓取**。
- **厂商运营内容识别标注**：厂商运营的 subreddit、产品自动分享帖、水军盘点帖。
- **作者名要记录**：同一作者多帖按 1 人计（SKILL.md §三-B 计数纪律），Excel 证据表有作者列。

## 5. 本渠道自检项（收口前核对）

- [ ] 五类检索式（产品词/痛点词/竞品名/场景词/替代说法）全部并行跑过
- [ ] 所有谷歌检索式都带时间过滤（after: 现算日期或"过去一年"）
- [ ] 七类意图句式至少各跑过 1 个变体；每方向覆盖 ≥3 类句式
- [ ] 每个方向实读 2-3 帖详情页+评论
- [ ] 帖子数未达停止条件的方向都做了加挖，穷尽退出的附了检索式清单
- [ ] 证据已按 SKILL.md §四 进 `证据记录.xlsx`（方向标签/句式类别/作者列齐全）
- [ ] 厂商运营内容已识别标注
