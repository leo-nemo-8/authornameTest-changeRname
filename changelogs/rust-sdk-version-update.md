---
title: Rust SDK Version Update
author: Leonardo Nemo(test)
hidden: false
published_at: '2026-11-15T10:41:00.000Z'
type: added
---
## \[0.7.1] - 2026-12-01

### New

- OrderTransactionsRequest now supports since_date / to_date (yyyyMMdd) date filtering. start_date / end_date are now marked #\[deprecated] and will be removed in a future version; use since_date / to_date instead.

## \[0.6.0] - 2026-11-16

### New

- US option snapshots and option chains support GTH/CURB extended-session quotes and independent cumulative volume and turnover.
- Protobuf option callbacks provide current-session prices, volume, and turnover through existing fields, with GTH/CURB session tags and cumulative totals.
- Option minute-bar requests support the `with_hour_trading` parameter to include or exclude extended-session data.

## 0.5.13 (2026-11-11)

### New

- News query client `NewsClient` with `get_stock_news` (per-symbol stock news, page-number pagination) and `get_market_news` (market highlights, `last_id` cursor pagination).

## 0.5.0 (2026-07-07)

### Breaking

- `QuoteClient` / `TradeClient` constructor change: new `from_config(config)` constructor added — no need to manually create `HttpClient`.
- Multi-symbol support for quote APIs: `get_kline`, `get_option_expiration`, `get_option_kline` parameters changed from `&str` to `&[&str]`; `get_option_chain` changed to `&[(&str, &str)]`.
- `BarsByPageRequest.symbol` changed to `symbols: Option<Vec<String>>`.

### New

- `call_*` methods are now `pub` and can be used directly for custom requests.

## 0.4.4 (2026-07-03)

### Fixed

- Fixed institutional account 403 error in `trade_example` caused by missing `secret_key` usage.

## 0.4.3 (2026-06-24)

### New

- Added iceberg order support with basic and full parameter constructors.
- Added `TradeClient::preview_order()` for order preview before placement.

## 0.4.2 (2026-06-09)

### New

- Added 5 option exercise methods: check, submit, cancel, query positions and records.
- Added `secret_key` support for institutional accounts, auto-injected in option exercise methods.

### Fixed

- Fixed error message loss in decode fallback path.

## 0.4.1 (2026-05-25)

### New

- Added token auto-refresh with custom read/write callbacks and manual refresh control.

### Fixed

- Fixed push callback deadlock, various response model field parsing issues, futures tick and funding history deserialization.

## 0.4.0 (2026-05-09)

### New

- Full API coverage aligned with Python/Java/Go/TypeScript SDKs: trade, quote, funds, futures, options, financials, and push.

### Breaking

- Multiple trade and quote methods migrated to Request struct parameters. `OrderStatus` enum aligned with Java SDK.