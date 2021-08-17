# SiteLoginController.LoginPageContext

``` swift
struct LoginPageContext : Encodable 
```

## Inheritance

`Encodable`

## Initializers

### `init(_:errorStr:)`

``` swift
init(_ req: Request, errorStr: String? = nil) 
```

## Properties

### `trunk`

``` swift
var trunk: TrunkContext
```

### `error`

``` swift
var error: ErrorResponse?
```

### `operationSuccess`

``` swift
var operationSuccess: Bool
```

### `operationName`

``` swift
var operationName: String
```
