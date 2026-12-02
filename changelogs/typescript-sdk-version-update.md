---
title: TypeScript SDK Version Update
author: Leonardo Nemo(test)
hidden: false
published_at: '2026-11-16T10:39:00.000Z'
type: added
---
## \[0.5.10] - 2026-12-01

### Added

- OrderTransactionsRequest now supports sinceDate / toDate (yyyyMMdd) date filtering. startDate / endDate are now deprecated and will be removed in a future version; use sinceDate / toDate instead.

## \[0.5.8] - 2026-11-11

### Added

- US option quotes and option-chain legs expose cumulative volume/amount and extended-session quotes for GTH/CURB.
- Protobuf option callbacks read GTH/CURB prices and session volume/amount from existing fields with PreMarket/AfterHours tags; cumulative totals remain independent. The unpublished nested push object is removed. HTTP snapshots and option-chain objects remain available.
- Option minute-bar requests can include GTH/CURB through the optional with_hour_trading parameter; existing calls retain the server default.
- Added the news query client `NewsClient` with `getStockNews` (per-symbol stock news with page-number pagination) and `getMarketNews` (market highlights with `lastId` cursor pagination).

### Fixed

- Fixed `getOrder` to query `orders` instead of allocating a new order number through `order_no` (#19).
- Updated `GetOrderRequest.id` to accept strings, preserving int64 order IDs when querying orders.
- Fixed single-order queries to decode both order objects and single-item collections.
- Fixed API response parsing to preserve unsafe 16-digit integer IDs as strings instead of rounding them.

## \[0.5.7] - 2026-11-09

### Added

- Added the `assetQuoteType` field (`ETH` / `RTH` / `OVERNIGHT`) to asset and position queries, enabling valuation based on overnight prices. The wire field name is `asset_quote_type`.
- Added support for specifying the asset quote type in push subscriptions through `subscribeAsset({ assetQuoteType })` / `subscribePosition({ assetQuoteType })`. This applies only to asset and position subscriptions, and subscriptions are automatically restored with the original quote type after reconnection.
- Updated `buildSubscribeMessage` to support subscription messages containing `Subscribe.assetQuoteType` (field number 5).

### Fixed

- Fixed an issue where HTTP User-Agent headers and push handshakes reported an outdated SDK version. They now match the installed version.
- Added a module type marker to ESM build artifacts, fixing the `Unexpected token 'export'` error when importing the SDK in environments such as Node.js 16/18. Also fixed relative import paths in `build:esm` to include the `.js` extension.

### Compatibility

- Existing parameterless calls to `subscribeAsset()` / `subscribePosition()` remain unchanged. When no quote type is specified, the subscription message bytes remain identical to previous versions.

## \[0.5.6] - 2026-08-27

### Added

- Added the `Brief.amount` real-time quote field to provide trading amount for stocks and cryptocurrencies.

## \[0.5.5] - 2026-08-19

### Breaking

- `Callbacks.onTick` now delivers decoded trade tick data instead of raw protobuf. Update handlers to read the new `PushTick` shape.
- `FundDetailsRequest.startDate` / `endDate` now accept date strings instead of numeric timestamps. Update callers to pass `yyyy-MM-dd` strings instead of epoch milliseconds.

### Added

- Crypto K-line and timeline items now expose fractional volume through `volumeDecimal`.
- `getTimeline({ symbols, secType: 'CC' })` supports crypto timelines through API v3 while retaining the existing `getTimeline(symbols)` call.
- `getKlineByPage` now accepts and forwards `secType`.
- Added mark price and mid price data to `OptionLeg`.
- Added the optional `tradeSession` field to `TradeTickRequest`.
- Added the `PushTick.cond` field, which converts raw single-character trade condition codes into readable strings (e.g., `US_REGULAR_SALE`, `HK_AUTOMATCH_NORMAL`).

### Fixed

- Corrected `QuoteOvernight` fields to match the service response.
- Routed full-tick push payloads to `onFullTick` without changing normal `onTick` dispatch.

## \[0.5.4] - 2026-07-24

### Added

- Added `queryToken()` / `refreshToken()` / `startTokenAutoRefresh()` methods to `TradeClient` / `QuoteClient`, eliminating the need to access `HttpClient` directly.
- Added order utility functions: `marketOrderByAmount`, `limitOrderByAmount`, `trailOrderByPrice`, `limitOrderWithLegs`, `comboOrder`, `ocaOrder`, and `contractLeg`.
- Merged optional parameters into `icebergOrder` (the original `icebergOrderFull` is deprecated, with its parameters moved to optional arguments).
- Added support for specifying cash amount and combo order type in `OrderRequest`.

### Fixed

- Token files (`tiger_openapi_token.properties`) are now automatically loaded from the same directory as the config file, eliminating the dependency on the current working directory.

### Changed

- Exported `SANDBOX_TIGER_PUBLIC_KEY` to support public key configuration for non-production environments.

## \[0.5.3] - 2026-07-23

### Added

- Added `getCorporateSymbolChange` / `getCorporateDelisting` / `getCorporateIPO` for corporate action queries (symbol changes, delistings, and new listings).
- Added `SymbolChange`, `Delisting`, and `IPO` to `CorporateActionType`.
- Exported the `SANDBOX_TIGER_PUBLIC_KEY` constant for non-production environments.
- Added support for the `TIGEROPEN_TIGER_PUBLIC_KEY` / `TIGEROPEN_SERVER_URL` / `TIGEROPEN_QUOTE_SERVER_URL` environment variables, which override the default values in the properties file.
- Added an optional `secretKey` field to all trading request types, allowing per-request overrides.

### Changed

- `TradeClient`: Automatically injects `ClientConfig.secretKey` into all trading requests for institutional accounts. A per-call `secretKey` takes precedence.

## \[0.5.2] - 2026-07-22

### Fixed

- Fixed precision loss for large integer order IDs (int64) by preserving their full precision as strings.
- Fixed parsing of line continuations (`\`) in properties configuration files.

## \[0.5.1] - 2026-07-13

### Fixed

- Corrected the parameter error in `getOrder`.

### Added

- Added `getOptionChain` support for filtering option chains by Greeks, moneyness, IV, and open interest.
- Added support for limiting the number of returned items and specifying sort order in `getOptionKline`.
- Completed multiple order placement parameters in `OrderRequest`, supporting batch allocation, virtual orders, profit-taking/stop-loss orders, and multi-leg options combination orders.
- Added `ContractLegRequest` for multi-leg options sub-orders (MLEG).

## \[0.4.9] - 2026-07-09

### Breaking Changes

- Added required `beginTime` and `endTime` parameters to `getOptionKline` (Unix timestamps in milliseconds; pass `-1` to use server defaults).

### Added

- Added an optional `market` parameter to `getOptionExpiration`.
- Added optional `timezone` parameters to `getOptionChain` / `getOptionQuote` / `getOptionKline`.

### Fixed

- Fixed the timezone issue with option expiration dates (UTC → local midnight timestamp).

## \[0.4.8] - 2026-07-07

### Breaking Changes

- Updated market data APIs to support multiple symbols: parameters for `getKline` / `getOptionExpiration` / `getOptionChain` / `getOptionKline` changed from a single symbol to an array.
- Changed `getKline` / `getKlineByPage` / `getFutureKline` / `getFutureKlineByPage` to use Request object signatures.
- Removed `getOptionBars` (duplicate method; use `getOptionKline` instead).
- Removed `getBars` / `getFutureBars` and their corresponding Request types.

### Added

- Added factory methods `QuoteClient.fromConfig(config)` / `TradeClient.fromConfig(config, account, secretKey?)`.

### Deprecated

- `getBrief` → `getRealTimeQuote`
- `getOptionBrief` → `getOptionQuote`
- `getStockDelayBriefs` → `getDelayedQuote`
- `getWarrantBriefs` → `getWarrantQuote`

## \[0.4.7] - 2026-07-03

### Fixed

- Fixed an issue where `createClientConfig` did not read `secret_key`, causing trading API calls for institutional accounts to fail with `access forbidden`.

## \[0.4.6] - 2026-06-24

### Added

- Added the iceberg order helper function `icebergOrder()`.
- Added the `IcebergPriceType` enum.
- Added iceberg order fields to the `Order` type.

## \[0.4.5] - 2026-06-09

### Fixed

- Completed public exports in `index.ts` (`TradeClient` / `QuoteClient` and others), which previously could not be imported directly.
- Fixed `ERR_MODULE_NOT_FOUND` in Node.js ESM projects caused by missing `.js` extensions in ESM build output.

## \[0.4.4] - 2026-06-09

### Added

- Added five options exercise APIs: `checkOptionExercise` / `getOptionExercisePositions` / `submitOptionExercise` / `getOptionExerciseRecords` / `cancelOptionExercise`.
- Added the corresponding Request / Result types.

## \[0.4.3] - 2026-05-25

### Added

- Added automatic token refresh: `TokenManager`, `tokenLoader` / `tokenWriter` callbacks, and the `TIGEROPEN_TOKEN_FILE` environment variable.
- Added `HttpClient.close()` / `queryToken()` / `refreshToken()` / `startTokenAutoRefresh()`.
- Changed Push `accountSubs` to a `Map` and added automatic subscription restoration after reconnection.

### Fixed

- Corrected the type of `Transaction.transactedAt` (`number` → `string`) and added fields such as `accountId` / `filledPrice`.
- Changed request timestamps to local time format, fixing signature verification failures for certain requests.
- Fixed key conversion for nested objects such as `orderLegs` / `algoParams`.
- Corrected token loading priority: `TIGEROPEN_TOKEN` environment variable > `tokenLoader` > token file.

## \[0.4.2] - 2026-05-12

### Fixed

- Corrected `FundingHistoryItem` fields by rewriting them based on the actual server response.

## \[0.4.1] - 2026-05-12

### Fixed

- Fixed response unwrapping in `getFutureTradeTicks`.
- Corrected field names in `SegmentFundHistoryItem` / `SegmentFundAvailableItem`.
- Fixed response parsing in `getFundingHistory` (the server returns a raw list).
- Response signature verification now skips validation when the `sign` field is absent.
- API business errors no longer trigger retries.
- Added the `Connection: close` header.

### Added

- `propertiesFilePath` now supports directory paths.

## \[0.4.0] - 2026-05-08

Achieved 100% API coverage with the Python / Java / Go SDKs, adding approximately 65 methods and refactoring 12 method signatures.

### Breaking Changes

- Aligned the `OrderStatus` enum with the Java SDK: removed `PendingNew` / `PartiallyFilled` and added `PendingSubmit`. Replace existing `PendingNew` / `PartiallyFilled` checks with `PendingSubmit`.
- Changed 8 Trade methods to use Request object signatures: `getOrders` / `getActiveOrders` / `getInactiveOrders` / `getFilledOrders` / `getOrderTransactions` / `getPositions` / `getAssets` / `getPrimeAssets`. Replace positional argument calls with the corresponding Request objects.
- Changed 4 Quote methods to use Request object signatures: `getBrief` / `getQuoteDepth` / `getTradeTick` / `getFutureRealTimeQuote`. Replace positional argument calls with the corresponding Request objects.

### Added

- Trade: Added `getOrder` / `getManagedAccounts` / `getDerivativeContracts` / `getAnalyticsAsset` / `getAggregateAssets` / `getEstimateTradableQuantity` / `placeForexOrder`, 4 fund transfer APIs, `getFundDetails` / `getFundingHistory` / `transferPosition`, and 3 stock transfer record APIs.
- Quote: Added 47 methods covering stocks, options, futures, funds, warrants, industries, corporate actions, financials, and calendars.
- Push: Added `subscribeStockTop` / `subscribeOptionTop` / `subscribeCc` / `subscribeMarket` and their corresponding unsubscribe methods.
- Enums: Added `OrderSortBy` / `SegmentType` / `CorporateActionType` / `IndustryLevel` / `SortDirection` / `OptionAnalysisPeriod` / `FinancialReportPeriod`.
- Added the `orderStatusCode()` utility function.

### Fixed

- Fixed an issue where CC market data push messages were incorrectly routed to other callbacks.
- Automatically converts integer values in `Order.status` to strings.
- Corrected parameters in `getFutureRealTimeQuote`.

## \[0.3.1] - 2026-05-07

### Added

- Added `updateTime` / `latestTime` fields to `OrderStatusData` push messages.

## \[0.3.0] - 2026-05-06

### Breaking Changes

- All `QuoteClient` / `TradeClient` methods now return strongly typed responses instead of raw `ApiResponse`. Access response data through strongly typed fields; manual `ApiResponse` parsing is no longer required.
- Standardized request parameters to camelCase, eliminating the need for manual conversion to snake_case.
- Split `Order` into `Order` (response) and `OrderRequest` (order placement/modification/preview). Use `OrderRequest` to construct parameters for placing, modifying, and previewing orders. The response type remains `Order`.
- Corrected multiple method signatures to match the server contract. Update calling code according to the latest method signatures.

### Added

- Added 30+ Quote response types and 5 Request types.
- Added Trade response types: `Asset` / `PrimeAsset` / `PreviewResult` / `PlaceOrderResult` / `Transaction`, etc.
- Added `examples/quote-example.ts` / `examples/trade-example.ts`.

### Fixed

- Fixed double-encoded JSON payload parsing.
- Corrected the return type of `parseOptionIdentifier`.

## \[0.2.0] - 2026-04-30

- Added retry policies, a protobuf push client, and initial trade/quote APIs.

## \[0.1.0] - 2026-04-01

- Initial release.