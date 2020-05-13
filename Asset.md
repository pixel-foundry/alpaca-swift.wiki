# Asset

``` swift
public struct Asset: Codable, Hashable
```

## Inheritance

`Codable`, `Hashable`

## Properties

### `id`

Asset ID.

``` swift
let id: String
```

### `` `class` ``

Asset class, “us\_equity”

``` swift
let `class`: AssetClass
```

### `exchange`

``` swift
let exchange: Exchange
```

### `symbol`

``` swift
let symbol: String
```

### `status`

``` swift
let status: AssetStatus
```

### `tradable`

Asset is tradable on Alpaca or not.

``` swift
let tradable: Bool
```

### `marginable`

Asset is marginable or not.

``` swift
let marginable: Bool
```

### `shortable`

Asset is shortable or not.

``` swift
let shortable: Bool
```

### `easyToBorrow`

Asset is easy-to-borrow or not (filtering for `easyToBorrow` = True is the
best way to check whether the name is currently available to short at Alpaca).

``` swift
let easyToBorrow: Bool
```
