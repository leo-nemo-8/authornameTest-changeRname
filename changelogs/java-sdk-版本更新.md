---
title: Java SDK 版本更新
author: Leonardo Nemo(test)
hidden: false
metadata:
  description: Tiger OpenAPI Java SDK 版本更新记录
published_at: '2026-12-02T09:36:45.771Z'
type: added
---
## 2.7.6 (2026-12-01)

### New

- 成交记录查询（order_transactions）新增类型化请求类 OrderTransactionsRequest，支持 sinceDate / toDate（yyyyMMdd）日期过滤，响应直接解析为强类型对象。startDate / endDate（毫秒时间戳）已标记为废弃，后续版本将删除，请改用 sinceDate / toDate。既有调用不受影响。

## 2.7.5 (2026-11-26)

### New

- 综合和模拟账号下单、订单预览新增交易时段 `TradingSessionType.PRE_RTH`（盘前/盘中）和 `TradingSessionType.RTH_POST`（盘中/盘后）。

## 2.7.4 (2026-11-18)

### New

- 合约查询新增订单能力信息，可查看支持的订单类型、订单有效期和交易时段组合。

## 2.7.3 (2026-11-12)

### New

- 美股期权行情快照和期权链支持 GTH / CURB 延长时段行情，新增累计成交量、累计成交金额及 hourTrading 行情数据；期权分钟 K 线新增可选参数 with_hour_trading，用于控制是否包含延长时段数据。
- Protobuf 期权行情回调支持 GTH / CURB，通过现有字段返回当前时段的价格、成交量和成交金额，并通过 hourTradingTag 标识时段（GTH 为 PreMarket，CURB 为 AfterHours）；累计成交量和累计成交金额通过独立字段返回。

## 2.7.2 (2026-11-02)

### New

- 新增个股新闻列表接口 `news_stock_list`：`NewsStockListRequest.newRequest(String symbol, Language lang, Integer pageCount, Integer pageSize)` 查询指定股票（单只代码）的资讯列表；`page_count` / `page_size` 可选（传 `null` = 服务端默认 1 / 20，`page_count` >= 1，`page_size` 1-50）
- 新增市场要闻列表接口 `news_highlight_list`：`NewsHighlightListRequest.newRequest(Language lang, String lastId)` 查询市场要闻，无必填参数；翻页只走 `lastId` 游标（取上一页最后一条的 `id`，传 `null` 从最新开始）

### 兼容性

- 纯新增接口，不影响既有方法

## 2.7.1 (2026-09-23)

### New

- 资产查询新增 `AssetQuoteType` 参数（`ETH` / `RTH` / `OVERNIGHT`），可按夜盘口径估值：`PrimeAssetRequest.buildPrimeAssetRequest(...)` 与 `AggregateAssetRequest.buildAggregateAssetRequest(...)` 各新增带该参数的重载，`PrimeAssetModel` / `AggregateAssetModel` 新增对应字段
- 推送订阅新增资产行情口径：`SubscribeAsyncApi.subscribe(String account, Subject subject, AssetQuoteType assetQuoteType)`，仅对 `Subject.Asset` / `Subject.Position` 生效

### 兼容性

- 原有方法签名不变，不传 `AssetQuoteType`（或传 `null`）时行为与此前完全一致
- 订阅侧的口径参数只随 protobuf 协议上线；使用 `ApiComposeCallback4Stomp`（STOMP 协议）时该参数会被忽略并打印 warn 日志

## 2.7.0 (2026-09-17)

### New

- 新增 OAuth2 授权方式，可替代 tigerId + 私钥签名：`OAuth2SessionManager.builder()` 完成授权并管理令牌，`clientConfig.authentication = new OAuth2Authentication(sessions)` 接入客户端。令牌保存在 `~/.tiger/openapi/`，过期自动续期，代码与配置中都不再需要私钥
- 推送支持 OAuth2，令牌临近过期时在连接上直接续期，不断开重连

### 兼容性

- 已有的 tigerId + 私钥签名方式不受影响；不设置 `ClientConfig.authentication` 即沿用签名方式

## 2.6.3 (2026-08-27)

### New

- `RealTimeQuoteItem` 新增 `amount` 字段，支持股票和数字货币实时行情成交额。

## 2.6.2 (2026-08-19)

### New

- `OptionRealTimeQuote` 新增 `markPrice`、`preMarkPrice`、`markTimestamp`、`midPrice`、`preMidPrice`、`midTimestamp` 字段
- `QuoteOvernight` 新增 `tradingStatus` 字段

