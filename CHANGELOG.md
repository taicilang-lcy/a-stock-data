# Changelog

## v3.4.0-lcy.4 — 2026-08-31（fork: taicilang-lcy/a-stock-data）

> **新增分钟K线层（行情层 §1.3 腾讯 mkline + §1.4 同花顺 1 分钟线），端点 43 → 45。** mootdx（国内 TCP，海外不可用）之外的免 key HTTP 分钟数据方案；512400（ETF）全量实测，对照 Tushare `fund_daily` 67 个交易日交叉验证（覆盖/单位/复权/精度）。

### 新增
- **§1.3 腾讯分钟K线 `tx_mkline_once()` / `tx_mkline_fetch_back()`**：`ifzq.gtimg.cn/appstock/app/kline/mkline?param={symbol},{m1..m60},{anchor},800`。单次硬上限 **800 根**（传 >800 反而只回 320）；翻页 = 第 3 参数传 **12 位锚点 `YYYYMMDDHHMM`**（返回该时刻之前的 800 根；带横杠/8 位日期无效返回空）。bar `[YYYYMMDDHHMM, open, close, high, low, vol(手), {}, 换手率×0.001%]`，无 amount，**不复权**；m1 全日 241 根、m5 全日 48 根。回溯深度（2026-08-31 实测）：m1 起 2026-07-31（≈1个月）/ m5 起 2026-03-10 / m15 起 2026-03-03 / m30、m60 起 2025-09-01（≈1年）。
- **§1.4 同花顺 1 分钟线 `ths_m1_year()`**：`d.10jqka.com.cn/v6/line/hs_{code}/60/{year}.js`（路径 `60` 实为 1 分钟线；`last.js` 仅 140 根，按年文件全量 ~13000 根），需 `Referer`。字段序 `open,high,low,close`（与腾讯相反），vol=份、amount=元；1 分钟保留期回到 2026-06-15（≈2.5 个月）。
- **端点路由速查 + Layer1 目录树 + 数据源优先级表 + 备用源速查表**（THS line 行修正：`60`=1分钟、`51/52`≈60分钟、`30` 已返回空）同步更新；原 §1.3 百度K线顺延为 §1.5。

### 精度结论（512400 对照 Tushare fund_daily）
- 腾讯分钟K为**快照合成**：open/close 日聚合与官方全等（67/67 天 0 偏差），但 **high/low 每月约 20 天比官方少 1~3 tick**（漏分钟内瞬时极值；实证 2026-06-15 09:31 官方 high=2.100、腾讯 m5 全天 2.069）。**触及型回测（网格/条件单/止损）会系统性低估触发率**——用 §1.4 或留 tick 容差。
- 同花顺 1 分钟为逐笔合成：**日聚合 OHLC 与官方 54/54 天全等（0 偏差）**，免 key 分钟源中精度最高。
- 单位：腾讯 vol=手；THS vol=份（=100×手）、amount=元；两源均不复权。
- **tick/分笔历史无免 key 源**：腾讯 `detail` 仅当日（~70 笔/页）、`minute/query` 仅当日（`date` 参数被忽略）；东财 push2his `klt=1` 仅当天（`beg/end` 被忽略）、`klt=5` 仅回到 2026-07-17；新浪 `scale=1` 仅 ~4 天（datalen≤1023）。
- 拉取函数底本：`ai_quant/docs/strategy_research/etf_grid/fetch_minute.py`（SKILL.md §1.3/§1.4 为其紧凑版）。

---

## v3.4.0-lcy.3 — 2026-07-12（fork: taicilang-lcy/a-stock-data）

> **全量同步 upstream v3.2.5 → v3.4.0**（base 由 v3.2.4 推进到 v3.4.0），逐个 cherry-pick 4 个 upstream 提交；**保留全部 lcy.1/lcy.2 的 P0/P1 修复**（合并冲突处一律取 fork 更严版本）。端点 28 → 43，数据源 13 → 15，层数 7 → 10。

