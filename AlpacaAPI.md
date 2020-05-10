# AlpacaAPI

``` swift
public final class AlpacaAPI
```

## Initializers

### `init(configuration:mode:version:key:)`

``` swift
init(configuration: URLSessionConfiguration, mode: Alpaca.Mode, version: Alpaca.Version, key: Alpaca.Key)
```

## Properties

### `configuration`

``` swift
let configuration: URLSessionConfiguration
```

### `mode`

``` swift
let mode: Alpaca.Mode
```

### `version`

``` swift
let version: Alpaca.Version
```

### `key`

``` swift
let key: Alpaca.Key
```

### `endpoint`

``` swift
var endpoint: URL
```

### `decoder`

``` swift
var decoder: JSONDecoder
```

### `encoder`

``` swift
var encoder: JSONEncoder
```

### `session`

``` swift
var session: URLSession
```

## Methods

### `cancellableDataTask(for:_:)`

``` swift
func cancellableDataTask<T: Codable>(for request: URLRequest, _ completion: @escaping (Result<T, Error>) -> Void) -> Cancel
```
