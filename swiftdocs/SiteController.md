# SiteController

``` swift
struct SiteController: SiteControllerUtils 
```

## Inheritance

[`SiteControllerUtils`](/swiftdocs/SiteControllerUtils)

## Methods

### `registerRoutes(_:)`

``` swift
func registerRoutes(_ app: Application) throws 
```

### `rootPageHandler(_:)`

``` swift
func rootPageHandler(_ req: Request) throws -> EventLoopFuture<View> 
```
