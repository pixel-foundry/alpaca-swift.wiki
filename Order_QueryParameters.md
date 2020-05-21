# Order.QueryParameters

``` swift
struct QueryParameters: QueryParameter, Hashable
```

## Inheritance

`Hashable`, [`QueryParameter`](/QueryParameter)

## Initializers

### `init(status:limit:after:until:direction:nested:)`

``` swift
public init(status: OrderStatusFilter? = nil, limit: Quantity? = nil, after: Date? = nil, until: Date? = nil, direction: Direction? = nil, nested: Bool? = nil)
```

## Properties

### `status`

``` swift
let status: OrderStatusFilter?
```

### `limit`

The maximum number of orders in response. Defaults to 50 and max is 500.

``` swift
let limit: Quantity?
```

### `after`

The response will include only ones submitted after this timestamp (exclusive.)

``` swift
let after: Date?
```

### `until`

The response will include only ones submitted until this timestamp (exclusive.)

``` swift
let until: Date?
```

### `direction`

``` swift
let direction: Direction?
```

### `nested`

If true, the result will roll up multi-leg orders under the legs field of primary order.

``` swift
let nested: Bool?
```
