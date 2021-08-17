# ValidatingDecoder

``` swift
final public class ValidatingDecoder: Decoder 
```

## Inheritance

`Decoder`

## Initializers

### `init(with:)`

``` swift
public init(with decoder: Decoder) throws 
```

## Properties

### `wrappedDecoder`

``` swift
let wrappedDecoder: Decoder
```

### `validationFailures`

``` swift
var validationFailures: [ValidationFailure] = []
```

### `codingPath`

``` swift
public var codingPath: [CodingKey] 
```

### `userInfo`

``` swift
public var userInfo: [CodingUserInfoKey: Any] 
```

## Methods

### `validator(keyedBy:)`

``` swift
func validator<Key>(keyedBy type: Key.Type) throws -> ValidatingKeyedContainer<Key> where Key : CodingKey 
```

### `container(keyedBy:)`

``` swift
public func container<Key>(keyedBy type: Key.Type) throws -> KeyedDecodingContainer<Key> where Key : CodingKey 
```

### `singleValueContainer()`

``` swift
public func singleValueContainer() throws -> SingleValueDecodingContainer 
```

### `unkeyedContainer()`

``` swift
public func unkeyedContainer() throws -> UnkeyedDecodingContainer 
```