### 同步（来自 upstream，cherry-pick）
- **v3.2.5（`8f72540`）— mootdx 分钟K线修复 #31（CRITICAL，fork 此前缺失）**：`client.bars()` 参数名 `category`→`frequency`（旧名被 `**kwargs` 静默吞掉，恒退化日线，分钟/周/月数据全失效且不报错）；按 mootdx 0.11.7 源码重写频率值表（旧表整段错误）；补「bars 返回不复权原始价」警示。
- **v3.3.0（`bcda405`）— 新增三层**：Layer 8 打板层（东财涨停/炸板/跌停/昨涨停四池 + 同花顺涨停揭秘 + 打板情绪速算）、Layer 9 ETF期权层（T型报价/希腊字母/IV，新浪源）、Layer 10 舆情互动层（互动易问答/同花顺热榜/东财人气榜/概念命中）。端点 28 → 40，层数 7 → 10。
- **v3.3.1（`8b11251`）— docs**：description 收窄触发范围（#29，仅「需要写代码取数」时加载，概念解释/观点讨论不再误触发）；README 官方定调单文件形态（#21/#22/#27，长期不拆分）。
- **v3.4.0（`9ed665c`）— 接口质量修复 + 备用源韧性层**：§5.2 财联社快讯复活（官方 v1 API + 本地签名 `md5(sha1(排序query))`，零 key）；新增「备用源速查 & 降级策略」+ 3 个官方备胎函数（`dragon_tiger_backup`/`fund_flow_backup`/`announcements_backup`，端点 40→43、数据源 13→15）；§3.6 解禁字段修复（东财改列名致 `type`/`shares` 恒空 → `FREE_SHARES_TYPE`/`FREE_SHARES` + 新增 `able_shares`）；§3.7 行业排名排序修复（clist 补 `fid=f3`）；§3.2 深股通标注（sgt 不可靠，权威北向指向 HKEX）；顶部「端点路由速查」总表 + FAQ 扩充。

### 冲突解决（保留 fork 定制）
- **description**：取 upstream v3.3.1 收窄版（窄触发）+ v3.4.0（43端点/备胎降级）正文，**保留 fork 的 `前置：mootdx/iwencai/requirements.txt` 尾注**。
- **`em_get` Retry（auto-merge 产生重复块，已合并）**：fork（lcy.1）与 upstream v3.2.5 各加了一段 `urllib3.Retry`，cherry-pick 自动合并成两段 → 合并为单段，取两边最优：保留 fork 的 `raise_on_status=False` + `allowed_methods=GET/POST`（部分东财端点用 POST）+ `read=2/connect=3` 粒度，采纳 upstream 的 `status_forcelist=(429,500,502,503,504)`（多 429/500）+ `backoff_factor=0.6`；403 不重试（风控信号）。
- **`download_pdf` 路径清洗（保留 fork 更严版）**：upstream v3.2.5 只做简单 `[:40]` 截断；**保留 fork 的 `_ILLEGAL=[\x00-\x1f\\/:*?"<>|]`（含控制字符/null字节）+ date `^\d{4}-\d{2}-\d{2}$` 校验**。
- **`full_valuation` EPS 按列名（保留 fork 版）**：fork 与 upstream v3.2.5 同修（按列名取「均值」/「机构」），保留 fork 版（含 `_num()` 处理 price/mcap/pe/pb 残留裸 float，停牌股不崩）。
- **版本号 / 依赖矩阵 / CHANGELOG 顶部 / CLAUDE.md / .gitignore**：均为 fork 定制，逐处保留；CHANGELOG 未逐版本抄 upstream 条目，改为本条统一记录。
- **未碰的 fork 独有项（无冲突，自动存活）**：腾讯 `_to_float` 停牌容错、`eastmoney_reports` 的 `q_type` 参数 + `raise ValueError` code guard、`requirements.txt`（`mootdx>=0.10.5` 无上界 + `lxml`/`urllib3`）。

### 测试
- SKILL.md 全部 python 代码块通过 `ast` 语法校验（4 次 cherry-pick 冲突解决 + em_get 去重后无回归）。
- 8 个 lcy 标记（`_ILLEGAL`+date 校验、`raise_on_status=False`、`_to_float`、`eps_col`/`_num`、`q_type` guard、`requirements.txt`、`CLAUDE.md`、`.gitignore`）逐一 grep 确认存活。
- 合入方式：`git cherry-pick 8f72540 bcda405 8b11251 9ed665c`（按 fork 约定，不直接 merge master）。

