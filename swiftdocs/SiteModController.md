# SiteModController

SiteModController handles a bunch of pages that exist to moderate user content. There's a `.moderator` value in `UserAccessLevel`,
but that doesn't mean that everything in this controller is accessible by moderators.

``` swift
struct SiteModController: SiteControllerUtils 
```

The SiteAdminController, by contrast, is responsible for the web front-end to the administration functions, such as server configuration, uploading
reg codes/calendars/song lists/game lists, performance monitoring, security, and client management.

## Inheritance

[`SiteControllerUtils`](/swiftdocs/SiteControllerUtils)

## Methods

### `registerRoutes(_:)`

``` swift
func registerRoutes(_ app: Application) throws 
```

### `reportsPageHandler(_:)`

``` swift
func reportsPageHandler(_ req: Request) throws -> EventLoopFuture<View> 
```

### `beginProcessingReportsPostHandler(_:)`

``` swift
func beginProcessingReportsPostHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

### `closeReportsPostHandler(_:)`

``` swift
func closeReportsPostHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

### `moderatorLogPageHandler(_:)`

``` swift
func moderatorLogPageHandler(_ req: Request) throws -> EventLoopFuture<View> 
```

### `moderateTwarrtContentPageHandler(_:)`

This shows a view that focuses on the *content* that was reported, showing:​

``` swift
func moderateTwarrtContentPageHandler(_ req: Request) throws -> EventLoopFuture<View> 
```

  - The twarrt that was reported

  - All reports made against this content

  - All previous versions of this content

  - (hopefully) Mod actions taken against this content already

  - 
### `setTwarrtModerationStatePostHandler(_:)`

``` swift
func setTwarrtModerationStatePostHandler(_ req: Request) throws -> EventLoopFuture<HTTPResponseStatus> 
```

### `moderateForumPostContentPageHandler(_:)`

This shows a view that focuses on the *content* that was reported, showing:​

``` swift
func moderateForumPostContentPageHandler(_ req: Request) throws -> EventLoopFuture<View> 
```

  - The post that was reported

  - All reports made against this content

  - All previous versions of this content

  - (hopefully) Mod actions taken against this content already

  - 
### `setForumPostModerationStatePostHandler(_:)`

``` swift
func setForumPostModerationStatePostHandler(_ req: Request) throws -> EventLoopFuture<HTTPResponseStatus> 
```

### `moderateForumContentPageHandler(_:)`

This shows a view that focuses on the *content* that was reported, showing:​

``` swift
func moderateForumContentPageHandler(_ req: Request) throws -> EventLoopFuture<View> 
```

  - The forum that was reported

  - All reports made against this content

  - All previous versions of this content

  - (hopefully) Mod actions taken against this content already

  - 
### `setForumModerationStatePostHandler(_:)`

``` swift
func setForumModerationStatePostHandler(_ req: Request) throws -> EventLoopFuture<HTTPResponseStatus> 
```

### `moderateFezContentPageHandler(_:)`

This shows a view that focuses on the *content* that was reported, showing:​

``` swift
func moderateFezContentPageHandler(_ req: Request) throws -> EventLoopFuture<View> 
```

  - The Fez that was reported

  - All reports made against this content

  - All previous versions of this content

  - (hopefully) Mod actions taken against this content already

  - 
### `setFezModerationStatePostHandler(_:)`

``` swift
func setFezModerationStatePostHandler(_ req: Request) throws -> EventLoopFuture<HTTPResponseStatus> 
```
