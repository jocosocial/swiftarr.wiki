# ValidatingKeyedContainer

``` swift
struct ValidatingKeyedContainer<Key: CodingKey>: KeyedDecodingContainerProtocol 
```

## Inheritance

`KeyedDecodingContainerProtocol`

## Initializers

### `init(wrapping:for:)`

``` swift
init(wrapping: KeyedDecodingContainer<Key>, for decoder: ValidatingDecoder) 
```

## Properties

### `wrappedContainer`

``` swift
let wrappedContainer: KeyedDecodingContainer<Self.Key>
```

### `wrappingDecoder`

``` swift
let wrappingDecoder: ValidatingDecoder
```

### `codingPath`

``` swift
var codingPath: [CodingKey] 
```

### `allKeys`

``` swift
var allKeys: [Key] 
```

## Methods

### `validate(_:forKey:or:)`

``` swift
func validate(_ test: Bool, forKey: Key, or errorString: String? = nil) 
```

### `addValidationError(forKey:errorString:)`

``` swift
func addValidationError(forKey: Key?, errorString: String) 
```

### `contains(_:)`

``` swift
func contains(_ key: Key) -> Bool 
```

### `decode(_:forKey:)`

``` swift
func decode<Z: Decodable>(_ type: Z.Type, forKey key: Key) throws -> Z 
```

### `decodeIfPresent(_:forKey:)`

``` swift
func decodeIfPresent<Z: Decodable>(_ type: Z.Type, forKey key: Key) throws -> Z? 
```

### `decodeNil(forKey:)`

``` swift
func decodeNil(forKey key: Key) throws -> Bool 
```

### `nestedContainer(keyedBy:forKey:)`

``` swift
func nestedContainer<NestedKey>(keyedBy type: NestedKey.Type, forKey key: Key) 
			throws -> KeyedDecodingContainer<NestedKey> where NestedKey : CodingKey 
```

### `nestedUnkeyedContainer(forKey:)`

``` swift
func nestedUnkeyedContainer(forKey key: Key) throws -> UnkeyedDecodingContainer 
```

### `superDecoder()`

``` swift
func superDecoder() throws -> Decoder 
```

### `superDecoder(forKey:)`

``` swift
func superDecoder(forKey key: Key) throws -> Decoder 
```
