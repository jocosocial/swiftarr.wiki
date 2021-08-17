# Extensions on ISO8601DateFormatter

## Initializers

### `init(_:timeZone:)`

Convenience initializer that defaults to UTC.

``` swift
convenience init(_ formatOptions: Options, timeZone: TimeZone? = TimeZone(secondsFromGMT: 0)) 
```

#### Parameters

  - formatOptions: `ISO8601DateFormater.Options` array to pass to the initialization.
  - timeZone: The time zone for representations, defaults to UTC.

#### Returns

An initialized `ISO8601DateFormatter`.
