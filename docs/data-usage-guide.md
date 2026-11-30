# v3 DuckDB 使用指南

计算来源表沿用 Tushare 接口名，计算结果表使用 `calc_` 前缀。所有表位于同一个 DuckDB 文件；表结构由 `docs/schema-design.md` 和 Rust schema 初始化代码共同定义。

## 通过网络查询

先设置 `QUACK_AUTH_TOKEN`，在缓存所在机器启动 `stock-cache serve`，默认提供 `127.0.0.1:9494` 的 Quack 入口。远程访问使用 `stock-cache serve --bind 0.0.0.0:9494`。所有地址均要求非空 token。数据库默认 `runtime/stock-cache.duckdb`，支持 `--database` 和 `DUCKDB_PATH`。

支持 Quack 的 DuckDB 客户端可以直接挂载查询：

```sql
ATTACH 'quack:server-host:9494' AS market
  (TOKEN 'your-token', SSL_FINGERPRINT 'fingerprint-from-startup-json');
SELECT source_dataset, max(trade_date), count(*)
FROM market.main.calc_daily_indicators
GROUP BY source_dataset;
DETACH market;
```

网络监听默认使用 HTTPS，`ssl_fingerprint` 从本次服务启动 JSON 获取；连接默认本机 HTTP 入口时省略 `SSL_FINGERPRINT`，仍需提供 token。服务端加 `--http` 可启用 HTTP，客户端的 ATTACH 选项需加 `DISABLE_SSL true` 并省略指纹；token 和查询数据会明文传输。监听 `0.0.0.0` 时，客户端将示例中的 `server-host` 替换为服务端实际可达主机名或 IP。挂载后也可先执行 `USE market`，直接使用本文后续 SQL 中的表名。目标数据库以只读方式挂载，Quack 传输查询结果；服务运行时本地写入会因文件锁失败，更新缓存前先用 Ctrl-C/SIGTERM 停止服务，写入完成后重新启动。

## 表选择

| 用途 | 表 |
| --- | --- |
| Tushare 原始缓存 | `stock_basic`, `stock_stk_factor_pro`, `stock_moneyflow`, `index_idx_factor_pro`, `index_weight`, `index_ths`, `index_ths_daily`, `index_ths_member`, `index_sw_classify`, `index_sw_member`, `index_limit_cpt_list`, `stock_limit_list_ths` |
| 已完成周/月 OHLC | `calc_period_bars` |
| 已完成周期递推状态 | `calc_indicator_state` |
| 每个交易日的日/周/月 MACD 与周/月 KDJ as-of | `calc_daily_indicators` |
| 每日 CZSC 快照 | `calc_daily_czsc_structure` |
| 每日 rolling 因子 | `calc_daily_rolling_factors` |
| 每日左峰结构 | `calc_daily_left_peak` |
| 申万 2021 二级行业资金流 | `calc_daily_industry_moneyflow` |

计算结果按 `source_dataset`, `ts_code`, 日期和 `calc_version` 隔离。查询计算表时始终带上来源和版本条件。

`index_weight` 按月保存配置中 9 个市场指数的成分权重，键为 `index_code, trade_date, con_code`。例如：

```sql
select con_code, weight
from index_weight
where index_code = '000300.SH'
  and trade_date = (select max(trade_date) from index_weight where index_code = '000300.SH')
order by weight desc;
```

`calc_daily_industry_moneyflow` 是本地派生表，不对应 Tushare 接口。它把 `stock_moneyflow` 按 `index_sw_member` 的时点成分聚合到申万 2021 二级行业（`industry_code` 形如 `801016.SI`），版本为 `sw2021-l2-v1`。行业净额之和等于当天所有被映射股票的净额之和；未被申万成分覆盖的股票不进入合计。需要行业指数行情时，用 `industry_code` 连接 `index_idx_factor_pro.ts_code`。

当前默认版本为 `v3-macd-kdj-czsc-1`；版本表示完整计算契约，包含价格口径、参数和结构规则。

## EOD 查询示例