---

## v3.2.4-lcy.2 — 2026-06-25（fork: taicilang-lcy/a-stock-data）

> **同步 upstream v3.2.3 + v3.2.4**（base 由 v3.2.2 推进到 v3.2.4），保留全部 lcy.1 的 P0/P1 修复。

### 同步（来自 upstream）
- **v3.2.3 — §2.1 东财行业研报 `eastmoney_industry_reports()`**：研报层补上行业研报端点（与个股研报同端点 `reportapi/report/list`，仅 `qType=1`）；`industry_code="*"` 拉全行业、传东财行业码（如 `1238`=IT服务Ⅱ）精确过滤，PDF 复用 `download_pdf()`。端点数 27 → 28。
- **v3.2.4 — mootdx 0.11.x BESTIP 空串崩溃修复**：新增 `tdx_client()` helper（Prerequisites 章节），所有 4 处 mootdx 调用统一改走它；顺序探测 `_TDX_SERVERS`（TCP 握手）+ 三级 fallback（bestip 测速 → 裸 factory → 明确 RuntimeError），对 0.10 / 0.11 通用。

### 变更（fork 自身）
- **放宽 mootdx 上界（修正 lcy.1 对 #26 的处理）**：lcy.1 曾靠 `requirements.txt` 锁 `mootdx<0.11` 规避 0.11.x bug；现 upstream v3.2.4 的 `tdx_client()` 从代码层根治该 bug（对 0.10 / 0.11 均适用，且作者实测锁 `0.10.12` 在干净 Python 3.9 下 `import mootdx` 反崩），故**移除 `<0.11` 上界**：`requirements.txt` 改 `mootdx>=0.10.5`；SKILL.md 依赖表 / pip 示例 / frontmatter description 同步去掉上界标注。
- 版本号 `3.2.2-lcy.1` → `3.2.4-lcy.2`（base 推进 + fork 第二轮修订）。

### 测试
- SKILL.md 全部 python 代码块通过 `ast` 语法校验（cherry-pick 冲突解决后无回归）。
- `tdx_client()` / `eastmoney_industry_reports()` 为 upstream 实测过的代码，原样合入；本次未改其实现逻辑。

### 说明
- 合入方式：`git cherry-pick 3c5d8a8 e40d065`（按 fork 约定，不直接 merge master）；冲突仅在 SKILL.md 依赖表 + CHANGELOG 顶部，已逐处保留 fork 定制 + 采用 upstream 修法。

---

## v3.2.2-lcy.1 — 2026-06-17（fork: taicilang-lcy/a-stock-data）

> 基于 upstream v3.2.2，工程化 / 安全 / 健壮性修复。fork 独立版本线（`-lcy.N` 后缀），与 upstream 解耦，便于后续按需 cherry-pick upstream 的接口失效修复。

