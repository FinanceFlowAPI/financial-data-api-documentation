# Stock Index API - Real-Time and Historical Stock Index Data with FinanceFlowAPI

The **Stock Index API** from [FinanceFlowAPI](https://financeflowapi.com) provides real-time data and daily or monthly history for 84 global stock index benchmarks, such as the S&P 500, Dow Jones, Nasdaq 100, FTSE 100, DAX 40, Nikkei 225 and ASX200, including price changes, regional classification, and performance trends. Built for investors, analysts, and financial institutions, this API supports monitoring market trends and comparing returns against benchmarks. Integrate index data into your trading platforms or analytical tools.

[Sign up](https://financeflowapi.com/create-account/) to get started and explore the full API at [financeflowapi.com/api_documentation](https://financeflowapi.com/api_documentation). Product overview: [financeflowapi.com/stock_index](https://financeflowapi.com/stock_index).

## Base URL
```
https://financeflowapi.com/api/v1/
```
All Stock Index API endpoints follow this base URL.

## Endpoints

### 1. Supported Benchmark List
- **Endpoint**: `/index-catalog`
- **Description**: Retrieves the list of all 84 available stock index benchmarks, including major indices like the S&P 500 (`us500`), Dow Jones (`us30`), Nasdaq 100 (`us100`), FTSE 100 (`gb100`), DAX 40 (`de40`), and Nikkei 225 (`jp225`).

#### Request Parameters
- `api_key` (string, required): Your unique API key. [Get yours](https://financeflowapi.com/create-account/).

#### Request Example
```
GET https://financeflowapi.com/api/v1/index-catalog?api_key=YOUR_API_KEY
```

#### Response Example
```json
{
    "success": true,
    "code": 200,
    "message": "OK",
    "meta": {
        "timestamp": 1796078173,
        "request_id": "6b0dfa5d77757"
    },
    "data": [
        {"benchmark": "adx general"},
        {"benchmark": "asx200"},
        {"benchmark": "athens general"},
        {"benchmark": "atx"},
        ...
    ]
}
```

Some codes contain spaces (`bist 100`, `nifty 50`). In requests, case does not matter and `_` can be used instead of a space: `bist_100`.

### 2. Stock Index Spot Data
- **Endpoint**: `/index-spot`
- **Description**: Retrieves real-time stock index data for a specified country or benchmark, including current price, daily change, and performance metrics.

#### Request Parameters
- `api_key` (string, required): Your unique API key.
- `country` (string, optional): The country for which to retrieve index data (e.g., `Germany`, `United_States`). Returns every index of that country.
- `benchmark` (string, optional): The specific benchmark to retrieve (e.g., `de40`). Use either `country` or `benchmark`, not both.

#### Request Examples
**By Country**:
```
GET https://financeflowapi.com/api/v1/index-spot?api_key=YOUR_API_KEY&country=germany
```
**By Benchmark**:
```
GET https://financeflowapi.com/api/v1/index-spot?api_key=YOUR_API_KEY&benchmark=de40
```

#### Response Example
```json
{
    "success": true,
    "code": 200,
    "message": "OK",
    "meta": {
        "timestamp": 1796078182,
        "request_id": "6b0dfa6698fd5"
    },
    "data": {
        "benchmark": "de40",
        "country": "Germany",
        "region": "europe",
        "price": "25373.68",
        "daily_change": "-67.560",
        "daily_change_percent": "-0.266%",
        "monthly_change_percent": "-1.722%",
        "yearly_change_percent": "7.564%",
        "last_updated": "2026-11-30T17:00:00"
    }
}
```

Notes:
- With `benchmark`, `data` is one object. With `country`, `data` is an array with every index of that country.
- `price` and the change fields are returned as strings, not numeric JSON values.
- `region` is one of `america`, `europe`, `asia`, `africa`, `australia`.

### 3. Historical Stock Index Data
- **Endpoint**: `/index-history`
- **Description**: Retrieves daily or monthly closing values of an index over a period (max 60 days of daily or 60 months of monthly data per request), newest first, with the change against the previous record.

#### Request Parameters
- `api_key` (string, required): Your unique API key.
- `benchmark` (string, required): Index code from `/index-catalog` (e.g., `us500`, `de40`, `bist_100`).
- `interval` (string, optional): `1d` (daily, default) or `1m` (monthly). `day` and `month` are also accepted.
- `date_from` (string, optional): Start date (`YYYY-MM-DD`), inclusive.
- `date_to` (string, optional): End date (`YYYY-MM-DD`), inclusive. Pass both dates or neither; the range must not exceed 60 days for `1d` or 60 months for `1m`. Without dates, the last month (`1d`) or the last year (`1m`) is returned.

#### Request Example
```
GET https://financeflowapi.com/api/v1/index-history?api_key=YOUR_API_KEY&benchmark=us500&interval=1d&date_from=2026-11-01&date_to=2026-11-30
```

#### Response Example
```json
{
    "success": true,
    "code": 200,
    "message": "OK",
    "meta": {
        "timestamp": 1796079015,
        "request_id": "6b0dfda7ea2c7"
    },
    "data": [
        {"date": "2026-11-30", "price": 7344.73, "change": 47.24, "change_percent": 0.647},
        {"date": "2026-11-27", "price": 7297.49, "change": 114.71, "change_percent": 1.597},
        ...
    ]
}
```

Notes:
- `change` and `change_percent` are calculated against the previous record: day-over-day for `1d`, month-over-month for `1m`. `change_percent` has no `%` sign.
- Values are JSON numbers (unlike `/index-spot`).
- The record for the current trading day is preliminary and may change until the market closes.
- History depth varies by index: for some indices daily data starts in 1928 and monthly data in 1896, others cover about the last 10-20 years. Your plan's historical data period applies.
- Future dates are rejected; passing only one of `date_from`/`date_to` returns `400`.

## Errors
- `400`: missing or conflicting parameters, invalid `interval`, invalid date format, date range over 60 days (`1d`) or 60 months (`1m`), future dates, or dates outside your plan's history period.
- `403`: invalid or expired API key, or the endpoint is not included in your plan.
- `404`: unknown `benchmark` or `country`, or no data for the requested period.
- `429`: per-minute rate limit exceeded.

## Why Choose FinanceFlowAPI?
- **Global Index Coverage**: Access data on stock indices from Europe, Asia, the Americas, Africa and Oceania.
- **History Included**: Daily and monthly index history with the same API key.
- **Affordable Plans**: Start with our [Test plan](https://financeflowapi.com/create-account/) ($5/month, 200 requests) or upgrade to Standard ($25/month) or Premium ($50/month) for more data.
- **Clear Documentation**: [Documentation](https://financeflowapi.com/api_documentation/) with code samples for every endpoint.
- **Future-Proof**: Upcoming endpoints include SEC data.

## Get Started
1. [Sign up](https://financeflowapi.com/create-account/) to get your API key.
2. Explore the [Stock Index API documentation](https://financeflowapi.com/api_documentation/) or this repository for details.
3. Test the endpoints with our Test plan or unlock full access with a paid plan.

Star this repository to support FinanceFlowAPI and stay updated on new features! For questions, open an [issue](https://github.com/FinanceFlowAPI/financial-data-api-documentation/issues) or contact [support@financeflowapi.com](mailto:support@financeflowapi.com).

---
*FinanceFlowAPI: Empowering fintech with real-time and historical financial data.*
