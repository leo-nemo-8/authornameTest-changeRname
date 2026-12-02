---
title: C# SDK Version Update
author: Leonardo Nemo(test)
hidden: false
published_at: '2026-11-16T10:38:00.000Z'
type: added
---
## 1.2.11 (2026-12-01)

### Added

- &#x20;OrderTransactionsModel now supports SinceDate / ToDate (yyyyMMdd) date filtering. StartDate / EndDate are now marked \[Obsolete] and will be removed in a future version; use SinceDate / ToDate instead.

## 1.2.9 (2026-11-11)

### Added

- US option quotes and option-chain legs expose cumulative volume/amount and extended-session quotes for GTH/CURB.
- Protobuf option callbacks read GTH/CURB prices and session volume/amount from existing fields with PreMarket/AfterHours tags; cumulative totals remain independent. The unpublished nested push object is removed. HTTP snapshots and option-chain objects remain available.
- Option minute-bar requests can include GTH/CURB through the optional with_hour_trading parameter; existing calls retain the server default.
- News query client `NewsClient` with `GetStockNewsAsync` (per-symbol stock news, page-number pagination) and `GetMarketNewsAsync` (market highlights, `last_id` cursor pagination).

## 1.2.8 (2026-10-10)

### Fixed

- Fixed an issue where the `Authorization` header could become corrupted during concurrent calls to `HttpUtil.HttpPostAsync`. `HttpRequestHeaders` is not thread-safe, and concurrent writes to shared default request headers could cause some requests to carry another request's token, multiple tokens, or even lose the `Authorization` header entirely and become anonymous requests. The header is now attached per request, making concurrent calls inherently thread-safe.
- When `token` is empty, the previous request's token is no longer retained. `HttpUtil.HttpGet` (used by `NetworkUtil` for domain discovery) also no longer unintentionally carries credentials left over from a previous POST request.

## 1.2.7 (2026-10-09)

### New

- Added the `AssetQuoteType` field (`ETH` / `RTH` / `OVERNIGHT`) to asset and position queries, enabling queries based on overnight market data: `PrimeAssetsModel`, `GlobalAssetsModel`, `AggregateAssetModel`, and `PositionsModel`.
- Added the `Subscribe(Subject, string?, AssetQuoteType?)` overload to `ISubscribeAsyncApi`, allowing push subscriptions to specify the asset quote type. This overload only applies to the `Asset` and `Position` subjects. It includes a default implementation that delegates to `Subscribe(Subject, string)` and ignores the quote type, so callers implementing this interface themselves (including test mocks) can continue to compile without modifications.

### Fixed

- Explicitly setting `AssetQuoteType.ETH` now works correctly. Previously, this field was a non-nullable enum whose `ETH` ordinal value was 0. It was treated as the default value by the `DefaultValueHandling.Ignore` serialization setting and omitted from requests, resulting in the absence of `asset_quote_type`.
- Fixed an issue where the `Authorization` request header accumulated duplicate values across multiple calls in `HttpUtil`. `HttpClient` is a static shared instance, and `TryAddWithoutValidation` appends values instead of replacing them. As a result, the second and subsequent requests could carry multiple token values, causing the server to fail parsing the header and return `user token error`. The implementation now removes the existing header before adding a new one for each request.

### Breaking

- Changed `PositionsModel.AssetQuoteType` from `AssetQuoteType` to nullable `AssetQuoteType?`. Code reading this property must be updated: `AssetQuoteType t = model.AssetQuoteType;` will no longer compile. Use `model.AssetQuoteType.Value` when you are certain it is non-null, or `model.AssetQuoteType.GetValueOrDefault()` / `?? AssetQuoteType.RTH` when a fallback is needed. Assignment code remains unchanged.

## 1.2.6 (2026-08-27)

### New

- Added the `Amount` field to `RealTimeQuoteItem`, providing real-time trading amount data for stocks and cryptocurrencies.
- Added the `SecType` field to `QuoteSymbolModel`, enabling real-time cryptocurrency quotes through `QUOTE_REAL_TIME`.

## 1.2.5 (2026-08-26)

### Fixed

- Removed the default internal test domain from the public SDK. The TEST environment now falls back to the public sandbox domain by default.

## 1.2.4 (2026-08-19)

### New

- Added support for public cryptocurrency K-line and current intraday data (`SecType.CC`).
- Added precise trading volume fields to K-line and intraday data.
- Added mark price and mid-price related fields to real-time option quotes.
- Added trade condition descriptions to tick-by-tick trade messages in Push notifications. Raw codes are now converted into human-readable strings.

## 1.2.3 (2026-07-23)

### New

- Added `SYMBOL_CHANGE`, `DELISTING`, and `IPO` to `CorporateActionType`.
- Added corporate action query capabilities, supporting structured queries for ticker changes, delistings, and IPO events.

### Change

- Fixed an issue where the trading status field in `QuoteOvernightItem` was parsed incorrectly.

## 1.2.2 (2026-06-24)

### New

- `PlaceOrderModel.BuildIcebergOrder()` — Added support for constructing iceberg orders.

## 1.2.1 (2026-06-08)

### New

- Added options early exercise APIs, supporting exercise request submission and cancellation, pre-exercise position change checks, and queries for exercise records and exercisable positions.

## 1.2.0 (2026-06-08)

### Change

- Fixed duplicate constants.

### Breaking

- Renamed the package to `TigerBrokers.OpenAPI`. Update all `using` references and NuGet package references from the old package name to `TigerBrokers.OpenAPI` v1.2.0.