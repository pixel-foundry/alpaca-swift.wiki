# AlpacaAPI.Path

``` swift
public enum Path
```

## Enumeration Cases

### `account`

``` swift
case account
```

### `orders`

``` swift
case orders(: String?)
```

### `ordersByClientID`

``` swift
case ordersByClientID(: String)
```

### `placeOrder`

``` swift
case placeOrder(: OrderRequest)
```

### `replaceOrder`

``` swift
case replaceOrder(: (id: String, order: OrderRequest))
```

### `cancelOrder`

``` swift
case cancelOrder(: String)
```

### `cancelAllOrders`

``` swift
case cancelAllOrders
```

### `closePositions`

``` swift
case closePositions
```

### `positions`

``` swift
case positions
```

### `position`

``` swift
case position(: String)
```

### `closePosition`

``` swift
case closePosition(: String)
```

### `assets`

``` swift
case assets
```

### `asset`

``` swift
case asset(symbol: String)
```

### `calendar`

``` swift
case calendar
```

### `clock`

``` swift
case clock
```

## Properties

### `method`

``` swift
var method: String
```

### `value`

``` swift
var value: String
```

## Methods

### `request(endpoint:version:)`

``` swift
func request(endpoint: URL, version: Alpaca.Version) -> URLRequest
```

### `encodeBody(to:)`

``` swift
func encodeBody(to request: inout URLRequest)
```

### `path(_:)`

``` swift
func path(_ version: Alpaca.Version) -> String
```
