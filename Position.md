# Position

``` swift
public struct Position: Codable, Hashable
```

## Inheritance

`Codable`, `Hashable`

## Properties

### `assetId`

Asset ID.

``` swift
let assetId: String
```

### `symbol`

Symbol name of the asset.

``` swift
let symbol: String
```

### `exchange`

Exchange name of the asset.

``` swift
let exchange: String
```

### `assetClass`

Asset class name.

``` swift
let assetClass: AssetClass
```

### `avgEntryPrice`

Average entry price of the position.

``` swift
let avgEntryPrice: Money
```

### `qty`

The number of shares.

``` swift
let qty: Quantity
```

### `side`

``` swift
let side: PositionSide
```

### `marketValue`

Total dollar amount of the position.

``` swift
let marketValue: Money
```

### `costBasis`

Total cost basis in dollars.

``` swift
let costBasis: Money
```

### `unrealizedPl`

Unrealized profit/loss in dollars.

``` swift
let unrealizedPl: Money
```

### `unrealizedPlpc`

Unrealized profit/loss percent (by a factor of 1).

``` swift
let unrealizedPlpc: String
```

### `unrealizedIntradayPl`

Unrealized profit/loss in dollars for the day.

``` swift
let unrealizedIntradayPl: Money
```

### `unrealizedIntradayPlpc`

Unrealized profit/loss percent (by a factor of 1) for the day.

``` swift
let unrealizedIntradayPlpc: String
```

### `currentPrice`

Current asset price per share.

``` swift
let currentPrice: Money
```

### `lastdayPrice`

Last day’s asset price per share based on the closing value of the last trading day.

``` swift
let lastdayPrice: Money
```

### `changeToday`

Percent change from last day price (by a factor of 1).

``` swift
let changeToday: String
```