### 修复
- **[P0] `download_pdf` 路径穿越（对应 upstream #3）**：`org` / `date` 来自外部研报数据、原代码未清洗，拼进文件名可被构造 `../../` 逃逸 `target_dir`（如 `orgSName="../../../../etc/passwd"`）→ 统一 `re.sub(r'[\\/:*?"<>|]', "_", ...)` 过滤非法路径字符 + 截断，`date` 额外校验 `^\d{4}-\d{2}-\d{2}$`。已用 `resolve()` 包含校验验证 4 类攻击 case（经典穿越 / 绝对路径 / Windows 式 / 正常机构）落点均在 `target_dir` 内。
- **[P0] mootdx 版本锁（对应 upstream #26）**：新增仓库根 `requirements.txt`，锁 `mootdx>=0.10.5,<0.11`（0.11.x 重构 reader 子模块、与本项目调用方式不兼容）；安装命令改为 `pip install -r requirements.txt`；SKILL.md 依赖表 + frontmatter description 同步标注上界。
- **[P1] `em_get` 连接级自动重试**：东财 push2 / datacenter 偶发 `502/503/504` 或连接重置（#18 / #25 反映的住宅 IP 间歇风控），原 `em_get` 只做串行节流、不重试 → 在节流之外叠加 `urllib3 Retry(total=3, connect=3, read=2, backoff_factor=0.5, status_forcelist=(502,503,504))`，**不改变限流语义**、只对连接级/瞬态 HTTP 错误重试；urllib3 不可用时静默降级为不重试。
- **[P1] 腾讯行情字段停牌容错**：`float(vals[N]) if vals[N] else 0` 遇停牌占位符 `"-"` 时 `"-"` 为真值 → `float("-")` 抛 `ValueError` 崩溃 → 抽 `_to_float()` 安全转浮点（`TypeError/ValueError` 返回 0），18 个字段统一替换。
- **[P1] `full_valuation` EPS 解析按列名**：旧代码 `row.iloc[2]` / `iloc[1]` 靠固定列位置，同花顺 `worth.html` 表格列序一旦变化即静默取错列（可能取到「最小值」而非「均值」=一致预期EPS）→ 改为按列名定位「均值」列（一致预期 EPS）与含「机构」的列（预测机构数），robust 到列序增删；取不到列时优雅降级为 `None`。

### 增强
- **[P1] `eastmoney_reports` 暴露 `q_type` 参数**：默认 `q_type=0`（个股，向后兼容）；`q_type=1` 按「行业」拉整批行业研报（`code` 留空、`industry` 过滤，从源头不碰个股）——这正是作者视频提到但 skill 未封装的能力。同时暴露 `begin/end/industry` 参数便于按日期/行业过滤。实测 `q_type=1` + 近 3 个月可命中人形机器人产业链研报。

### 文档
- **frontmatter `description` 加前置约束**（无意外原则）：标注 `mootdx<0.11` + 国内 TCP 7709（海外不可用）、其余 HTTP 接口海外可用、iwencai 语义搜索需自配 `IWENCAI_API_KEY`。
- **依赖矩阵**：版本列补全上界/下界（`mootdx>=0.10.5,<0.11` / `requests>=2.25` / `pandas>=1.3` / `stockstats>=0.4`）+ pandas 3.0 `StringIO` 说明 + 网络环境前置说明。
- 新增 `requirements.txt`。

### 测试
- SKILL.md 全部 38 个 python 代码块通过 `ast` 语法校验（无回归）。
- `download_pdf` 路径穿越：4 类攻击 case 的 `resolve()` 落点均确认在 `target_dir` 内。
- `eastmoney_reports(q_type=1)` 实测返回行业研报；`eastmoney_reports("688017")` 默认 `q_type=0` 个股研报向后兼容正常。

### 说明（未做 / 有意保留）
- **iwencai 请求头**：核对 V3.2.2 master 源码，`_claw_headers()` 已正确包含全部 6 个 X-Claw 头（`X-Claw-Call-Type` / `X-Claw-Skill-Id` / `X-Claw-Skill-Version` / `X-Claw-Plugin-Id` / `X-Claw-Plugin-Version` / `X-Claw-Trace-Id`），`iwencai_search` 函数**无 bug、未改动**。（早前调研曾因 grep 截断窗口误判「缺两头」，已核对源码更正。）
- **异常处理（有意保留现状）**：各端点 `except Exception: print("[WARN]...") + 返回空/默认值` 的防御式设计**保留不改**——对 agent 执行的 skill，瞬态网络错误不应 `raise` 崩溃整个分析流程；返回空列表已是明确的「无数据」信号，WARN 也会打到 stdout 供 agent 感知。强行转 raise 会降可靠性。
- **渐进式披露拆分（评审 P0-4）未做**：82KB SKILL.md → `scripts/` + `references/` 的拆分是多日架构重构，upstream 作者已明确拒绝（#1 / #21 / #22）；作为 fork 后续独立 phase 评估，不在本次提交内。

