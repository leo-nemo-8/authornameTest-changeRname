---
title: Go SDK Version Update
author: Leonardo Nemo(test)
hidden: false
published_at: '2026-12-02T10:33:53.962Z'
type: added
---
## \[0.5.8] - 2026-12-01

### Deprecated

- OrderTransactionsRequest.StartDate / EndDate are now deprecated and will be removed in a future version; use SinceDate / ToDate (yyyyMMdd) instead.

## \[0.5.5] - 2026-11-09

### Added

- Added the `AssetQuoteType` field (`ETH` / `RTH` / `OVERNIGHT`) to asset and position queries, enabling valuation based on overnight market data. Supported requests: `PositionsRequest`, `AssetsRequest`, and `AggregateAssetsRequest`. The wire field name is `asset_quote_type`.
- Added support for specifying the asset quote type in push subscriptions: `PushClient.SubscribeAssetWithQuoteType(account, assetQuoteType)` / `SubscribePositionWithQuoteType(account, assetQuoteType)`. Subscriptions are automatically restored with the original quote type after reconnection.
- Added `push.BuildSubscribeMessageWithAssetQuoteType` to construct subscription messages with `Subscribe.assetQuoteType` (field number 5).

### Compatibility

- Existing `Subscribe` / `BuildSubscribeMessage` signatures and behavior remain unchanged. When no quote type is specified, the serialized message bytes remain identical to previous versions.

## \[0.5.4] - 2026-09-02

### Fixed

- Fixed an issue where `GetOptionKline` / `GetOptionQuote` could fail to retrieve data when querying by option identifier with an integer strike price (e.g. 315).
- `GetOptionChain` now returns Greeks (delta/gamma/theta/vega/rho/implied volatility) by default.

## \[0.5.3] - 2026-08-27

### Added

- Added the `Brief.Amount` real-time quote field, providing trading amount data for stocks and cryptocurrencies.

## \[0.5.2] - 2026-08-26

### Fixed

- Re-published the 0.5.1 release content under a new tag because the public `v0.5.1` tag pointed to an older code snapshot.
- Synchronized SDK version constants with the released Go module version.

## \[0.5.1] - 2026-08-19

### Breaking

- Changed the `Callbacks.OnTick` callback parameter type from the raw `*pb.TradeTickData` to the decoded `PushTradeTick` structure, which provides each trade as structured fields. Migration: change the `OnTick` callback signature from `*pb.TradeTickData` to `PushTradeTick`, and access the structured fields instead of parsing the raw Protobuf message.

### Added

- Added mark price and mid-price related fields to `OptionLeg`.
- Added `TradeTickRequest.TradeSession` to support querying US overnight tick-by-tick trades through `GetTradeTick`.
- Added `WithUseFullTick` to enable and dispatch full tick-by-tick push data to `OnFullTick`.
- Added the `PushTick.Cond` field. Raw single-character codes are now converted into human-readable strings (e.g. `US_REGULAR_SALE`, `HK_AUTOMATCH_NORMAL`).
- Added the nullable `VolumeDecimal` field to `KlineItem` and `TimelineItem`, supporting fractional trading volumes for cryptocurrencies.
- `GetTimelineByReq` now accepts a `TimelineRequest` containing `SecType` (use `"CC"` for cryptocurrencies) and calls API version 3.0. The existing `GetTimeline(symbols []string)` retains its v2 behavior.
- Added the `SecType` field to `KlineByPageRequest` and pass it through in all paginated K-line requests.

### Fixed

- Fixed the `QuoteOvernight` field to match the overnight quote service response.

## \[0.5.0] - 2026-07-24

### Added

- Added order helper functions: `MarketOrderByAmount`, `LimitOrderByAmount`, `TrailOrderByPrice`, `LimitOrderWithLegs`, `ComboOrder`, `OcaOrder`, and `NewContractLeg`.
- Added the `ComboType` field to `OrderRequest`.
- Added the `WithTigerPublicKey` configuration option to support custom server public keys.

### Fixed

- `TokenManager.refreshLoopWith`: Falls back to the default value when `interval` ≤ 0 to prevent panics.

### Changed

- Deprecated `IsQuantityByAmount`. For by-amount orders, set `Amount` directly.

