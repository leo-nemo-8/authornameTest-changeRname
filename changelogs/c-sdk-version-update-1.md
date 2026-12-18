---
title: C++ SDK Version Update
author: Leonardo Nemo(test)
hidden: false
published_at: '2026-11-16T10:40:00.000Z'
type: added
---
## 1.5.2 (2026-12-01)

### New&#x20;

- get_transactions (the symbol/conditional query overload) now accepts since_date / to_date (yyyyMMdd) date filtering parameters, appended at the end of the signature. start_time / end_time are now deprecated and will be removed in a future version; use since_date / to_date instead. [Python SDK Version Update](/changelog/python-sdk-version-update)

## 1.5.0 (2026-11-11)

### New

- US option quotes and option-chain legs expose cumulative volume/amount and extended-session quotes for GTH/CURB.
- Protobuf option callbacks read GTH/CURB prices and session volume/amount from existing fields with PreMarket/AfterHours tags; cumulative totals remain independent. The unpublished nested push object is removed. HTTP snapshots and option-chain objects remain available.
- Option minute-bar requests can include GTH/CURB through the optional with_hour_trading parameter; existing calls retain the server default.
- News query client `NewsClient` with `get_stock_news` (per-symbol stock news, page-number pagination) and `get_market_news` (market highlights, `last_id` cursor pagination).

## 1.4.0 (2026-09-22)

### New

- Added support for specifying the quote type for assets and positions through `AssetQuoteType` (`ETH` / `RTH` / `OVERNIGHT`), enabling overnight valuation using overnight prices during US overnight trading sessions. Overnight trading sessions are available for US stocks only.
  - Query APIs: Added overloads with a trailing `AssetQuoteType` parameter to `get_prime_asset`, `get_prime_portfolio`, `get_asset`, `get_positions`, `get_position_list`, and `get_aggregate_assets`.
  - Subscription APIs: Added `subscribe_asset(account, AssetQuoteType)` and `subscribe_position(account, AssetQuoteType)` to `IPushClient`; added field 5, `assetQuoteType`, to the subscription message `Subscribe`.
  - All changes are implemented through new overloads. **Existing method signatures remain unchanged**: when no quote type is specified, request payloads remain exactly the same as in previous versions, and the server processes requests using `ETH` by default. New pure virtual functions are appended to the end of the `IPushClient` class, adding new slots only at the end of the vtable.

## 1.3.2 (2026-08-27)

### New

- Added the `amount` field to `RealtimeQuote` to support trade amount in real-time stock and cryptocurrency quotes; added a `SecType` overload to `get_quote_real_time` for real-time cryptocurrency quotes.

## 1.3.1 (2026-08-19)

### New

- HTTP K-line and current-timeline requests support cryptocurrency symbols through `SecType::CC`; K-line pagination propagates `sec_type`, and typed `KlineItem` results expose fractional `volume_decimal` parsed from `volumeDecimal`. Existing overloads remain available and omit `sec_type` as before.
- Added `markPrice`, `preMarkPrice`, `markTimestamp`, `midPrice`, `preMidPrice`, and `midTimestamp` fields to the `get_option_chain` response.

### Breaking

- ABI change: adding `KlineItem::volume_decimal` changes the exported structure layout. Rebuild applications and libraries against the updated SDK.
- Added `TradingSession::OverNight` and overnight-session support for `get_kline`, `get_quote_depth`, and the existing enum overload of `get_trade_tick`.

### Fixed

- Fixed `get_quote_overnight` to use the required API version 1.0.

## 1.3.0 (2026-07-24)

### New

- `OrderUtil::amount_order` — Place market orders by amount (e.g., fund subscriptions) without specifying the quantity.
- `OrderUtil::multi_leg_order` — Place multi-leg combination orders (e.g., options spreads), supporting `ContractLeg` to describe each leg.
- `OrderUtil::twap_order` / `vwap_order` — TWAP/VWAP algorithmic orders that split orders into smaller executions over a specified time interval.
- `OrderUtil::oca_brackets_order` — OCA take-profit/stop-loss combination orders. The remaining order is automatically canceled when either order is filled.
- `OrderUtil::add_profit_taker_order` / `add_stop_loss_order` / `add_stop_loss_limit_order` / `add_stop_loss_trail_order` / `add_brackets_order` — Attach additional take-profit/stop-loss orders to existing orders.
- Added combination order, algorithmic order, and take-profit/stop-loss related fields to `Order`. `place_order`, `modify_order`, and `preview_order` all support these fields.

### Fixed

- Fixed an issue where child orders submitted through `oca_brackets_order` were missing the account field, causing order placement to fail.

### Changed

