---
title: C++ SDK 版本更新
author: Leonardo Nemo(test)
hidden: false
published_at: '2026-12-02T09:46:31.826Z'
type: added
---
## 1.5.2 (2026-12-01)

### New

- get_transactions（按标的/条件查询重载）末位新增 since_date / to_date（yyyyMMdd）日期过滤参数。start_time / end_time 已标记为废弃，后续版本将删除，请改用 since_date / to_date。

## 1.5.1 (2026-11-26)

### New

- 单个交易合约查询 `get_contract` 的原始 JSON 结果支持读取可选的 `orderCapabilities` 数组，每项包含 `orderType`、`timeInForce` 和 `tradingSessionType`，用于选择合约支持的下单参数组合。字段缺失、`null` 或空数组均保留原始返回状态。
- 综合/模拟账号可通过新增的字符串字段 `Order.trading_session_type` 传递交易时段，如 `PRE_RTH`、`RTH_POST`；`place_order` 和 `preview_order` 均支持，OCA 子订单也会传递各自设置的时段。空字符串不发送该参数，保留服务端默认行为。
- 订单响应中的 `tradingSessionType` 映射到 `Order.trading_session_type`；字段缺失或为 `null` 时，该成员保持空字符串。

## 1.5.0（2026-11-11）

### New

- 美股期权行情快照和期权链支持 GTH / CURB 延长时段行情，新增累计成交量、累计成交金额及 hourTrading 行情数据；期权分钟 K 线新增可选参数 with_hour_trading，用于控制是否包含延长时段数据。
- Protobuf 期权行情回调支持 GTH / CURB，通过现有字段返回当前时段的价格、成交量和成交金额，并通过 hourTradingTag 标识时段（GTH 为 PreMarket，CURB 为 AfterHours）；累计成交量和累计成交金额通过独立字段返回。
- 期权分钟K线请求可通过可选参数 with_hour_trading 包含 GTH/CURB 时段；不传时沿用服务端默认值。
- 新增新闻查询客户端 NewsClient：get_stock_news（单只股票新闻）和 get_market_news（市场要闻）。

## 1.3.0 (2026-07-24)

### New

- 新增按金额下单、多腿组合单、TWAP/VWAP 算法单、OCA 组合单及附加止盈止损单。
- 订单模型和下单、改单、预览接口新增组合单、算法单及附加订单字段支持。

### Fixed

- 修复 OCA 子订单缺少账号导致下单失败的问题。

### Changed

- 客户端复用 HTTP 连接池，并统一以 C++14 为最低构建基线。

## 1.2.4 (2026-06-24)

### New

- 新增冰山单支持，提供基础参数和完整参数两种订单构造方式，支持展示数量、最小展示数量、检查间隔、价格类型和生效时间窗口。

## 1.2.3 (2026-06-15)

### New

- 新增期权提前行权接口，支持行权检查、提交/取消行权、查询行权记录和可行权持仓。

### Fixed

- 修复 JSON 格式化、期权标识解析、请求签名和响应字段检查相关问题，提升请求稳定性。

### Changed

- 优化客户端线程安全和 Windows/CMake 构建兼容性。

## 1.2.2 (2026-05-07)

### New

- 订单推送消息补充订单信息更新时间和状态更新时间。

## 1.2.1 (2026-04-13)

### New

- 支持 PKCS#8 / PKCS#1 私钥格式，并改进配置文件路径识别。

## 1.2.0 (2025-03-05)

### New

- 扩展行情、交易、基金、期货、期权、财经和推送能力，补齐多项 OpenAPI 接口。