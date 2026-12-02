---
title: C# SDK 版本更新
author: Leonardo Nemo(test)
hidden: false
published_at: '2026-12-02T09:45:57.466Z'
type: added
---
## 1.2.11 (2026-12-01)

### New

- OrderTransactionsModel 新增 SinceDate / ToDate（yyyyMMdd）日期过滤。StartDate / EndDate 已标记为 \[Obsolete]，后续版本将删除，请改用 SinceDate / ToDate。

## 1.2.10 (2026-11-26)

### New

- 合约查询新增订单能力信息，可查看支持的订单类型、订单有效期和交易时段组合。
- `TradingSessionType` 新增 `PRE_RTH`、`RTH_POST`；综合/模拟账号下单及 preview 可使用 `PlaceOrderModel.OrderTradingSessionType` 或 `SetTradingSessionType(...)`，保留旧 `TradeSession` 属性用法与序列化行为。

## 1.2.9 (2026-11-12)

### New

- 美股期权行情快照和期权链支持 GTH / CURB 延长时段行情，新增累计成交量、累计成交金额及 hourTrading 行情数据；期权分钟 K 线新增可选参数 with_hour_trading，用于控制是否包含延长时段数据。
- Protobuf 期权行情回调支持 GTH / CURB，通过现有字段返回当前时段的价格、成交量和成交金额，并通过 hourTradingTag 标识时段（GTH 为 PreMarket，CURB 为 AfterHours）；累计成交量和累计成交金额通过独立字段返回。
- 新增个股新闻列表接口 `news_stock_list`：`NewsStockListRequest.newRequest(String symbol, Language lang, Integer pageCount, Integer pageSize)` 查询指定股票（单只代码）的资讯列表；`page_count` / `page_size` 可选（传 `null` = 服务端默认 1 / 20，`page_count` >= 1，`page_size` 1-50）
- 新增市场要闻列表接口 `news_highlight_list`：`NewsHighlightListRequest.newRequest(Language lang, String lastId)` 查询市场要闻，无必填参数；翻页只走 `lastId` 游标（取上一页最后一条的 `id`，传 `null` 从最新开始）

## 1.2.3 (2026-07-23)

### New

- 新增股票代码变更、退市和新股上市三类企业行为及对应响应模型。

## 1.2.2 (2026-06-24)

### New

- 新增冰山单支持，提供基础参数和完整参数两种订单构造方式，支持展示数量、最小展示数量、检查间隔、价格类型和生效时间窗口。

## 1.2.1 (2026-06-08)

### New

- 新增期权提前行权接口，支持行权检查、提交/取消行权、查询行权记录和可行权持仓。

## 1.2.0 (2026-06-08)

### Changed

- 更新包名为 `TigerBrokers.OpenAPI`，并清理重复常量。