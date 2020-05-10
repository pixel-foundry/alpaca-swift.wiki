# AccountStatus

Alpaca account status values.

``` swift
public enum AccountStatus
```

Most likely, the account status is `active` unless there is any problem.
The account status may get in `accountUpdated` when personal information is being updated from the dashboard,
in which case you may not be allowed to trade for a short period of time until the change is approved.

## Inheritance

`Codable`, `Hashable`, `String`

## Enumeration Cases

### `onboarding`

The account is onboarding.

``` swift
case onboarding
```

### `submissionFailed`

The account application submission failed for some reason.

``` swift
case submissionFailed
```

### `submitted`

The account application has been submitted for review.

``` swift
case submitted
```

### `accountUpdated`

The account information is being updated.

``` swift
case accountUpdated
```

### `approvalPending`

The final account approval is pending.

``` swift
case approvalPending
```

### `active`

The account is active for trading.

``` swift
case active
```

### `rejected`

The account application has been rejected.

``` swift
case rejected
```
