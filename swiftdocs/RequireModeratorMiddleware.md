# RequireModeratorMiddleware

``` swift
struct RequireModeratorMiddleware: Middleware 
```

## Inheritance

`Middleware`

## Methods

### `respond(to:chainingTo:)`

``` swift
func respond(to request: Request, chainingTo next: Responder) -> EventLoopFuture<Response> 
```
