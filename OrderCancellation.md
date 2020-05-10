# OrderCancellation

``` swift
public struct OrderCancellation: Codable, Hashable
```

## Inheritance

`Codable`, `Hashable`

## Properties

### `id`

Order ID of the cancelled order.

``` swift
let id: String
```

### `status`

`200` if the order was successfully cancelled.
`500` if the server failed to cancel the order.

``` swift
let status: Int
```

### `body`

The order model.

``` swift
let body: Order?
```