### 复审修复（子 agent critical review 后补）
- **[blocker] requirements.txt 补 `lxml>=4.6`**：`pd.read_html`（§2.2 `ths_eps_forecast`）的 HTML 解析后端，pandas 核心包不含，干净安装必需；否则首次调用即 `ImportError`。
- **requirements.txt 补 `urllib3>=1.26`**：`em_get` 重试用的 `Retry(allowed_methods=...)` 字段 1.26 才引入，锁下界保证重试对所有环境生效（旧版静默降级为不重试，不崩但 P1 修复失效）。
- **`full_valuation` 残留裸 `float(vals[N])`**：行 price/mcap/pe_ttm/pb 4 处仍是 `float(vals[3])` 等旧模式（与腾讯停牌 `'-'` 同 bug），停牌股调用会崩 → 抽局部 `_num()` 安全转换。
- **`eastmoney_reports` 加 code guard**：`q_type==0 and not code` 时 `raise ValueError`，防无参调用被东财当成拉全市场（数百页 + 限流极慢）。
- **`download_pdf` 正则补控制字符**：`[\x00-\x1f\\/:*?"<>|]`，纵深防御 null 字节/换行/RTL override 等（不致穿越，但避免诡异文件名 / `embedded null byte` 写入错误）。
- **description 精简**至 356 字符（原 408），去掉与 Prerequisites/依赖矩阵重复的前置段冗余。

---

## v3.2.4 — 2026-06-20

### 修复（mootdx 0.11.x 兼容 · #26 / PR #7）
- **mootdx 0.11.x 全新安装 BESTIP 空串崩溃**：干净环境下 `Quotes.factory(market='std')` 裸调用会抛 `ValueError: not enough values to unpack (expected 2, got 0)`。根因：`~/.mootdx/config.json` 的 `BESTIP.HQ` 初始为空字符串 `""`（非缺失键），mootdx 内部 `dict.get(key, default)` 取不到 default，拆包失败。**老用户（config 曾填充过 IP）不触发，故此前多次实测漏掉。**
- **解法：新增 `tdx_client()` helper（Prerequisites 章节），所有 4 处 mootdx 调用统一改走它。** 顺序探测内置可用服务器列表 `_TDX_SERVERS`（TCP 握手），用第一个可达的显式 `server=(ip,port)` 绕过 BESTIP；三级 fallback（bestip 测速 → 裸 factory → 明确 RuntimeError）保证 IP 列表老化/换网/老用户场景都能工作。
- **明确不锁版本**：锁 `mootdx==0.10.12` 在部分环境（干净 Python 3.9）下 `import mootdx` 因 numpy/pandas 二进制不兼容直接崩，比 0.11.x 更糟。helper 对 0.10 / 0.11 通用，故依赖仍保持 `mootdx>=0.10`。

### 测试
- helper 探测逻辑实测（2026-06-20，本机网络）：`_TDX_SERVERS` 10/10 TCP 可达；语法 `py_compile` 通过。
- 早前隔离实测（临时 venv，mootdx 0.11.7）：强制 `BESTIP.HQ=""` 稳定复现 ValueError；改用 `server=(ip,port)` 显式传参后 `bars()` 正常取回 5 根。

### 说明
- 端点数（28）、数据源数不变；纯兼容性补丁。致谢 PR #7（@ericheroster）提供 helper 思路，本版在其基础上加了三级 fallback 防 IP 老化。

## v3.2.3 — 2026-06-20

### 新增（端点）
- **§2.1 东财行业研报 `eastmoney_industry_reports()`**：研报层补上行业研报端点（此前只有个股研报）。与个股研报**同一端点** `reportapi.eastmoney.com/report/list`，仅 `qType` 不同（`0`=个股 / `1`=行业）。`industry_code="*"` 拉全行业（实测约 47928 篇 / 4793 页），传东财行业码（如 `1238`=IT服务Ⅱ，实测 1863 篇）精确过滤；返回 record 复用 §2.1 的 `download_pdf()` 下载 PDF（模板通用），走 `em_get` 限流。新增字段说明：`industryName`/`industryCode`/`emRatingName`/`reportType`/`attachPages`/`attachSize`。
- 同步架构树研报层一行：「东财 reportapi → 个股研报 + 行业研报 + PDF下载 + 评级 + 三年EPS」。

