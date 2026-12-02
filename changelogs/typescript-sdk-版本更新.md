---
title: TypeScript SDK 版本更新
author: Leonardo Nemo(test)
hidden: false
published_at: '2026-12-02T09:40:29.744Z'
type: added
---
## 0.5.10 (2026-12-01)

### New

- OrderTransactionsRequest 新增 sinceDate / toDate（yyyyMMdd）日期过滤。startDate / endDate 已标记为废弃，后续版本将删除，请改用 sinceDate / toDate。

## 0.5.9 (2026-11-26)

### New

- 合约查询新增订单能力信息，可查看支持的订单类型、订单有效期和交易时段组合。
- 新增 `getContractV3`，支持查询单个交易合约及期权订单能力。
- `OrderRequest.tradingSessionType` 支持综合/模拟账号交易时段字符串参数，下单及 preview 可传 `PRE_RTH`、`RTH_POST`；未设置时不发送该字段。

## 0.5.8 (2026-11-11)

### New

- 美股期权行情快照和期权链支持 GTH / CURB 延长时段行情，新增累计成交量、累计成交金额及 hourTrading 行情数据；期权分钟 K 线新增可选参数 with_hour_trading，用于控制是否包含延长时段数据。
- Protobuf 期权行情回调支持 GTH / CURB，通过现有字段返回当前时段的价格、成交量和成交金额，并通过 hourTradingTag 标识时段（GTH 为 PreMarket，CURB 为 AfterHours）；累计成交量和累计成交金额通过独立字段返回。
- 新增新闻查询客户端 NewsClient，提供 getStockNews（个股新闻）与 getMarketNews（市场要闻）。

## 0.5.4 (2026-07-24)

### New

- 客户端新增 token 查询、刷新和自动刷新方法。
- 新增按金额下单、多腿组合单、OCA 组合单和跟踪止损单等订单工具，并扩展组合订单字段。

### Fixed

- token 文件现在从配置文件所在目录自动加载，不再依赖当前工作目录。

## 0.4.6 (2026-06-24)

### New

- 新增冰山单支持，提供基础参数和完整参数两种订单构造方式，并补充冰山单价格类型枚举。

## 0.4.5 (2026-06-09)

### Fixed

- 修复包入口导出不完整导致无法直接导入客户端、模型和枚举的问题。
- 修复 ESM 构建缺少 `.js` 扩展导致 Node.js ESM 项目导入失败的问题。

## 0.4.4 (2026-06-09)

### New

- 新增期权提前行权接口，支持行权检查、提交/取消行权、查询行权记录和可行权持仓。

## 0.4.3 (2026-05-25)

### New

- 新增 token 自动刷新能力，支持自定义 token 读取/写入、环境变量 token 文件路径和手动刷新控制。

### Fixed

- 修复交易记录字段类型、请求时间戳、嵌套字段 snake_case 转换、域名查询和 token 加载优先级等问题。

## 0.4.0 (2026-05-08)

### New

- 补齐交易、行情、基金、期货、期权、财经、推送等主要 OpenAPI 能力，达到与主流 SDK 的功能覆盖对齐。

### Breaking

- 多个交易和行情方法改为 request object 参数，`OrderStatus` 枚举对齐 Java SDK。