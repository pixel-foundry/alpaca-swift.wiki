# Calendar

``` swift
public struct Calendar: Encodable, Hashable
```

## Inheritance

`Decodable`, `Encodable`, `Hashable`

## Initializers

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Properties

### `date`

Year, month, and day components for the given market calendar day.

``` swift
let date: DateComponents
```

### `open`

The full date object for market open time. Precision only to the minute.

``` swift
let open: Date
```

### `close`

The full date object for market close time. Precision only to the minute.

``` swift
let close: Date
```

### `timeZone`

``` swift
let timeZone: TimeZone?
```

### `locale`

``` swift
let locale: Locale
```

### `marketDayFormatter`

``` swift
let marketDayFormatter: DateFormatter
```

### `marketTimeFormatter`

``` swift
let marketTimeFormatter: DateFormatter
```

### `calendar`

``` swift
let calendar: Foundation.Calendar
```
