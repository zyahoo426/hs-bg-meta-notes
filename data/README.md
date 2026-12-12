# 抓取数据说明（2026-12-12）

原始数据由本仓库的整理流程从 HSReplay 页面内嵌 JSON 与暴雪官方补丁页直接抓取，未经人工改写，可用于复核 `../酒馆战棋37.2.2_上分速查.md` 中的每一条结论。

| 文件 | 来源 | 内容 |
|---|---|---|
| `pn.html` / `pn.json` | https://hsreplay.net/zh-hans/battlegrounds/patch-notes/37.2.2/ | 补丁 37.2.2 页面原文；`pn.json` 是其内嵌 `react_context`，含 116 条改动（卡牌 ID、中文名、本数、新增/移除/改动、改动前后卡图） |
| `meta.html` / `meta.json` | https://hsreplay.net/zh-hans/battlegrounds/ | 战棋环境快照页；`meta.json` 为 19 套流派的梯度、难度、核心卡、摘要 |
| `comps.html` / `comps.json` | https://hsreplay.net/zh-hans/battlegrounds/comps/ | 流派总览页；含 `comp_tier_rank`（同梯度内排名）与上一期梯度 |
| `comps.txt` | 由 `meta.json` 派生 | 19 套流派的一行式清单 |
| `comps_raw.jsonl` | 由 `comps.json` 派生 | 同上，每条一行 JSON 便于处理 |
| `guides.json` | https://hsreplay.net/api/v1/battlegrounds/comp_guides/ | HSReplay 流派攻略 API（英文原文）：how_to_play / when_to_commit / core_cards / addon_cards |
| `guides_zh.json` | 各流派代表卡牌页 `/zh-hans/battlegrounds/minions/<id>/` | 同一批攻略的**中文版**，取自页面内嵌 `react_context.comps`（19 套齐全） |
| `guides_zh_readable.txt` | 由 `guides_zh.json` 派生 | 排版后的中文攻略正文，是速查表第三、四节的直接来源 |
| `card96786.json` | https://hsreplay.net/zh-hans/battlegrounds/minions/96786/ | 单卡页内嵌数据（布莱恩·铜须），用于确认"卡牌页携带中文流派攻略"这一路径 |
| `heroes.json` / `minions.json` | 对应页面内嵌 `react_context` | 英雄页与随从页只下发 `mechanics`、`season_number` 等元信息，**不含胜率**（统计走需要登录的前端接口），故速查表未给具体胜率 |
| `blizzard.html` / `blizzard.txt` | https://hs.blizzard.cn/news/24323167/index.html | 暴雪官方 37.2.2 补丁全文；`blizzard.txt` 为去标签后的纯文本（战棋部分在"酒馆战棋更新"之后） |

## 复核要点

- 补丁方向（加强野兽/机械/元素，削弱亡灵/野猪人/海盗/畸变怪/龙）出自 `blizzard.txt` 第 84 行的开发者注释。
- "神殿守卫 4→5 本、巨大的金刚鹦鹉 3→4 本、灰雾渗透者 3→4 本"三条池位变动是速查表判断"变慢"的依据，见 `blizzard.txt` 第 102、129、186 行附近。
- 梯度依据 `meta.json` 的 `comp_tier` 字段，`metaPeriod.patchVersion` 为 `37.2.2`，`season_number` 为 15。
- 抓取时间 2026-12-12，补丁上线 2026-12-10，属新补丁第一周，梯度会继续漂移。
