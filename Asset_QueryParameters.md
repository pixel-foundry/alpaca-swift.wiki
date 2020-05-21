# Asset.QueryParameters

``` swift
struct QueryParameters: QueryParameter, Hashable
```

## Inheritance

`Hashable`, [`QueryParameter`](/QueryParameter)

## Initializers

### `init(status:assetClass:)`

``` swift
public init(status: AssetStatus? = nil, assetClass: AssetClass? = nil)
```

## Properties

### `status`

e.g. `active`. By default, all statuses are included.

``` swift
let status: AssetStatus?
```

### `assetClass`

Defaults to `usEquity`.

``` swift
let assetClass: AssetClass?
```
