# SiteUserController

``` swift
struct SiteUserController: SiteControllerUtils 
```

## Inheritance

[`SiteControllerUtils`](/swiftdocs/SiteControllerUtils)

## Methods

### `registerRoutes(_:)`

``` swift
func registerRoutes(_ app: Application) throws 
```

### `userProfilePageHandler(_:)`

``` swift
func userProfilePageHandler(_ req: Request) throws -> EventLoopFuture<View> 
```

### `usernameProfilePageHandler(_:)`

``` swift
func usernameProfilePageHandler(_ req: Request) throws -> EventLoopFuture<View> 
```