### 测试
- 实测（2026-06-20，真实公开 API，零 key）：全行业 `qType=1` 返回 `hits=47928`、`TotalPage=4793`，字段含 `industryName`/`industryCode`；按行业码 `1238` 过滤 `hits=1863`；首篇 PDF（`AP202606181823678972`）`H3_{infoCode}_1.pdf` 模板下载成功（2512829 bytes，`%PDF` 头）。
- 行业码表端点（`bxpa` 等）实测 404 不存在 → 文档注明用 `industry_code="*"` 拉取后从结果反查行业码，无独立码表。

### 变更
- 端点数 27 → 28（新增东财行业研报）；数据源数不变（仍走东财 reportapi）。

## v3.2.2 — 2026-06-03

### 修复（失效接口替换 + 隐藏 Bug）
- **§3.3 概念板块归属（#18）**：百度 PAE `getrelatedblock` 接口失效（实测返回 `ResultCode 10003` + 空数组）→ 替换为东财 `slist`（`spt=3`）个股所属板块接口 `eastmoney_concept_blocks()`，**一次请求**拿全行业/概念/地域混合板块列表（板块名 + BK码 + 涨跌幅 + 龙头股），零鉴权、走 `em_get` 限流。函数名 `baidu_concept_blocks` → `eastmoney_concept_blocks`。
- **§7.1 巨潮公告 orgId 硬编码（#19）**：旧代码用 `gssx0{code}` 规则硬编码 orgId，但巨潮 orgId 并非统一格式（601318→`9900002221`、601398→`jjxt0000019`、688017→`9900041602`），导致大量股票（尤其 601xxx 段）`totalAnnouncement=0` 查不到公告 → 新增 `_cninfo_orgid()`，动态查官方映射表 `szse_stock.json`（模块级缓存，6198 只股），硬编码规则降为 fallback。
- **综合用法示例隐藏崩溃**：示例第 6 步仍调用 v3.1 已删除的 `baidu_fund_flow_history()`（`recent['mainIn']`）→ 改为 `eastmoney_fund_flow_minute()`；第 5 步 `baidu_concept_blocks` → `eastmoney_concept_blocks`。

### 文档（诚实标注，非代码 Bug）
- **§4.5 120日资金流 / §5.1 个股新闻**：实测代码本身正常（多网络/时段返回完整数据），但**部分大陆住宅 IP** 会被东财 push2/search-api 连接级间歇风控（表现 `HTTP 000` 或只返回 `passportWeb`）→ 两节各加 ⚠️ 说明：隔几分钟重试 / 换网络 / 调大 `EM_MIN_INTERVAL`。这是 IP 级风控，非代码问题（#18 报告者环境复现，作者多环境实测正常）。

### 测试
- 新代码原样 exec smoke test（含 `em_get` 助手）实测：`eastmoney_concept_blocks` 茅台 27 / 五粮液 28 / 绿的谐波 21 个板块均非空、分类正确；`cninfo_announcements` 平安 601318（2454条）/ 工行 601398（2483条）原失效股恢复，茅台 600519 老规则 fallback 兼容。
- §1.3 百度 K线（同 PAE 主机）实测仍正常（`ResultCode 0`，2001 根），百度作为数据源保留。

### 说明
- 端点数（27）、数据源数不变（百度因 K线 保留，东财 slist 已在册）；本次为失效接口替换 + orgId 动态化 + 示例修复。

## v3.2.1 — 2026-05-30

### 修复（预先存在的解析 Bug，非 v3.2 引入）
- **§5.1 东财个股新闻 `eastmoney_stock_news`**：东财实际返回里 `result.cmsArticleWebOld` **直接就是文章列表**（非 `{list:[...]}` 嵌套），旧写法 `.get("cmsArticleWebOld", {}).get("list", [])` 对 list 调用 `.get` 触发 `AttributeError` / 返回空 → 改为遍历 `d.get("result", {}).get("cmsArticleWebOld", []) or []`。
- **§6.4 新浪财报三表 `sina_financial_report`**：新浪实际结构是 `result.data.report_list`（按报告期如 `'20260331'` 为键的 dict，每期对象的 `data` 字段才是行项列表 `[{item_title, item_value, item_tongbi}]`），旧写法取 `result.data.{report_type}` **永久返回空** → 改为遍历 `report_list` 期次（倒序），每期从 `data` 按 `item_title` 提取，返回「按报告期记录列表」（`{"报告期": ..., "<科目>": <值>, "<科目>_同比": <同比>}`）。新增 `num` 参数（默认 8 期）。

