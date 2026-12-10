glorysdj.github.io
==================

主页 + 五个 tab：主页 / Favorites / 从中作梗 / Tweets / 行什。🐻‍❄️

**行什 tab**：`iframe` 嵌 https://glorysdj.github.io/hangshi/ —— 那是 **`hangshi` 仓库自己的 Pages**（谱系图 / 模型图 / 框架图），本仓库不存它的任何副本，所以 hangshi 一推上去这个 tab 就是新的。🐻‍❄️

- `?v=` 是 hangshi 的版本号（`index.html` 里 iframe 的 `data-src`）：改过 hangshi 就把 `?v=` bump 一次，绕开浏览器缓存。当前 `20261210b`（Ling 3.2 家族等 4 个新模型入库 + 谱系图 tooltip 架构图修复 + config 缺失改虚线标记 + 三个 tab 打生成时间戳 + 模型图 tab 按发布时间重排）。🐻‍❄️
- tab 按钮上的小徽标显示 hangshi 数据新鲜度：读同源 `hangshi/data/meta.json`（CI 每日写），取不到退回 `data/models.json` 的 `Last-Modified`；超过 30 小时标琥珀色。🐻‍❄️
- Tweets tab 由 `.github/workflows/tweets.yml` 定时刷 `tweets.json`（`scripts/fetch_tweets.py`）。🐻‍❄️