## \[0.4.9] - 2026-07-23

### Added

- `GetCorporateSymbolChange` — Query stock symbol changes.
- `GetCorporateDelisting` — Query delisting events.
- `GetCorporateIPO` — Query IPO events.
- Added `SymbolChange`, `Delisting`, and `IPO` to `CorporateActionType`.

## \[0.4.8] - 2026-07-22

### Fixed

- Fixed a potential panic caused by concurrent reads and writes to the global logger.
- Fixed a race condition in background token auto-refresh under concurrent access, preventing token updates from becoming invisible or goroutine leaks in extreme cases.
- Fixed an issue where the quote client continued using an old token after token refresh. Added the `WithSharedTokenFrom(primary)` option to support sharing a token with another client.
- Fixed an issue where the target object could still be accessed after a response `data` deserialization failure had partially populated it.
- Fixed an issue with parsing line continuations (`\`) in properties files: comment lines are no longer incorrectly concatenated into values.

## \[0.4.7] - 2026-07-13

### Breaking Changes

- `OptionAnalysisRequest.Symbols`**&#x20;type change**: Changed from `[]string` to `[]OptionAnalysisSymbol`. The top-level `Period` and `RequireVolatilityList` fields have been removed. Migration: `OptionAnalysisRequest{Symbols: []string{"AAPL"}, Period: "26week"}` → `OptionAnalysisRequest{Symbols: []OptionAnalysisSymbol{{Symbol: "AAPL", Period: "26week"}}}`.

### Added

- `OptionChainRequest`: Added the `ReturnGreekValue` and `OptionFilter` fields, supporting option-chain filtering by moneyness, implied volatility, open interest, and Greeks ranges.
- `RangeFloat64`**&#x20;/&#x20;**`RangeInt`: Added range types serialized as nested `{"min":...,"max":...}` objects, matching the server's Range format.
- `OptionChainFilterGreeks`: Added range filtering support for delta / gamma / vega / theta / rho.
- `GetOptionChainByReq`: Added a method that accepts a complete `OptionChainRequest`. The existing `GetOptionChain` remains unchanged for backward compatibility.
- `GetOptionKlineWithOpts`: Added `limit` and `sort_dir` parameters. `GetOptionKline` now delegates to this method for backward compatibility.
- `OrderRequest`: Added previously missing order request fields to support scenarios such as time-in-force, after-hours pricing, batch allocation, virtual orders, bracket orders, and multi-leg combo orders.
- `ContractLegRequest`: Added a structure representing multi-leg option components (MLEG).

## \[0.4.6] - 2026-07-09

### Breaking Changes

- `GetOptionKline`**&#x20;signature change**: Added required parameters `beginTime, endTime int64` (timestamps in milliseconds; pass `-1` to use server defaults). Update old calls from `GetOptionKline(identifiers, period)` to `GetOptionKline(identifiers, period, -1, -1)`.
- `model.Brief.Expiry`**&#x20;type change**: Changed from `string` to `int64` (the server returns a numeric timestamp in milliseconds; the previous string type caused JSON deserialization failures).

### Added

- **Optional&#x20;**`market`**&#x20;parameter for&#x20;**`GetOptionExpiration`: `GetOptionExpiration(symbols []string, market ...string)`. Pass `"HK"` when querying HK options.
- **Optional&#x20;**`timezone`**&#x20;parameter for&#x20;**`GetOptionChain`**&#x20;/&#x20;**`GetOptionQuote`**&#x20;/&#x20;**`GetOptionKline`: Added `timezone ...string` for backward compatibility. US options default to `America/New_York`, while HK options (with the `.HK` suffix) default to `Asia/Hong_Kong`.

### Fixed

- **Option expiration timezone issue**: Fixed a timestamp offset of 4–8 hours for US/HK option expiration dates, which could cause the server to return empty results.

## \[0.4.5] - 2026-07-07

### Deprecated

- `GetBrief`**&#x20;→&#x20;**`GetRealTimeQuote`: The method name did not match the wire method `quote_real_time`. `GetRealTimeQuote` is now the preferred method, while the old name is retained and marked as Deprecated.
- `GetOptionBrief`**&#x20;→&#x20;**`GetOptionQuote`: Renamed to `GetOptionQuote` to align with the wire method `option_brief`.
- `GetStockDelayBriefs`**&#x20;→&#x20;**`GetDelayedQuote`: Renamed to align with the wire method `quote_delay`.
- `GetWarrantBriefs`**&#x20;→&#x20;**`GetWarrantQuote`: Renamed to maintain a consistent naming style across the interface.

## \[0.4.4] - 2026-07-07

### Breaking Changes

- **Unified refactoring of K-line APIs**: Quote query APIs were refactored to support multiple symbols and consistently use Request struct parameters. The `Bars` methods and types were uniformly renamed to `Kline` (e.g. `GetBars` → `GetKline`, `BarsRequest` → `KlineRequest`), and `GetOptionBars`, which duplicated `GetOptionKline`, was removed. Migration: change single-symbol parameters to slices, replace positional arguments with the corresponding `*Request` structs, and replace `Bars` with `Kline` in method and type names. `NewTradeClientFromConfig` no longer requires manually passing an `HttpClient`.

### Added

- `NewQuoteClientFromConfig(cfg)`: Create a `QuoteClient` directly from `ClientConfig`. It automatically uses `NewQuoteHttpClient(cfg)` internally, eliminating the need to construct an `HttpClient` manually.

### Deprecated

- `GetBrief`**&#x20;→&#x20;**`GetRealTimeQuote`: The method name did not match the wire method `quote_real_time`. `GetRealTimeQuote` is now the preferred method, while the old name is retained and marked as Deprecated.
- `GetOptionBrief`**&#x20;→&#x20;**`GetOptionQuote`: Renamed to `GetOptionQuote` to better reflect its meaning as real-time option quotes and align with the wire method `option_brief`.
- `GetStockDelayBriefs`**&#x20;→&#x20;**`GetDelayedQuote`: Renamed to align with the wire method `quote_delay`.
- `GetWarrantBriefs`**&#x20;→&#x20;**`GetWarrantQuote`: Renamed to maintain a consistent naming style across the interface.

### Added

- **Request logging**: `Execute` / `ExecuteRaw` now log at the common layer. Successful requests are logged at DEBUG, business errors at WARN (including code/msg), retries at WARN, and failures at ERROR. For EOF errors during order placement, an additional warning indicates that the order may have been submitted and should be checked.
- `WithLogger(l)`**&#x20;ClientOption**: Inject a custom Logger. Pass `&logger.NopLogger{}` to suppress all SDK logs.
- `IsStaleConnectionError(err)`: Helper function to identify EOF / connection-reset / broken-pipe errors.

### Fixed

- **HTTP non-2xx responses**: Previously, an HTTP 500 response with an empty body resulted in an "unexpected end of JSON" error. The SDK now attempts to parse `TigerError` first for non-2xx responses; if parsing fails, the HTTP status code is appended to the error message.
- `AddonEntitlement.UserLevel`**&#x20;type mismatch**: The server occasionally returns a number instead of a string. Added the `model.FlexString` type to support both formats and prevent `cannot unmarshal number into string` errors.
- `FundDetails.ID`**&#x20;type mismatch**: The server returns a string instead of a number. Added the `model.FlexInt64` type to support both formats and prevent `cannot unmarshal string into int64` errors.

### Changed

- **Connection pool**: Explicitly configured `http.Transport`: reduced `IdleConnTimeout` from 90s to 60s, increased `MaxIdleConnsPerHost` from 2 to 10, and added `DialContext` (TCP timeout: 10s) and `TLSHandshakeTimeout: 10s`.

## \[0.4.2] - 2026-07-01

### Added

- `config.WithServerURL`**&#x20;option**: Added `config.WithServerURL(url)` to override the default production gateway. Previously, only `WithQuoteServerURL` was available.
- **Load&#x20;**`server_url`**&#x20;/&#x20;**`quote_server_url`**&#x20;from properties**: `NewClientConfig` now reads `server_url` and `quote_server_url` from properties files (field names aligned with the Python SDK). Previously, these fields were ignored, causing non-production URLs in configuration files to be overridden by the default production gateway.
- `HttpClient.SecretKey()`: Exposes the institution Secret Key from the underlying config. Returns an empty string if not set.

### Fixed

- `NewTradeClient`**&#x20;missing&#x20;**`SecretKey`**&#x20;injection**: Fixed an issue where institutional accounts using this constructor were missing `secret_key` in APIs such as `CancelOrder`. The key is now injected automatically, consistent with `NewTradeClientFromConfig`.
- **Credential exposure in JSON serialization**: Fixed an issue where `ClientConfig` could expose private keys and institution secrets in plaintext in logs, debug dumps, error reports, and other scenarios.
- `Version`**&#x20;constant not synchronized**: Fixed an issue where the version constant was not updated with each release.

## \[0.4.0] - 2026-06-24

### Added

- **Iceberg order helper functions**: Added `IcebergOrder(account, symbol, secType, action, quantity, price, displaySize)` and the full-parameter version `IcebergOrderFull`, supporting `MinDisplaySize`, `CheckIntervals`, `PriceType` (`IcebergPriceTypeLimit` / `IcebergPriceTypeOpponent`), and `StartTime` / `EndTime` (epoch milliseconds).
- `IcebergPriceType`**&#x20;enum**: Added `IcebergPriceTypeLimit` (fixed limit price) and `IcebergPriceTypeOpponent` (opponent price).
- **Iceberg order fields added to the&#x20;**`Order`**&#x20;struct**: `DisplaySize`, `MinDisplaySize`, `CheckIntervals`, `PriceType`, `StartTime`, and `EndTime`.

### Fixed

- `CancelOrder`**&#x20;missing&#x20;**`SecretKey`**&#x20;injection**: `TradeClient.CancelOrder` previously sent an empty `secret_key` to the server unconditionally. It now includes this field only when `c.secretKey != ""`, aligning its behavior with `PlaceOrder` / `ModifyOrder`.

## \[0.3.9] - 2026-06-09

### Added

- **Five options exercise APIs**: Added `OptionExerciseCheck`, `OptionExercisePositions`, `OptionExerciseSubmit`, `OptionExerciseRecords`, and `OptionExerciseCancel`, corresponding to the wire methods `option_exercise_check / option_exercise_position / option_exercise_submit / option_exercise_record / option_exercise_cancel`. All APIs automatically inject `Account` and `SecretKey`.
- **Request/response models**: Added `OptionExerciseCheckRequest`, `OptionExercisePositionRequest`, `OptionExerciseSubmitRequest`, `OptionExercisePageRequest`, `OptionExerciseCancelRequest`, and their corresponding result types.

## \[0.3.8] - 2026-06-08

### Added

- `QuoteClient.GetAddonEntitlement`: Added an API to query add-on plan entitlements (wire method `addon_entitlements`), aligned with the Java SDK's `AddonEntitlementRequest`. Takes no parameters and returns `*model.AddonEntitlement`.
- `model.AddonEntitlement`**&#x20;response model**: Includes `UserLevel`, the currently active plan `ActivePlan`, the list of add-on plans `Addons` (`AddonInfo`), and details of effective entitlement limits `EffectiveEntitlement` (`AddonEntitlementDetail`), including limit and remaining fields for historical data, subscriptions, market depth, request frequency, and other entitlements.

## \[0.3.7] - 2026-05-26

### Added

- `WithSecretKey`**&#x20;configuration option**: Added `config.WithSecretKey(key)` to inject the institutional account authentication Secret Key through code, properties files (`secret_key`), or environment variables (`TIGEROPEN_SECRET_KEY`).
- `NewTradeClientFromConfig`**&#x20;constructor**: Automatically injects `Account` and `SecretKey` from `ClientConfig` into `TradeClient`, eliminating the need for manual configuration.
- `TradeClient.SetSecretKey`: Added a setter method to update the `SecretKey` dynamically at runtime.
- **Automatic SecretKey injection**: All trading APIs (order placement, modification, preview, order queries, positions, assets, account management, fund details, asset analysis, forex, fund transfers, stock transfers, etc.) now automatically inject the `secretKey` from `TradeClient` into request parameters, aligning with Python SDK behavior.
- `OrderRequest.SecretKey`: Added the `SecretKey` field to `model.OrderRequest` (`json:"secret_key,omitempty"`) for order placement, modification, and preview APIs.

## \[0.3.6] - 2026-05-25

### Added

- `HttpClient.Close()`: Added a close method to stop the background token refresh goroutine automatically started by `NewHttpClient`, preventing goroutine leaks in long-running services.
- `WithTokenLoader`**&#x20;/&#x20;**`WithTokenWriter`: Added custom token loading and writing callback options, allowing tokens to be stored in databases, KV stores, or other custom sources. `WithTokenLoader` is automatically called during `NewClientConfig` initialization to populate the initial token.
- **On-demand file persistence in&#x20;**`TokenManager`: `SetToken` now writes to a file only after `WithTokenFilePath` has been explicitly configured. Without a configured path, `SetToken` updates memory only.

## \[0.3.5] - 2026-05-19

### Added

- `Contract3`**&#x20;method**: Added `TradeClient.Contract3(symbol, secType)`, which uses API version 3.0. The server directly returns a single contract object (`*model.Contract`), eliminating the need to unpack an `items` array.
- `callIntoVersioned`**&#x20;(TradeClient)**: Added a generic request method with version support to `TradeClient`, allowing callers to specify the API version.

## \[0.3.4] - 2026-05-12

### Fixed

- `FundingHistoryItem`**&#x20;response model correction**: Fixed parsing errors caused by response fields in the fund transfer history model not matching the server's actual response. Added fields for refund reference numbers, type descriptions, business dates, and other details.

## \[0.3.3] - 2026-05-11

### Fixed

- `GetFutureTradeTicks`**&#x20;response unwrapping**: Fixed an issue where incorrect response unwrapping caused data retrieval to fail.
- `FutureTradeTicksRequest`**&#x20;default field value**: Fixed an issue where `begin_index` was not correctly sent to the server when set to 0.
- `FundingHistory`**&#x20;deserialization**: Fixed an issue that caused response parsing to fail.

## \[0.3.2] - 2026-05-11

### Fixed

- `SegmentFundHistoryItem`**&#x20;response model correction**: Fixed parsing errors caused by fields not matching the server's actual response.
- `SegmentFundAvailable`**&#x20;return type correction**: Fixed a mismatch between the return type and the server's actual response.
- `SegmentFund`**&#x20;(transfer/cancel responses) model update**: Fixed parsing issues caused by incorrect field mappings.
-

## \[0.3.1] - 2026-05-11

### Fixed

- **Push TLS certificate verification**: The Go SDK push client now enables TLS certificate verification by default. When verification fails, it automatically degrades and prints a warning log, without affecting the connection.
- `Transaction`**&#x20;response model fix**: Fixed parsing errors caused by inconsistencies between field types and the actual server response, and added trade-related fields.

## \[0.3.0] - 2026-05-08

This release achieves **100% API coverage** with the Python SDK. Added 71 methods and refactored 11 method signatures. Contains multiple breaking changes.

### Added

- **Trading API extensions**: Added interfaces for institutional sub-account query, derivatives contract list, order details by ID, asset analysis and summary, tradable quantity estimation, forex order placement, sub-account fund transfer, fund flow details, internal share transfer, and transfer record query.
- **Market data API extensions**: Added interfaces for stock basic information, K-line pagination, intraday/tick history, options extended quotes (ticks, intraday, depth, code list, analysis), futures extended quotes (contracts, continuous contracts, historical main contracts, K-line pagination, depth, trading hours), fund quotes, warrant quotes, industry classification, corporate actions (stock splits, dividends, earnings calendar), financial FX and currency, trading calendar, etc.
- **Push capability extensions**: Added subscription and unsubscription for stock rankings, options rankings, cryptocurrencies, and market status.
- **New enums and request/response models**: Added corresponding enum types and request/response structs for the above new interfaces.
- **Order push messages now include order info update time and status update time fields**.

### Changed (BREAKING)

All order/position/asset/market data query interfaces have been uniformly refactored to accept Request struct parameters, replacing the old positional parameter signatures:

- **Trade**: `Orders` / `ActiveOrders` / `InactiveOrders` / `FilledOrders` / `OrderTransactions` / `Positions` / `Assets` / `PrimeAssets` now accept corresponding Request structs and support more optional filter conditions (e.g., filter by parent order, optional symbol/secType).
- **Quote**: `GetBrief` / `GetTradeTick` / `GetQuoteDepth` / `GetFutureRealTimeQuote` now accept corresponding Request structs and support more optional parameters (e.g., pre-market/after-hours, bid/ask, multiple symbols).

### Migration Guide

```go
// v0.2.x
tc.Orders()
tc.FilledOrders(startMs, endMs)
tc.OrderTransactions(orderId, "AAPL", "STK")
tc.Positions()
qc.GetBrief([]string{"AAPL"})
qc.GetQuoteDepth("AAPL", "US")

// v0.3.0
tc.Orders(model.OrdersRequest{})
tc.FilledOrders(model.OrdersRequest{StartDate: startMs, EndDate: endMs})
tc.OrderTransactions(model.OrderTransactionsRequest{OrderId: orderId}) // symbol/secType optional
tc.Positions(model.PositionsRequest{})
qc.GetBrief(model.BriefRequest{Symbols: []string{"AAPL"}})
qc.GetQuoteDepth(model.DepthQuoteRequest{Symbols: []string{"AAPL"}, Market: "US"})
```

### Fixed

- `GetOrder(req)` fixed the issue where querying order details by ID mistakenly used the wrong wire method, causing it to return the next available order number instead of order details.
- `Order.Status` deserialization now automatically converts integers that may be returned by the server into readable string statuses.
- `OrderStatus` enum redefined to fully align with the Java SDK; added `OrderStatus.Code()` method to return the server numeric code.
- Fixed the issue where the push dispatcher lacked cryptocurrency routing, causing errors when receiving data after successful subscription.

## \[0.2.0] - 2026-05-06

This release aligns the SDK with the server's wire format (`snake_case` requests, `camelCase` responses)
and wraps every endpoint with strongly-typed request/response structs. Contains breaking changes.

### Added

- **Strongly-typed request/response models for every endpoint.** All methods now return concrete
  `model.*` types instead of `json.RawMessage`, covering quote data (market state, brief, kline,
  timeline, trade ticks, depth, options, futures, financials, corporate actions, scanner results)
  and trade data (assets, orders, transactions).
- `client.UnmarshalData` helper that transparently handles the server's occasional
  double-encoded JSON payloads (where `data` is a JSON string containing JSON).
- **Reorganized examples** into per-client subdirectories (`examples/quote/`, `examples/trade/`, `examples/push/`) covering all `QuoteClient` and `TradeClient` methods, including a real
  place → modify → cancel order flow.

### Changed

- **Request payloads are now&#x20;**`snake_case` end-to-end, matching the server contract, while
  response-side models keep `camelCase` tags.
- **Order construction helpers** (`model.MarketOrder` / `LimitOrder` / `StopOrder` /
  `StopLimitOrder` / `TrailOrder` / `AuctionLimitOrder` / `AuctionMarketOrder` / `AlgoOrder` /
  `NewOrderLeg`) now produce request structs matching the new signatures below.
- `TradeClient`**&#x20;method signatures** (breaking): order placement, modification, cancellation,
  and order/position/asset queries now take request structs; several queries that previously
  accepted no filters now require a time range or symbol/secType.
- `QuoteClient`**&#x20;method signatures** (breaking): several endpoints (`GetQuoteDepth`,
  `GetFutureContracts`, `GetFutureRealTimeQuote`, `GetFutureKline`, `GetFinancialDaily`,
  `GetFinancialReport`, `GetCorporateAction`, `MarketScanner`, `GetCapitalFlow`,
  `GetCapitalDistribution`) now require previously-missing server-mandated fields such as
  `market` or a request struct.
- **Position / Contract / Order structs** extended with previously missing response fields.

### Fixed

- Several quote endpoints that previously sent camelCase field names now send `snake_case`,
  so the server no longer rejects requests with `biz param error`.
- `place_order` / `modify_order` / `cancel_order` responses that sometimes arrive as
  JSON-encoded strings (double-encoded) are now parsed correctly.

### Removed

- Flat example files consolidated into per-client subdirectories (see Added above).

## \[0.1.0] - 2026-03

### Added

- Initial Go SDK release: `QuoteClient`, `TradeClient`, `PushClient`,
  RSA-signed HTTP transport, retry policy, domain discovery, and Protobuf/TCP push.