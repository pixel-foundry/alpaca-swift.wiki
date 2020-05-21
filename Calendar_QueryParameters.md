# Calendar.QueryParameters

``` swift
struct QueryParameters: QueryParameter, Hashable
```

## Inheritance

`Hashable`, [`QueryParameter`](/QueryParameter)

## Initializers

### `init(start:end:)`

``` swift
public init(start: Date? = nil, end: Date? = nil)
```

## Properties

### `start`

The first date to retrieve data for (inclusive).

``` swift
let start: Date?
```

### `end`

The last date to retrieve data for (inclusive).

``` swift
let end: Date?
```
