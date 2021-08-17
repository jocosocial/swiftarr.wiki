# ValidatingJSONDecoder

``` swift
public class ValidatingJSONDecoder 
```

## Initializers

### `init(_:)`

``` swift
init(_ decoder: JSONDecoder = JSONDecoder()) 
```

## Properties

### `jsonDecoder`

``` swift
let jsonDecoder: JSONDecoder
```

## Methods

### `decode(_:from:)`

``` swift
func decode<Output>(_ type: Output.Type, from: JSONDecoder.Input) throws -> Output where Output : Decodable 
```

### `decode(_:fromBodyOf:)`

``` swift
func decode<Output>(_ type: Output.Type, fromBodyOf req: Request) throws -> Output where Output : Decodable 
```

### `validate(_:fromBodyOf:)`

``` swift
func validate<Output: Decodable>(_ type: Output.Type, fromBodyOf req: Request) throws 
```
