# PositionLiquidation

``` swift
public struct PositionLiquidation: Codable, Hashable
```

## Inheritance

`Codable`, `Hashable`

## Properties

### `symbol`

Asset symbol.

``` swift
let symbol: String
```

### `status`

`200` if the position was successfully liquidated.
`500` if the server failed to liquidate the position.

``` swift
let status: Int
```

### `body`

The market order that liquidated the position.

``` swift
let body: Order?
```
