# TakeProfit

Additional parameters for take-profit leg of advanced orders.

``` swift
public struct TakeProfit: Codable, Hashable
```

## Inheritance

`Codable`, `Hashable`

## Initializers

### `init(limitPrice:)`

``` swift
public init(limitPrice: Money)
```

## Properties

### `limitPrice`

Required for bracket orders.

``` swift
var limitPrice: Money
```
