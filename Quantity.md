# Quantity

Quantity is a type wrapper for integers that interfaces more cleanly with Alpaca’s API.

``` swift
public struct Quantity: Hashable
```

Alpaca sometimes returns strings and sometimes numbers for quantity values.
This type properly decodes from JSON in either case.

## Inheritance

`AdditiveArithmetic`, `Codable`, `Comparable`, `CustomDebugStringConvertible`, `CustomStringConvertible`, `ExpressibleByIntegerLiteral`, `Hashable`, `Numeric`

## Initializers

### `init(_:)`

``` swift
init(_ value: Int)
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
var value: Int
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
var magnitude: Quantity
```

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```

### `<(lhs:rhs:)`

``` swift
public static func <(lhs: Quantity, rhs: Quantity) -> Bool
```

### `+(lhs:rhs:)`

``` swift
public static func +(lhs: Quantity, rhs: Quantity) -> Quantity
```

### `-(lhs:rhs:)`

``` swift
public static func -(lhs: Quantity, rhs: Quantity) -> Quantity
```

### `*(lhs:rhs:)`

``` swift
public static func *(lhs: Quantity, rhs: Quantity) -> Quantity
```

### `/(lhs:rhs:)`

``` swift
public static func /(lhs: Quantity, rhs: Quantity) -> Quantity
```

### `*=(lhs:rhs:)`

``` swift
public static func *=(lhs: inout Quantity, rhs: Quantity)
```

### `/=(lhs:rhs:)`

``` swift
public static func /=(lhs: inout Quantity, rhs: Quantity)
```

### `%(lhs:rhs:)`

``` swift
public static func %(lhs: inout Quantity, rhs: Quantity) -> Quantity
```
