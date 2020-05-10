# OrderRequest

``` swift
public struct OrderRequest: Codable, Hashable
```

## Inheritance

`Codable`, `Hashable`

## Initializers

### `init(symbol:qty:side:type:timeInForce:limitPrice:stopPrice:extendedHours:clientOrderID:orderClass:takeProfit:stopLoss:)`

``` swift
public init(symbol: String, qty: Quantity, side: OrderSide, type: OrderType, timeInForce: TimeInForce, limitPrice: Money? = nil, stopPrice: Money? = nil, extendedHours: Bool = false, clientOrderID: String? = nil, orderClass: OrderClass? = nil, takeProfit: TakeProfit? = nil, stopLoss: StopLoss? = nil)
```

## Properties

### `symbol`

Symbol or asset ID to identify the asset to trade.

``` swift
var symbol: String
```

### `qty`

Number of shares to trade.

``` swift
var qty: Quantity
```

### `side`

``` swift
var side: OrderSide
```

### `type`

``` swift
var type: OrderType
```

### `timeInForce`

``` swift
var timeInForce: TimeInForce
```

### `limitPrice`

Required if type is `limit` or `stopLimit`

``` swift
var limitPrice: Money?
```

### `stopPrice`

Required if type is `stop` or `stopLimit`

``` swift
var stopPrice: Money?
```

### `extendedHours`

If true, order will be eligible to execute in premarket/afterhours.

``` swift
var extendedHours
```

Only works with type `limit` and time in force `day`.

### `clientOrderID`

A unique identifier for the order. Automatically generated if not sent. 48 characters or less.

``` swift
var clientOrderID: String?
```

### `orderClass`

``` swift
var orderClass: OrderClass?
```

### `takeProfit`

``` swift
var takeProfit: TakeProfit?
```

### `stopLoss`

``` swift
var stopLoss: StopLoss?
```
