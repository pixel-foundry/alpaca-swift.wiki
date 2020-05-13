# Order

``` swift
public struct Order: Codable, Hashable
```

## Inheritance

`Codable`, `Hashable`

## Properties

### `id`

``` swift
let id: String
```

### `clientOrderId`

Client unique order ID.

``` swift
let clientOrderId: String
```

### `createdAt`

``` swift
let createdAt: Date
```

### `updatedAt`

``` swift
let updatedAt: Date?
```

### `submittedAt`

``` swift
let submittedAt: Date?
```

### `filledAt`

``` swift
let filledAt: Date?
```

### `expiredAt`

``` swift
let expiredAt: Date?
```

### `canceledAt`

``` swift
let canceledAt: Date?
```

### `failedAt`

``` swift
let failedAt: Date?
```

### `replacedAt`

``` swift
let replacedAt: Date?
```

### `replacedBy`

The order ID that this order was replaced by.

``` swift
let replacedBy: String?
```

### `replaces`

The order ID that this order replaces.

``` swift
let replaces: String?
```

### `assetId`

``` swift
let assetId: String
```

### `symbol`

Asset symbol.

``` swift
let symbol: String
```

### `assetClass`

``` swift
let assetClass: AssetClass
```

### `qty`

Ordered quantity.

``` swift
let qty: Quantity
```

### `filledQty`

Filled quantity.

``` swift
let filledQty: Quantity
```

### `type`

``` swift
let type: OrderType
```

### `side`

``` swift
let side: OrderSide
```

### `timeInForce`

``` swift
let timeInForce: TimeInForce
```

### `limitPrice`

``` swift
let limitPrice: Money?
```

### `stopPrice`

``` swift
let stopPrice: Money?
```

### `filledAvgPrice`

``` swift
let filledAvgPrice: Money?
```

### `status`

``` swift
let status: OrderStatus
```

### `extendedHours`

If true, eligible for execution outside regular trading hours.

``` swift
let extendedHours: Bool
```

### `legs`

When querying non-simple `OrderClass` orders in a nested style,
an array of Order entities associated with this order. Otherwise, null.

``` swift
let legs: [Order]?
```