```sql
select
  source_dataset,
  ts_code,
  trade_date,
  daily_macd_dif_asof,
  daily_macd_dea_asof,
  daily_macd_hist_x2_asof,
  weekly_macd_dif_asof,
  weekly_macd_dea_asof,
  weekly_kdj_k_asof,
  weekly_kdj_d_asof,
  weekly_kdj_j_asof,
  monthly_macd_dif_asof,
  monthly_macd_dea_asof,
  monthly_kdj_j_asof
from calc_daily_indicators
where source_dataset = 'stock_stk_factor_pro'
  and ts_code = '000001.SZ'
  and trade_date = date '2026-11-13'
  and calc_version = 'v3-macd-kdj-czsc-1';
```

`*_macd_hist_x2_asof` 是 `2 * (dif - dea)`。KDJ 使用完整窗口和固定 `1/3` 平滑，窗口不足时为 `NULL`。

## 周/月状态与盘中推演

`calc_indicator_state` 只保存已完成周期。周/月未完成周期的 as-of 值写入 `calc_daily_indicators`，不会推进完成状态。读取最近完成状态：

```sql
select *
from calc_indicator_state
where source_dataset = 'stock_stk_factor_pro'
  and ts_code = '000001.SZ'
  and period_type in ('weekly', 'monthly')
  and period_end_date < date '2026-11-13'
  and calc_version = 'v3-macd-kdj-czsc-1'
order by period_type, period_end_date desc;
```

盘中只能从最近完成状态用当前价格推演一次，不能把前一天的未完成周/月 as-of 再次递推。EMA 参数为 `alpha12=2/13`、`alpha26=2/27`、`alpha9=2/10`：

```sql
with state as (
  select *
  from calc_indicator_state
  where source_dataset = 'stock_stk_factor_pro'
    and ts_code = '000001.SZ'
    and period_type = 'weekly'
    and period_end_date < date '2026-11-13'
    and calc_version = 'v3-macd-kdj-czsc-1'
  order by period_end_date desc
  limit 1
), live as (select 10.23::double as price), ema as (
  select
    macd_ema12 * (11.0 / 13.0) + price * (2.0 / 13.0) as ema12_live,
    macd_ema26 * (25.0 / 27.0) + price * (2.0 / 27.0) as ema26_live,
    macd_dea as dea_prev
  from state cross join live
), macd as (
  select *, ema12_live - ema26_live as dif_live from ema
)
select
  ema12_live,
  ema26_live,
  dif_live,
  dea_prev * 0.8 + dif_live * 0.2 as dea_live,
  2.0 * (dif_live - (dea_prev * 0.8 + dif_live * 0.2)) as hist_x2_live
from macd;
```

## CZSC、rolling 与缺失值

`calc_daily_czsc_structure` 为每个存在源日线的 `(source_dataset, ts_code, trade_date)` 保留 point-in-time 行。`*_source_bar_valid=false` 表示当天 OHLC 无效；其余结构字段沿用此前有效状态。rolling 窗口不足、KDJ 样本不足、分母为零和无法定位左峰时使用 `NULL`，不要直接当成零。

## 覆盖检查

```sql
select source_dataset, min(trade_date), max(trade_date), count(*)
from calc_daily_indicators
group by source_dataset;

select source_dataset, period_type, min(period_end_date), max(period_end_date), count(*)
from calc_indicator_state
group by source_dataset, period_type;
```

DuckDB CLI 的 `status` 命令会输出来源表和计算表的行数；因子回补使用 `stock-cache write --mode full --start-date YYYY-MM-DD --end-date YYYY-MM-DD`，由工具自动补齐预热历史。长时间回补中断后，重跑时加上 `--skip-covered`（别名 `--resume`）即可跳过已写入 `cache_fetch_coverage` 的请求，避免重复拉取已完成日期。擦除日期数据使用 `erase --start-date ... --end-date ...`；按交易日相对窗口擦除可用 `erase --lookback-trading-days N`（截止今天，取 `cache_trade_calendar` 中最近 N 个交易日，与显式日期参数互斥）。