## 2.6.1 (2026-08-03)

### Fixed

- 修复期权分析接口 `requireVolatilityList` 参数未生效的问题，此前请求该参数会被服务端忽略，无法返回波动率列表数据
- 修复期权分时接口 `beginTime` 参数未生效的问题，此前设置起始时间不会过滤返回结果

## 2.6.0 (2026-07-23)

### New

- 新增股票代码变更、退市和 IPO 公司行动查询。

## 2.5.1 (2026-06-24)

### New

* 新增冰山单支持，提供基础参数和完整参数两种订单构造方式，支持展示数量、最小展示数量、检查间隔、价格类型和生效时间窗口。

## 2.5.0 (2026-06-08)

### New

* 新增期权提前行权接口，支持行权检查、提交/取消行权、查询行权记录和可行权持仓。
* 期权提前行权支持提前行权和提前放弃行权类型，并支持按价内率阈值做行权检查。

## 2.4.9 (2026-03-24)

### New

* 期权分析接口返回历史波动率曲线

## 2.4.8 (2026-03-02)

### New

* 支持金额单
* 支持数字货币基础行情和交易

## 2.4.7 (2026-02-06)

### New

* 获取期权分析指标（隐含波动率、历史波动率、IV/HV比率、看涨看跌比率、IV百分位、IV排名）

## 2.4.6 (2026-01-21)

### New

* 股票实时行情补充涨跌额、涨跌幅和振幅。
* 期权实时行情补充标记价、中间价、昨标记价和卖出年化收益。

## 2.4.5 (2025-12-26)

### New

* 新增转股相关接口。
* 综合账户资产查询补充汇率信息。
* 成交记录查询支持按时间范围筛选，提升查询效率。
* 推送回调支持多线程消费和自定义回调执行器。

## 2.4.4 (2025-11-14)

### New

* 期货合约补充合约规模、时区和最后交易时间。
* 期货实时行情补充均价。

## 2.4.3 (2025-10-28)

### New

* 基础面接口补充基础数据。
* K 线接口补充市盈率和换手率。

## 2.4.1

### New

* 新增拉取期货深度行情接口

## 2.4.0

### New

* 股票状态支持熔断状态。

### Fixed

* 修复选股器深度分页超时问题。

## 2.3.6

### New

* 支持模拟盘港股碎股交易。
* 期货合约补充产品价值、交割方式和产品类型。

## 2.3.5

### New

* 支持拉取期权分时数据
* 历史行情额度查询补充每个 symbol 的最后拉取时间。

## 2.3.4

### New

* 支持时间范围更大的分钟k

### Fixed

* 修复预览接口返回值`message`缺失

## 2.3.3

### New

* 订单推送补充有效期信息。

## 2.3.2

### New

* 支持TBUS

## 2.3.1

### New

* 订单预览接口

## 2.3.0

### New

* 订单推送补充订单属性信息。

## 2.2.9

### New

* 查询资金明细

## 2.2.8

### New

* 查询经纪商持仓市值

## 2.2.7

### New

* 查询打通购买力聚合资产
* 选股器字段更新

## 2.2.6

### New

* 合约信息补充是否支持夜盘交易。
* 支持全时段下单

## 2.2.5

### New

* 新增热门交易榜API

## 2.2.4

### New

* TigerHttpClient从单例改成支持多实例

## 2.2.3

### New

* 新增出入金查询接口
* 1分钟K线支持查盘前盘后数据

## 2.2.2

### New

* 资产查询补充锁定资金信息。

## 2.2.1

### New

* 订单查询补充费用明细。

## 2.2.0

### New

* 订单查询补充改单和撤单状态。

## 2.1.9

### New

* 优化持仓接口返回信息。

## 2.1.8

### Fixed

* 支持基金下数量卖单

## 2.1.7

### New

* 支持美股夜盘下单
* 综合账号持仓返回新增保证金字段信息
* 新增美股期权深度行情API
* 新增港股期权相关API

## 2.1.6

### New

* 增加股票3分钟K线

## 2.1.5

### New

* 支持全量tick和分钟K线订阅

## 2.1.4

### New

* 优化期权链接口

## 2.1.3

### New

* 支持碎股订单

## 2.1.2

### New

* 订单返回增加gst字段

## 2.1.1

### New

* 优化期权工具方法

## 2.1.0

### New

* 支持期权深度行情订阅

## 2.0.9

### New

* 支持获取OTC股票代码列表和名称
* 优化获取分时接口返回数据

## 2.0.8

### New

* 支持OCA括号订单
* 新增期货主连的历史合约
* 持仓数量支持碎股小数表示

