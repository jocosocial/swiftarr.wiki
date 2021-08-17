# SiteAdminController

``` swift
struct SiteAdminController: SiteControllerUtils 
```

## Inheritance

[`SiteControllerUtils`](/swiftdocs/SiteControllerUtils)

## Properties

### `dailyThemeParam`

``` swift
var dailyThemeParam 
```

## Methods

### `registerRoutes(_:)`

``` swift
func registerRoutes(_ app: Application) throws 
```

### `adminRootPageHandler(_:)`

``` swift
func adminRootPageHandler(_ req: Request) throws -> EventLoopFuture<View> 
```

### `announcementsAdminPageHandler(_:)`

``` swift
func announcementsAdminPageHandler(_ req: Request) throws -> EventLoopFuture<View> 
```

### `announcementCreatePageHandler(_:)`

``` swift
func announcementCreatePageHandler(_ req: Request) throws -> EventLoopFuture<View> 
```

### `announcementCreatePostHandler(_:)`

``` swift
func announcementCreatePostHandler(_ req: Request) throws -> EventLoopFuture<Response> 
```

### `announcementEditPageHandler(_:)`

``` swift
func announcementEditPageHandler(_ req: Request) throws -> EventLoopFuture<View> 
```

### `announcementEditPostHandler(_:)`

``` swift
func announcementEditPostHandler(_ req: Request) throws -> EventLoopFuture<Response> 
```

### `announcementDeletePostHandler(_:)`

``` swift
func announcementDeletePostHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

### `dailyThemesViewHandler(_:)`

``` swift
func dailyThemesViewHandler(_ req: Request) throws -> EventLoopFuture<View> 
```

### `dailyThemeCreateViewHandler(_:)`

``` swift
func dailyThemeCreateViewHandler(_ req: Request) throws -> EventLoopFuture<View> 
```

### `dailyThemeCreatePostHandler(_:)`

``` swift
func dailyThemeCreatePostHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

### `dailyThemeEditViewHandler(_:)`

``` swift
func dailyThemeEditViewHandler(_ req: Request) throws -> EventLoopFuture<View> 
```

### `dailyThemeEditPostHandler(_:)`

``` swift
func dailyThemeEditPostHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

### `dailyThemeDeletePostHandler(_:)`

``` swift
func dailyThemeDeletePostHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```
