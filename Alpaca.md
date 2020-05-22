# Alpaca

Swift API client for Alpaca’s trade API.
Contribute on [GitHub](https://github.com/pixel-foundry/alpaca-swift).

``` swift
public final class Alpaca
```

## Initializers

### `init(sessionConfiguration:mode:version:key:)`

``` swift
public init(sessionConfiguration: URLSessionConfiguration = .default, mode: Mode = .paper, version: Version = .v2, key: Key)
```

## Properties

### `account`

<dl>
<dt><code>canImport(Combine)</code></dt>
<dd>

The account API serves important information related to an account, including account status,
funds available for trade, funds available for withdrawal,
and various flags relevant to an account’s ability to trade.

``` swift
var account: AnyPublisher<Account, Error>
```

</dd>
</dl>

### `cancelAllOrders`

<dl>
<dt><code>canImport(Combine)</code></dt>
<dd>

Attempts to cancel all open orders.

``` swift
var cancelAllOrders: AnyPublisher<[OrderCancellation], Error>
```

A response will be provided for each order that is attempted to be cancelled.
If an order is no longer cancelable, the server will respond with status 500 and reject the request.

</dd>
</dl>

### `positions`

<dl>
<dt><code>canImport(Combine)</code></dt>
<dd>

Retrieves a list of the account’s open positions.

``` swift
var positions: AnyPublisher<[Position], Error>
```

</dd>
</dl>

### `closeAllPositions`

<dl>
<dt><code>canImport(Combine)</code></dt>
<dd>

Closes (liquidates) all of the account’s open long and short positions.
A response will be provided for each order that is attempted to be cancelled.
If an order is no longer cancelable, the server will respond with status 500 and reject the request.

``` swift
var closeAllPositions: AnyPublisher<[PositionLiquidation], Error>
```

</dd>
</dl>

### `clock`

<dl>
<dt><code>canImport(Combine)</code></dt>
<dd>

The clock API serves the current market timestamp, whether or not the market is currently open,
as well as the times of the next market open and close.

``` swift
var clock: AnyPublisher<Clock, Error>
```

</dd>
</dl>

### `api`

``` swift
let api: AlpacaAPI
```

## Methods

### `orders(queryParameters:)`

<dl>
<dt><code>canImport(Combine)</code></dt>
<dd>

Retrieves a list of orders for the account, filtered by the supplied query parameters.

``` swift
func orders(queryParameters: Order.QueryParameters? = nil) -> AnyPublisher<[Order], Error>
```

</dd>
</dl>

### `order(id:)`

<dl>
<dt><code>canImport(Combine)</code></dt>
<dd>

Retrieves a single order for the given order ID.

``` swift
func order(id: String) -> AnyPublisher<Order, Error>
```

</dd>
</dl>

### `order(clientID:)`

<dl>
<dt><code>canImport(Combine)</code></dt>
<dd>

Retrieves a single order for the given client order ID.

``` swift
func order(clientID: String) -> AnyPublisher<Order, Error>
```

</dd>
</dl>

### `place(order:)`

<dl>
<dt><code>canImport(Combine)</code></dt>
<dd>

Places a new order for the given account.

``` swift
func place(order: OrderRequest) -> AnyPublisher<Order, Error>
```

An order request may be rejected if the account is not authorized for trading,
or if the tradable balance is insufficient to fill the order.

</dd>
</dl>

### `replace(order:with:)`

<dl>
<dt><code>canImport(Combine)</code></dt>
<dd>

Replaces a single order with updated parameters.
Each parameter overrides the corresponding attribute of the existing order.

``` swift
func replace(order id: String, with order: OrderRequest) -> AnyPublisher<Order, Error>
```

A success return code from a replaced order does NOT guarantee the existing open order has been replaced.
If the existing open order is filled before the replacing (new) order reaches the execution venue,
the replacing (new) order is rejected, and these events are sent in the trade\_updates stream channel.
While an order is being replaced, buying power is reduced by the larger of the two orders that have been placed
(the old order being replaced, and the newly placed order to replace it).
If you are replacing a buy entry order with a higher limit price than the original order,
the buying power is calculated based on the newly placed order.
If you are replacing it with a lower limit price, the buying power is calculated based on the old order.

</dd>
</dl>

### `cancelOrder(id:)`

<dl>
<dt><code>canImport(Combine)</code></dt>
<dd>

Attempts to cancel an open order.

``` swift
func cancelOrder(id: String) -> AnyPublisher<String, Error>
```

If the order is no longer cancelable (example: status=`orderFilled`),
the server will respond with status 422, and reject the request.

</dd>
</dl>

### `position(symbol:)`

<dl>
<dt><code>canImport(Combine)</code></dt>
<dd>

Retrieves the account’s open position for the given `symbol`.

``` swift
func position(symbol: String) -> AnyPublisher<Position, Error>
```

</dd>
</dl>

### `closePosition(symbol:)`

<dl>
<dt><code>canImport(Combine)</code></dt>
<dd>

Closes (liquidates) the account’s open position for the given `symbol`. Works for both long and short positions.

``` swift
func closePosition(symbol: String) -> AnyPublisher<Order, Error>
```

</dd>
</dl>

### `assets(queryParameters:)`

<dl>
<dt><code>canImport(Combine)</code></dt>
<dd>

The assets API serves as the master list of assets available for trade and data consumption from Alpaca.

``` swift
func assets(queryParameters: Asset.QueryParameters? = nil) -> AnyPublisher<[Asset], Error>
```

Assets are sorted by asset class, exchange and symbol.
Some assets are only available for data consumption via Polygon, and are not tradable with Alpaca.
These assets will be marked with the flag `tradable`=`false`.

</dd>
</dl>

### `asset(symbol:)`

<dl>
<dt><code>canImport(Combine)</code></dt>
<dd>

Get an asset for the given symbol (or asset ID).

``` swift
func asset(symbol: String) -> AnyPublisher<Asset, Error>
```

</dd>
</dl>

### `calendar(queryParameters:)`

<dl>
<dt><code>canImport(Combine)</code></dt>
<dd>

The calendar API serves the full list of market days from 1970 to 2029.
It can also be queried by specifying a start and/or end time to narrow down the results.

``` swift
func calendar(queryParameters: Calendar.QueryParameters? = nil) -> AnyPublisher<[Calendar], Error>
```

</dd>
</dl>

### `account(_:)`

The account API serves important information related to an account, including account status,
funds available for trade, funds available for withdrawal,
and various flags relevant to an account’s ability to trade.

``` swift
@discardableResult public func account(_ completion: @escaping (Result<Account, Error>) -> Void) -> Cancel
```

### `orders(queryParameters:_:)`

Retrieves a list of orders for the account, filtered by the supplied query parameters.

``` swift
@discardableResult public func orders(queryParameters: Order.QueryParameters? = nil, _ completion: @escaping (Result<[Order], Error>) -> Void) -> Cancel
```

### `order(id:_:)`

Retrieves a single order for the given order ID.

``` swift
@discardableResult public func order(id: String, _ completion: @escaping (Result<Order, Error>) -> Void) -> Cancel
```

### `order(clientID:_:)`

Retrieves a single order for the given client order ID.

``` swift
@discardableResult public func order(clientID: String, _ completion: @escaping (Result<Order, Error>) -> Void) -> Cancel
```

### `place(order:_:)`

Places a new order for the given account.

``` swift
@discardableResult public func place(order: OrderRequest, _ completion: @escaping (Result<Order, Error>) -> Void) -> Cancel
```

An order request may be rejected if the account is not authorized for trading,
or if the tradable balance is insufficient to fill the order.

### `replace(order:with:_:)`

Replaces a single order with updated parameters.
Each parameter overrides the corresponding attribute of the existing order.

``` swift
@discardableResult public func replace(order id: String, with order: OrderRequest, _ completion: @escaping (Result<Order, Error>) -> Void) -> Cancel
```

A success return code from a replaced order does NOT guarantee the existing open order has been replaced.
If the existing open order is filled before the replacing (new) order reaches the execution venue,
the replacing (new) order is rejected, and these events are sent in the trade\_updates stream channel.
While an order is being replaced, buying power is reduced by the larger of the two orders that have been placed
(the old order being replaced, and the newly placed order to replace it).
If you are replacing a buy entry order with a higher limit price than the original order,
the buying power is calculated based on the newly placed order.
If you are replacing it with a lower limit price, the buying power is calculated based on the old order.

### `cancelOrder(id:_:)`

Attempts to cancel an open order.

``` swift
@discardableResult public func cancelOrder(id: String, _ completion: @escaping (Result<String, Error>) -> Void) -> Cancel
```

If the order is no longer cancelable (example: status=`orderFilled`),
the server will respond with status 422, and reject the request.

### `cancelAllOrders(_:)`

Attempts to cancel all open orders.

``` swift
@discardableResult public func cancelAllOrders(_ completion: @escaping (Result<[OrderCancellation], Error>) -> Void) -> Cancel
```

A response will be provided for each order that is attempted to be cancelled.
If an order is no longer cancelable, the server will respond with status 500 and reject the request.

### `positions(_:)`

Retrieves a list of the account’s open positions.

``` swift
@discardableResult public func positions(_ completion: @escaping (Result<[Position], Error>) -> Void) -> Cancel
```

### `position(symbol:_:)`

Retrieves the account’s open position for the given `symbol`.

``` swift
@discardableResult public func position(symbol: String, _ completion: @escaping (Result<Position, Error>) -> Void) -> Cancel
```

### `closeAllPositions(_:)`

Closes (liquidates) all of the account’s open long and short positions.
A response will be provided for each order that is attempted to be cancelled.
If an order is no longer cancelable, the server will respond with status 500 and reject the request.

``` swift
@discardableResult public func closeAllPositions(_ completion: @escaping (Result<[PositionLiquidation], Error>) -> Void) -> Cancel
```

### `closePosition(symbol:_:)`

Closes (liquidates) the account’s open position for the given `symbol`. Works for both long and short positions.

``` swift
@discardableResult public func closePosition(symbol: String, _ completion: @escaping (Result<Order, Error>) -> Void) -> Cancel
```

### `assets(queryParameters:_:)`

The assets API serves as the master list of assets available for trade and data consumption from Alpaca.

``` swift
@discardableResult public func assets(queryParameters: Asset.QueryParameters? = nil, _ completion: @escaping (Result<[Asset], Error>) -> Void) -> Cancel
```

Assets are sorted by asset class, exchange and symbol.
Some assets are only available for data consumption via Polygon, and are not tradable with Alpaca.
These assets will be marked with the flag `tradable`=`false`.

### `asset(symbol:_:)`

Get an asset for the given symbol (or asset ID).

``` swift
@discardableResult public func asset(symbol: String, _ completion: @escaping (Result<Asset, Error>) -> Void) -> Cancel
```

### `calendar(queryParameters:_:)`

The calendar API serves the full list of market days from 1970 to 2029.
It can also be queried by specifying a start and/or end time to narrow down the results.

``` swift
@discardableResult public func calendar(queryParameters: Calendar.QueryParameters? = nil, _ completion: @escaping (Result<[Calendar], Error>) -> Void) -> Cancel
```

### `clock(_:)`

The clock API serves the current market timestamp, whether or not the market is currently open,
as well as the times of the next market open and close.

``` swift
@discardableResult public func clock(_ completion: @escaping (Result<Clock, Error>) -> Void) -> Cancel
```
