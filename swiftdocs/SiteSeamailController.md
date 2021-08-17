# SiteSeamailController

``` swift
struct SiteSeamailController: SiteControllerUtils 
```

## Inheritance

[`SiteControllerUtils`](/swiftdocs/SiteControllerUtils)

## Methods

### `registerRoutes(_:)`

``` swift
func registerRoutes(_ app: Application) throws 
```

### `seamailRootPageHandler(_:)`

``` swift
func seamailRootPageHandler(_ req: Request) throws -> EventLoopFuture<View> 
```

### `seamailCreatePageHandler(_:)`

``` swift
func seamailCreatePageHandler(_ req: Request) throws -> EventLoopFuture<View> 
```

### `seamailUsernameAutocompleteHandler(_:)`

``` swift
func seamailUsernameAutocompleteHandler(_ req: Request) throws -> EventLoopFuture<Response> 
```

### `seamailCreatePostHandler(_:)`

``` swift
func seamailCreatePostHandler(_ req: Request) throws -> EventLoopFuture<Response> 
```

### `seamailViewPageHandler(_:)`

``` swift
func seamailViewPageHandler(_ req: Request) throws -> EventLoopFuture<View> 
```

### `seamailThreadPostHandler(_:)`

``` swift
func seamailThreadPostHandler(_ req: Request) throws -> EventLoopFuture<Response> 
```
