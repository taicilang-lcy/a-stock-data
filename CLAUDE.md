# CLAUDE.md — a-stock-data（lcy fork）

> Claude Code 打开本目录时**自动加载**本文件。这是 [simonlin1212/a-stock-data](https://github.com/simonlin1212/a-stock-data) 的 fork（[taicilang-lcy/a-stock-data](https://github.com/taicilang-lcy/a-stock-data)），版本 `3.4.0-lcy.4`。

## 这是什么

A股全栈数据 **Claude Code Skill**（单文件 `SKILL.md`）。10 层数据源 / 45 端点（42 主端点 + 3 官方备胎）：行情、研报、信号、资金面、新闻、基础数据、公告、打板、ETF期权、舆情互动。完整用法见 `SKILL.md`，完整变更见 `CHANGELOG.md`。

## lcy fork 相对 upstream 改了什么（v3.4.0-lcy.4）

> **v3.4.0-lcy.4（2026-08-31 分钟K线层）**：新增 §1.3 腾讯分钟K线（`ifzq.gtimg.cn/.../mkline`，单次 800 根 + 12 位锚点 `YYYYMMDDHHMM` 翻页，m1≈1个月/m5≈5-6个月/m30·m60≈1年）+ §1.4 同花顺 1 分钟线（`d.10jqka.com.cn/v6/line/hs_{code}/60/{year}.js` 路径 60 实为 1 分钟，全年一文件 ~13000 根，日聚合 OHLC 与官方日线 54/54 天全等）。**关键精度结论：** 腾讯分钟K为快照合成，high/low 每月约 20 天比官方少 1~3 tick（触及型回测会低估触发率），THS 1 分钟为逐笔合成、精度最高。tick/分笔历史无免 key 源。端点 43→45（512400 实测 + Tushare fund_daily 交叉验证）。
>
> **v3.4.0-lcy.3（2026-07-12 同步）**：**全量同步 upstream v3.2.5 → v3.4.0**（cherry-pick 4 个提交），base 由 v3.2.4 推进到 v3.4.0；端点 28→43、层数 7→10、数据源 13→15。**核心修复 #31**（mootdx 分钟K线参数 `category`→`frequency`，fork 此前缺失致分钟数据静默退化为日线）；新增打板/ETF期权/舆情互动三层 + 备用源韧性层（3 官方备胎函数）+ §3.6/§3.7 静默错数据修复 + 财联社复活。**冲突处一律保留 fork 更严版本**（`download_pdf` 控制字符正则、`em_get` Retry 合并、`full_valuation` `_num`、`_to_float`、`q_type` guard 全部存活，已 grep 验证）。
>
> **v3.2.4-lcy.2（2026-06-25 同步）**：cherry-pick upstream v3.2.3（§2.1 东财行业研报 `eastmoney_industry_reports()`，端点 27→28）+ v3.2.4（`tdx_client()` 规避 mootdx 0.11.x BESTIP bug）；因 `tdx_client()` 已从代码层根治 #26，**放宽 mootdx 上界**（`<0.11` → `>=0.10.5`）。

- **P0**：`download_pdf` 路径穿越修复（#3）；新增 `requirements.txt` 锁依赖下界（`mootdx>=0.10.5` / `lxml` / `urllib3` 等）。mootdx 0.11.x 兼容性（#26）现由 upstream v3.2.4 的 `tdx_client()` 解决，故**不锁上界**。
- **P1**：`em_get` 连接级自动重试（urllib3 Retry）；腾讯字段停牌容错（`_to_float`）；`full_valuation` EPS 按列名解析（不再靠固定 iloc）；`eastmoney_reports` 暴露 `q_type=1`（行业研报）。
- **复审补**：requirements 补 `lxml`/`urllib3`；`full_valuation` 残留裸 float 修复；`eastmoney_reports` code guard；`download_pdf` 正则补控制字符。
- **有意未改**：iwencai 函数（核对源码 `_claw_headers()` 头齐全、无 bug）；异常处理（防御式 `print+默认值` 是 agent skill 的合理设计，保留）；单文件形态（upstream v3.3.1 已官方定调长期不拆分 #21/#22/#27，fork 跟随，不再列拆分待办）。

> 逐条证据见 `CHANGELOG.md`（`v3.2.4-lcy.2` 同步记录 + `v3.2.2-lcy.1` P0/P1 证据）。

## 配置（首次使用）

```bash
cd /Users/lcy/ai_workspace/ai_toolset/a-stock-data
pip install -r requirements.txt   # mootdx>=0.10.5, requests, pandas, lxml, urllib3, stockstats
```

- **iwencai 语义搜索**（可选）：需 `IWENCAI_API_KEY`。代码只读**环境变量**（`os.environ.get`，不读 `.env` 文件），所以二选一：
  - 推荐：`echo 'export IWENCAI_API_KEY="你的key"' >> ~/.zshrc`（全局，所有项目生效）
  - 或：写进目标项目的 `.claude/settings.json` 的 `env` 字段（仅该项目 CC 子进程生效）
  - ⚠️ **别放项目 `.env`**——代码不会加载它（iwencai 永远 401）；且容易被误提交泄露凭证。
  其余数据源全部免费无 key。
- **网络**：mootdx 走国内通达信 TCP 7709，**海外 IP 不可用**；其余 HTTP 接口海外可用。

## 研报拉取（本项目主要用途）—— 两条路

| 路 | 接口 | key | 调用 | 擅长 |
|---|---|---|---|---|
| 主力 | 东财 reportapi | 无 | `eastmoney_reports(q_type=1, industry="通用设备", begin="2026-03-17", end="2026-06-17")`；`q_type=0`=个股 | 板块整体（周报/月报，量大） |
| 精准 | iwencai 语义 | 需 | `iwencai_search("减速器 丝杠 灵巧手", channel="report")`；channel 还支持 announcement/news | 子环节专题精准命中 |

- 东财频率限制：并发 <10 / <200 次·分 / <300 次·5分 → 触发封禁。`em_get` 已内置 1s 串行节流 + 重试，**抄代码即自带防封**。`pageSize=100`，上千份研报 = 几十次分页。
- iwencai 须 8 个请求头（`Authorization: Bearer` + `Content-Type` + 6 个 `X-Claw-*`，其中 `X-Claw-Trace-Id` 必须 64 字符）—— `_claw_headers()` 已正确生成，**不要删/改这些头**，否则 `401 当前 Skill 版本过低`。

## 开发约定

- **所有改动先在本 fork**（origin = taicilang-lcy），不直接改 upstream。
- **上游同步**：`git fetch upstream` → 按需 **cherry-pick 单个端点修复**（不要直接 merge master——全内联 vs 拆分会冲突）。
- **版本号**走独立线 `-lcy.N`。
- **改完自检**：① 对 SKILL.md 所有 ` ```python ` 块跑 `ast` 语法校验；② 关键数据改动用真实公开 API 实测返回非空。

## 注意 / 已知坑

- `SKILL.md` 是 ~120KB 单文件——**这是 upstream 的有意产品决策**（v3.3.1 官方定调 #21/#22/#27：拷一个文件就能用、离线可携、长期不拆分）。lcy fork 跟随此形态，不再视为待拆技术债；省 token 靠 v3.3.1 收窄的 description（仅取数时加载）+ agent 按需局部读取（grep 定位章节）。
- iwencai key 是凭证，**勿提交 git**，走环境变量。
- 大陆住宅 IP 对东财有间歇风控（`HTTP 000`/空），非代码 bug，换网络/重试即可。
- 早期调研曾误判"iwencai 缺请求头"——那是 grep 截断窗口的错觉，源码实际头齐全。勿重复踩。
