# DecoderProxy

``` swift
final public class DecoderProxy<OutputType>: Decodable where OutputType: Decodable 
```

## Inheritance

`Decodable`

## Initializers

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws 
```

## Properties

### `result`

``` swift
public var result: OutputType
```

### `validationFailures`

``` swift
var validationFailures: [ValidationFailure]
```
