# Alpaca.Key

API key for interacting with Alpaca’s trade API.

``` swift
struct Key
```

## Initializers

### `init(key:secret:)`

To interact with Alpaca’s trade API, sign up for a account
and obtain API key pairs from the [Alpaca dashboard](https://app.alpaca.markets/brokerage/dashboard/overview).

``` swift
public init(key: String, secret: String)
```

#### Parameters

  - key: - key: API key ID
  - secret: - secret: Secret key

## Properties

### `key`

``` swift
let key: String
```

### `secret`

``` swift
let secret: String
```

### `headerFields`

``` swift
var headerFields: [String: String]
```

## Methods

### `authenticate(request:)`

``` swift
func authenticate(request: inout URLRequest)
```
