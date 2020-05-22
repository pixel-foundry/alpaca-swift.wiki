# Types

  - [AlpacaAPI](/AlpacaAPI)
  - [AlpacaAPI.Path](/AlpacaAPI_Path)
  - [Alpaca.Key](/Alpaca_Key):
    API key for interacting with Alpaca’s trade API.
  - [Account](/Account):
    The Alpaca account API serves important information related to an account,
    including account status, funds available for trade, funds available for withdrawal,
    and various flags relevant to an account’s ability to trade.
  - [AccountStatus](/AccountStatus):
    Alpaca account status values.
  - [Currency](/Currency)
  - [AlpacaError](/AlpacaError)
  - [Asset](/Asset)
  - [AssetStatus](/AssetStatus)
  - [AssetClass](/AssetClass)
  - [Exchange](/Exchange)
  - [Calendar](/Calendar)
  - [Clock](/Clock)
  - [Order](/Order)
  - [OrderStatus](/OrderStatus):
    See [Alpaca’s docs](https://alpaca.markets/docs/trading-on-alpaca/orders/#order-lifecycle) for more details.
  - [OrderClass](/OrderClass):
    See [Alpaca’s docs](https://alpaca.markets/docs/trading-on-alpaca/orders/#bracket-orders) for more details.
  - [OrderRequest](/OrderRequest)
  - [TakeProfit](/TakeProfit):
    Additional parameters for take-profit leg of advanced orders.
  - [StopLoss](/StopLoss):
    Additional parameters for stop-loss leg of advanced orders.
  - [OrderType](/OrderType)
  - [OrderSide](/OrderSide)
  - [OrderCancellation](/OrderCancellation)
  - [TimeInForce](/TimeInForce)
  - [Position](/Position)
  - [PositionSide](/PositionSide)
  - [PositionLiquidation](/PositionLiquidation)
  - [Direction](/Direction):
    The order of responses. Defaults to `desc`.
  - [OrderStatusFilter](/OrderStatusFilter):
    Order status to be queried. Defaults to `open`.
  - [Order.QueryParameters](/Order_QueryParameters)
  - [Asset.QueryParameters](/Asset_QueryParameters)
  - [Calendar.QueryParameters](/Calendar_QueryParameters)
  - [Alpaca](/Alpaca):
    Swift API client for Alpaca’s trade API.
    Contribute on [GitHub](https://github.com/pixel-foundry/alpaca-swift).
  - [Alpaca.Version](/Alpaca_Version)
  - [Alpaca.Mode](/Alpaca_Mode)
  - [Cancel](/Cancel)
  - [Money](/Money):
    Money is a precise representation of a currency value.
  - [Quantity](/Quantity):
    Quantity is a type wrapper for integers that interfaces more cleanly with Alpaca’s API.
