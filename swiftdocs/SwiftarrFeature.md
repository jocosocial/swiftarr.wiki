# SwiftarrFeature

Functional areas of the Swiftarr API. Used in the `SettingsAppFeaturePair` struct.
Clients: Be sure to anticipate server values not listed here.

``` swift
public enum SwiftarrFeature: String, Content, CaseIterable 
```

## Inheritance

`CaseIterable`, `Content`, `String`

## Initializers

### `init(from:)`

When creating ourselves from a decoder, return .unknown for cases we're not prepared to handle.

``` swift
public init(from decoder: Decoder) throws 
```

## Enumeration Cases

### `tweets`

``` swift
case tweets
```

### `forums`

``` swift
case forums
```

### `seamail`

``` swift
case seamail
```

### `schedule`

``` swift
case schedule
```

### `friendlyfez`

``` swift
case friendlyfez
```

### `karaoke`

``` swift
case karaoke
```

### `gameslist`

``` swift
case gameslist
```

### `images`

``` swift
case images
```

### `users`

``` swift
case users
```

### `all`

``` swift
case all
```

### `unknown`

For clients use. Clients need to be prepared for additional values to be added serverside. Those new values get decoded as 'unknown'.

``` swift
case unknown
```
