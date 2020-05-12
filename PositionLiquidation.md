# PositionLiquidation

``` swift
public struct PositionLiquidation: Codable, Hashable
```

## Inheritance

`Codable`, `Hashable`

## Properties

### `status`

`200` if the position was successfully liquidated.
`500` if the server failed to liquidate the position.

``` swift
let status: Int
```

### `body`

The position model.

``` swift
let body: Position?
```