### 测试
- 两函数用真实公开 API（茅台 600519，零 key）实测：个股新闻返回 20 条、字段（date/title/content/mediaName/url）齐全；财报三表 lrb/fzb/llb 各返回 8 期、净利润+同比可取。
- 验证方式：exec SKILL.md 代码块本身（含 `em_get` 助手）直连真实 API 断言非空。

### 说明
- 端点数（27）、数据源数不变；修复来自姊妹项目 astock-peg 移植时实测发现并验证的正确修法。

## v3.2 — 2026-05-30

### 新增（数据源优先级 + 东财防封）
- **数据源优先级原则**：新增「数据源优先级 & 东财防封」章节，明确「能用通达信(mootdx)/腾讯（不封 IP）就别用东财，东财仅用于其独有数据」
- **统一节流入口 `em_get()`**：所有东财端点（datacenter / push2 / push2his / reportapi / search-api / np-weblist 共 9 处调用）改用 `em_get()`，内置：
  - 串行限流（`EM_MIN_INTERVAL=1.0s` 最小间隔 + 0.1~0.5s 随机抖动）
  - 复用 `EM_SESSION`（Keep-Alive）+ 默认 UA
  - 批量任务调大 `EM_MIN_INTERVAL` 即进一步降速
- **东财风控阈值文档化**：列出触发封禁的实测阈值（每秒>5 / 并发≥10 / 1分≥200 / 5分≥300）与 5 条防封铁律

### 修复（失效接口）
- **财联社快讯下线（#14）**：`cls.cn/nodeapi/telegraphList` 等旧接口全面 404（网站迁 Next.js + 新 API 需签名）→ §5.2 标注弃用，全市场快讯改用 §5.3 东财全球资讯（np-weblist）

### 变更
- 端点数 28 → 27（财联社快讯下线）
- README 数据源优先级表重排：mootdx/腾讯置顶（标注「不封 IP」），东财降至末位（标注「中—有风控会封 IP」）
- 用真实东财 API（datacenter 股东户数 + np-weblist 全球资讯）实测 `em_get` 功能与限流间隔（间隔 ≥1s 通过）

## v3.1 — 2026-05-19

### 修复（失效接口替换）
- **百度 PAE 资金流** `fundflow` + `fundsortlist` 已下线（返回 null）→ 替换为东财 push2 分钟级资金流 `eastmoney_fund_flow_minute()`
- **大宗交易** `RPT_DATA_OCCURTRADE` 报表配置已下线 → 替换为 `RPT_DATA_BLOCKTRADE`（字段兼容）
- **龙虎榜机构买卖** `RPT_ORGANIZATION_BUSSINESS` 报表配置已下线 → 改用 BUY/SELL 席位明细筛选 `OPERATEDEPT_CODE="0"`
- **东财全球资讯** 新增必填参数 `req_trace`（UUID），否则返回 403
- **巨潮公告** `stock` 参数格式变更：旧 `"{code},{plate}"` → 新 `"{code},{orgId}"`（如 `600519,gssh0600519`），`column` 改为空字符串

### 优化
- 信号层资金流数据源从百度切换到东财 push2，与 Layer 4 资金面统一为东财体系
- 数据源优先级表更新：百度股市通降级为概念板块+K线，资金流功能归入东财 push2

### 测试
- 28 端点全量实测（2026-05-19），所有端点均通过贵州茅台 600519 验证
- push2 系列 5 个端点在阿里云服务器直连验证通过（本地 Clash 代理可能干扰）

---

## v3.0 — 2026-05-17

### Breaking Changes
- **彻底移除 akshare 依赖**：所有 13 个 akshare 调用替换为直连 HTTP API（东财/新浪/同花顺/财联社源头接口）
- `pip install` 不再需要 `akshare`，依赖缩减为 `mootdx requests pandas stockstats`
- 行业板块数据源从同花顺（401 反爬）切换至东财 push2（`m:90+t:2`，零鉴权）

