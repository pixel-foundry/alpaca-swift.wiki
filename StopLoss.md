# StopLoss

Additional parameters for stop-loss leg of advanced orders.

``` swift
public struct StopLoss: Codable, Hashable
```

## Inheritance

`Codable`, `Hashable`

## Initializers

### `init(stopPrice:limitPrice:)`

``` swift
public init(stopPrice: Money, limitPrice: Money? = nil)
```

## Properties

### `stopPrice`

Required for bracket orders.

``` swift
var stopPrice: Money
```

### `limitPrice`

The stop-loss order becomes a stop-limit order if specified.

``` swift
var limitPrice: Money?
```
