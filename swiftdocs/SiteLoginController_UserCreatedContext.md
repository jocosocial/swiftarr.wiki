# SiteLoginController.UserCreatedContext

``` swift
struct UserCreatedContext : Encodable 
```

## Inheritance

`Encodable`

## Initializers

### `init(_:username:recoveryKey:)`

``` swift
init(_ req: Request, username: String, recoveryKey: String) 
```

## Properties

### `trunk`

``` swift
var trunk: TrunkContext
```

### `username`

``` swift
var username: String
```

### `recoveryKey`

``` swift
var recoveryKey: String
```

### `redirectURL`

``` swift
var redirectURL: String?
```
