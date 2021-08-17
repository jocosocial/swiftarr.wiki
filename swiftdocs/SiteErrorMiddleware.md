# SiteErrorMiddleware

Captures all errors and transforms them into an internal server error HTTP response.

``` swift
public final class SiteErrorMiddleware: Middleware 
```

## Inheritance

`Middleware`

## Initializers

### `init(environment:)`

``` swift
init(environment: Environment) 
```

## Properties

### `isReleaseMode`

``` swift
var isReleaseMode: Bool
```

## Methods

### `handleError(req:error:)`

``` swift
func handleError(req: Request, error: Error) throws -> EventLoopFuture<Response> 
```

### `respond(to:chainingTo:)`

See `Middleware`.

``` swift
public func respond(to request: Request, chainingTo next: Responder) -> EventLoopFuture<Response> 
```