- Optimized HTTP request performance by reducing redundant connection establishment.
- Set C++14 as the minimum build standard across all platforms, while supporting direct compilation and linking with C++17 user projects. Dependencies are pinned to Boost 1.86.0, Protobuf 5.28.3, and Abseil 20240722.0.

### Notes

- OCA combination orders and additional take-profit/stop-loss orders (such as `add_profit_taker_order`) do not support `preview_order`. Use `place_order` directly.

## 1.2.6 (2026-07-24)

### New

- `OrderUtil::iceberg_order` — Added iceberg order construction, supporting both basic parameters (`display_size`) and full parameters (`min_display_size`, `check_intervals`, `price_type`, `start_time`, `end_time`) through two overloads.
- `TradeClient::place_order` / `modify_order` support placing and modifying orders with iceberg order fields.

### Fixed

- Fixed incorrect capitalization in the `totalQuantityScale` / `filledQuantityScale` field names during order response parsing, which caused quantity precision fields (`total_quantity_scale` / `filled_quantity_scale`) to always be parsed as the default value 0 in scenarios such as fractional-share trading.

## 1.2.5 (2026-07-23)

### New

- Automatic token refresh: `ClientConfig::start_token_refresh` / `stop_token_refresh`, supporting custom refresh intervals and local file persistence.
- Added `server_url` / `server_public_key` fields to `tiger_openapi_config.properties` for specifying a custom gateway URL and the public key used for response signature verification.

### Fixed

- Fixed a potential crash when multiple threads write to logs concurrently.
- Fixed an issue where request exceptions were rethrown as generic `std::exception`, resulting in the loss of the original error information.

## 1.2.4 (2026-07-20)

### New

- `get_corporate_symbol_change(symbols, market, begin_date, end_date)` — Query stock symbol changes.
- `get_corporate_delisting(symbols, market, begin_date, end_date)` — Query delisting events.
- `get_corporate_ipo(symbols, market, begin_date, end_date)` — Query new stock listings.

### Breaking

- Changed the signature of `get_corporate_action()`: the original parameterless API now requires `symbols` (`value`), `market`, `action_type`, `begin_date`, and `end_date`.
  Existing callers must be updated as follows:
  ```cpp
  // before
  client.get_corporate_action();

  // after
  value symbols = value::array();
  symbols[0] = value::string(U("AAPL"));
  client.get_corporate_action(symbols, U("US"), U("dividend"), U("2024-01-01"), U("2024-12-31"));
  ```

## 1.2.2 (2026-05-07)

### New

- Added effective time type, order information update time, and order status update time fields to `OrderStatusData` push messages.

## 1.2.1 (2026-04-13)

### New

- Added support for both PKCS#8 (`private_key_pk8`) and PKCS#1 (`private_key_pk1`) private key formats, with PKCS#8 taking priority.
- `get_props_path()` now supports both full file paths (used directly) and directory paths (automatically appending the default filename).
- Demo now reads the configuration file from `~/.tigeropen/` by default.

## 1.2.0

### New

- Added options and futures market data query APIs, covering symbol lists, market depth, time-series data, options analytics, and futures historical dominant contracts.
- Added fund market data capabilities, supporting fund symbol lists, contracts, real-time quotes, and historical quotes.
- Added financial data APIs supporting currency and exchange rate queries.
- Extended market data queries with stock fundamentals, trading rankings, overnight quotes, broker holdings, and market scanner tags. Added language, security type, and other filtering parameters to multiple existing query APIs.
- Added trading capabilities including order preview, cross-account asset aggregation, fund transfer history and detail queries, inter-account position transfers, and transfer record queries.
- Added cryptocurrency market data subscriptions and heartbeat callbacks to long-connection push notifications, and added indicator parameters to popular ranking subscriptions.
- Added cryptocurrency-related data types and service type constants to support the new APIs.

## 1.1.0 (2025-08-08)

### New

- Added support for TBUS configuration.

## 1.0.4 (2025-05-12)

### Breaking

- Changed long-connection subscription requests from `bool` to `unsigned int`, representing the subscription request ID.

## 1.0.3 (2025-02-20)

- Added properties configuration support.
- Optimized logging configuration.
- Added kickout callback.

## 1.0.2 (2025-01-15)

### Fix

- Fixed long-connection DNS resolution issues.

## 1.0.1 (2025-01-02)

### Modify

- Changed Chinese comments to English comments.

## 1.0.0 (2024-11-28)

### New

- Added long-connection push support.

## 0.1.6 (2024-03-08)

### New

- Added `PriceUtil`, a utility for adjusting order prices based on tick size.

## 0.1.5 (2024-02-04)

### Modify

- Trading APIs now support `secret_key`.

## 0.1.0 (2023-02-15)

### New

- Beta release with support for trading and market data APIs