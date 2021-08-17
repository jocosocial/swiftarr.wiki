# ValidationError

``` swift
struct ValidationError: Error 
```

## Inheritance

`Error`

## Properties

### `status`

``` swift
var status: HTTPResponseStatus = .badRequest
```

### `headers`

``` swift
var headers: HTTPHeaders = [:]
```

### `validationFailures`

``` swift
var validationFailures: [ValidationFailure]
```

## Methods

### `collectReasonString()`

``` swift
func collectReasonString() -> String 
```

### `collectFieldErrors()`

``` swift
func collectFieldErrors() -> [String : String]? 
```