## 2.0.7

### New

* 支持基金行情和交易

## 2.0.6

### New

* 期权链接口补充希腊值。

## 2.0.5

### New

* 支持股票期权榜单行情数据订阅
* 支持TWAP/VWAP算法订单
* 增加查询历史K线额度API
* 支持取消行情订阅传空为取消所有订阅
* 订单推送补充用户备注信息。

## 2.0.4

### New

* 获取选股器多标签过滤的行业和概念标签值
* 订单返回增加是否开仓字段，期货合约增加保证金优惠信息

## 2.0.3

### New

* 增加最大可买卖数量接口
* 对A股持仓标的推送持仓数据增加可卖数量

## 2.0.2

### New

* 期权分钟K线增加limit参数

## 2.0.1

### New

* 优化token刷新机制
* 支持Segment之间资金的内部互转
* 港股下单支持参与盘前竞价
* 期权K线支持分钟类型
* 支持换汇下订

## 2.0.0

### New

* 长连接推送数据协议更新为protobuf，支持配置非ssl
* API接口支持失败重试
* 支持文件配置和HK牌照
* 新增轮证实时行情接口
* 对json的枚举序列化兼容fastjson2高版本
* 优化日志输出

## 1.5.1

### New

* 新增经纪商买卖席位、资金分布、资金流数据接口

## 1.5.0

### New

* 支持订单执行报告数据
* 支持GTD订单

## 1.4.9

### New

* 支持期货逐笔行情数据

## 1.4.8

### Fixed

* 优化订阅长连接重连失败问题

## 1.4.7

### New

* 订单查询支持同时返回期货和股票的订单
* 增加牌照配置，交易接口、行情接口、模拟盘请求使用不同url

## 1.4.6

### New

* 支持期权价格预测工具，支持期权希腊值计算
* 支持按期货品种批量获取期货合约
* 支持附加追踪止损单
* 期货逐笔接口功能优化

### Fixed

* 支持ClientConfig配置默认语言和时区

## 1.4.5

### Fixed

* 订单持仓接口增加多语言支持参数

## 1.4.4

### New

* 支持港股深度行情订阅
* 新增历史资产分析接口
* 综合账号订单查询，支持按下单时间或者订单状态更新时间过滤
* 提供StockPriceUtils工具类判断/修复下单不符合tick size的价格

## 1.4.2

### New

* 新增逐笔成交数据类别的订阅
* 新增交易日历接口
* 逐笔接口支持按盘前盘后盘中条件过滤

## 1.4.1

### Fixed

* 优化Win环境订阅长连接握手失败问题

## 1.4.0

### New

* 启动时执行一次抢占行情
* 新加历史1分钟分时数据接口
* 简化配置（去掉服务器域名url配置）
* K线查询支持pagetoken分页
* 下单支持保存订单备注信息
* 订单状态回调增加最新状态字段"latestTime"
* HTTP 接口补充参数校验。

## 1.3.9

### New

* 下单价格支持自动适配参数
* 支持动态获取域名配置

## 1.3.8

### Fixed

* 优化openssl协议版本不支持导致启动失败问题

## 1.3.7

### New

* 新域名更新
* SDK 超时异常处理优化

## 1.3.6

### New

* 综合账号的附加单增加附加止损单限价单参数
* 附加单返回增加子订单号

## 1.3.5

### New

* 返回市场状态添加status字段

## 1.3.3

### New

* 单独提供综合\模拟账号获取资产接口

## 1.3.0

### New

* 成交记录查询接口上线
* 支持综合账户窝轮、牛熊证下单
* 新增期权盘口数据推送
* 延时行情接口上线(免费的股票行情接口)

### Fixed

* 修复使用代理时无法获取deviceId问题
* 合约获取接口统一为V2.0版本，返回增加shortInitialMargin，shortMaintenanceMargin，shortableCount等字段
* 期权摘要接口返回增加"最新成交时间"字段timestamp, latestTime

## 1.2.0

### New

* 新增`V3.0`版本获取合约接口
* 新增支持按行情类别（`QuoteKeyType`枚举）来行情订阅的接口
* 新增`TradeOrderRequest`的下单方式，方便直接用合约对象下单
* 期权链接口支持更多筛选条件
* 新增配置对象`ClientConfig`，支持配置获取合约和下单时的默认账号，支持读取私钥文件来配置私钥

### Fixed

* 优化客户端长链接管理，被其他连接踢出时主动关闭连接
* 优化订阅`callback interface`，增加回调结果的`subject`参数