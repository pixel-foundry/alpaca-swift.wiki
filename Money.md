# Money

Money is a precise representation of a currency value.

``` swift
public struct Money: Hashable
```

For even dollar amounts, you can initialize this type with an integer literal:

``` swift
let price: Money = 100
```

For dollars and cents, use the string literal initializer instead:

``` swift
let price: Money = "100.12"
```

Swift’s `Decimal` type loses precision when initialized via a float literal and encoding to JSON.
See [this discussion](https://forums.swift.org/t/fix-decimal-for-swift-5-2/29893) for more details.
Enforcing the use of the string literal initializer ensures complete precision when dealing with money values.

## Inheritance

`AdditiveArithmetic`, `Codable`, `Comparable`, `CustomDebugStringConvertible`, `CustomStringConvertible`, `ExpressibleByIntegerLiteral`, `ExpressibleByStringLiteral`, `Hashable`, `Numeric`

## Initializers

### `init(_:)`

``` swift
init(_ value: Decimal)
```

### `init(stringLiteral:)`

``` swift
public init(stringLiteral value: String)
```

### `init(integerLiteral:)`

``` swift
public init(integerLiteral value: Int)
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

### `init?(exactly:)`

``` swift
public init?<T>(exactly source: T) where T: BinaryInteger
```

## Properties

### `value`

``` swift
let value: Decimal
```

### `description`

``` swift
var description: String
```

### `debugDescription`

``` swift
var debugDescription: String
```

### `magnitude`

``` swift
var magnitude: Money
```

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```

### `<(lhs:rhs:)`

``` swift
public static func <(lhs: Money, rhs: Money) -> Bool
```

### `+(lhs:rhs:)`

``` swift
public static func +(lhs: Money, rhs: Money) -> Money
```

### `-(lhs:rhs:)`

``` swift
public static func -(lhs: Money, rhs: Money) -> Money
```

### `*(lhs:rhs:)`

``` swift
public static func *(lhs: Money, rhs: Money) -> Money
```

### `/(lhs:rhs:)`

``` swift
public static func /(lhs: Money, rhs: Money) -> Money
```

### `*=(lhs:rhs:)`

``` swift
public static func *=(lhs: inout Money, rhs: Money)
```

### `/=(lhs:rhs:)`

``` swift
public static func /=(lhs: inout Money, rhs: Money)
```