### 新增（资金面/筹码层 — Layer 4）
- **融资融券明细** `margin_trading()` — 日级融资余额/买入/偿还 + 融券余额/卖出/偿还
- **大宗交易** `block_trade()` — 成交价/量 + 买卖方营业部 + 溢价率
- **股东户数变化** `holder_num_change()` — 季度股东数 + 环比变化 + 户均持股
- **分红送转历史** `dividend_history()` — 每股派息/送股/转增 + 进度状态
- **个股资金流120日** `stock_fund_flow_120d()` — 主力/大单/中单/小单日级净流入

### 新增（行情层）
- **百度K线（带MA5/10/20）** `baidu_kline()` — 返回时直接含均价，无需自行计算
- **指数/ETF 实时行情** — 腾讯 API 扩展支持指数代码和 ETF 代码

### 优化
- 架构从六层升级为**七层**，端点从 20 个增至 **28 个**
- 数据源从 8 个增至 **13 个**（东财 datacenter/push2his/search-api/np-weblist + 新浪 + 财联社 独立计数）
- 新增 `eastmoney_datacenter()` 统一 helper — 龙虎榜/解禁/融资融券/大宗/股东/分红共用
- FAQ 新增 5 条常见问题（akshare 移除原因、行业板块切换、海外部署等）

### 测试
- 28 端点全量实测（2026-05-17），覆盖主板/中小板/科创板/ST
- 所有新增 Tier 1 端点均通过贵州茅台 600519 验证

---

## v2.1 — 2026-05-12

### 新增
- **龙虎榜席位**：`get_dragon_tiger_board` — 上榜记录 + 买卖席位 TOP5 + 机构动向（akshare 三函数聚合）
- **限售解禁日历**：`get_lockup_expiry` — 历史解禁记录 + 未来 90 天待解禁事件
- **行业横向对比**：`get_industry_comparison` — 同花顺 90 行业涨跌幅排名 + 成交额 + 净流入 + 领涨股
- **百度股市通概念板块**：`get_concept_blocks` — 行业/概念/地域三维板块归属 + 当日涨跌幅
- **百度股市通资金流向**：`get_fund_flow` — 主力/散户/超大单/大单分钟级流向 + 20 日历史
- 架构端点从 15 个增至 **20 个**，数据源从 7 个增至 **8 个**

### 优化
- **北向资金自缓存**：eastmoney 全系北向数据 2024-08 起断供，改为本地 CSV 自缓存模式（每次调用自动积累）
- **F10 股东研究截断**：【4.股东变化】只保留最新一期，19969→5906 chars（**-70% token 消耗**）
- **百度 PAE ResultCode 修复**：返回类型 int/string 不稳定，统一 `str()` 比较

### 测试
- 17 接口全量实测，覆盖主板/中小板/科创板/ST 四类股票
- 50 OK / 1 预期 WARN（ST 无机构覆盖）/ 0 FAIL

---

## v2.0 — 2026-05-11

首次开源发布。

### 新增
- **信号层**：同花顺热点（当日强势股 + 题材归因 reason tags）
- **信号层**：同花顺北向资金（hsgtApi 实时分钟 + 历史日级）
- 架构从五层升级为**六层**，端点从 13 个增至 **15 个**

### 包含
- 行情层：mootdx K 线 + 盘口 + 逐笔 / 腾讯财经 PE·PB·市值
- 研报层：东财 reportapi + PDF / akshare 一致预期 / iwencai NL 搜索
- 新闻层：个股新闻 / 财联社快讯 / 全球资讯
- 基础数据：季报 37 字段 / F10 九大类 / 个股基本面
- 公告层：巨潮全量公告 / F10 最新提示
- 4 套调研流程：单票估值 / 批量对比 / 主题研报 / 新标的调研
- 估值框架：前向 PE / PE 消化 / PEG / 30x 锚点

---

## v1.0 — 2026-04

内部版本（未开源）。

- 五层架构 · 13 端点
- 行情 / 研报 / 新闻 / 基础数据 / 公告
