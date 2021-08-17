# SiteFriendlyFezController

``` swift
struct SiteFriendlyFezController: SiteControllerUtils 
```

## Inheritance

[`SiteControllerUtils`](/swiftdocs/SiteControllerUtils)

## Methods

### `registerRoutes(_:)`

``` swift
func registerRoutes(_ app: Application) throws 
```

### `fezRootPageHandler(_:)`

``` swift
func fezRootPageHandler(_ req: Request) throws -> EventLoopFuture<View> 
```

### `joinedFezPageHandler(_:)`

``` swift
func joinedFezPageHandler(_ req: Request) throws -> EventLoopFuture<View> 
```

### `ownedFezPageHandler(_:)`

``` swift
func ownedFezPageHandler(_ req: Request) throws -> EventLoopFuture<View> 
```

### `fezCreatePageHandler(_:)`

``` swift
func fezCreatePageHandler(_ req: Request) throws -> EventLoopFuture<View> 
```

### `fezUpdatePageHandler(_:)`

`/fez/ID/update`
`/fez/ID/edit`
Shows the Update Friendly Fez page.

``` swift
func fezUpdatePageHandler(_ req: Request) throws -> EventLoopFuture<View> 
```

### `fezCreateOrUpdatePostHandler(_:)`

``` swift
func fezCreateOrUpdatePostHandler(_ req: Request) throws -> EventLoopFuture<Response> 
```

### `singleFezPageHandler(_:)`

``` swift
func singleFezPageHandler(_ req: Request) throws -> EventLoopFuture<View> 
```

### `fezThreadPostHandler(_:)`

``` swift
func fezThreadPostHandler(_ req: Request) throws -> EventLoopFuture<Response> 
```

### `fezJoinPostHandler(_:)`

``` swift
func fezJoinPostHandler(_ req: Request) throws -> EventLoopFuture<Response> 
```

### `fezLeavePostHandler(_:)`

``` swift
func fezLeavePostHandler(_ req: Request) throws -> EventLoopFuture<Response> 
```

### `fezReportPageHandler(_:)`

``` swift
func fezReportPageHandler(_ req: Request) throws -> EventLoopFuture<View> 
```

### `fezReportPostHandler(_:)`

``` swift
func fezReportPostHandler(_ req: Request) throws -> EventLoopFuture<Response> 
```

### `fezDeleteHandler(_:)`

Handles the POST of a delete request for a fez. Moderators only..

``` swift
func fezDeleteHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```
