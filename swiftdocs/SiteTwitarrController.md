# SiteTwitarrController

``` swift
struct SiteTwitarrController: SiteControllerUtils 
```

## Inheritance

[`SiteControllerUtils`](/swiftdocs/SiteControllerUtils)

## Methods

### `registerRoutes(_:)`

``` swift
func registerRoutes(_ app: Application) throws 
```

### `tweetsPageHandler(_:)`

``` swift
func tweetsPageHandler(_ req: Request) throws -> EventLoopFuture<View> 
```

### `tweetGetDetailHandler(_:)`

``` swift
func tweetGetDetailHandler(_ req: Request) throws -> EventLoopFuture<TwarrtDetailData> 
```

### `tweetLikeActionHandler(_:)`

``` swift
func tweetLikeActionHandler(_ req: Request) throws -> EventLoopFuture<TwarrtData> 
```

### `tweetLaughActionHandler(_:)`

``` swift
func tweetLaughActionHandler(_ req: Request) throws -> EventLoopFuture<TwarrtData> 
```

### `tweetLoveActionHandler(_:)`

``` swift
func tweetLoveActionHandler(_ req: Request) throws -> EventLoopFuture<TwarrtData> 
```

### `tweetUnreactActionHandler(_:)`

``` swift
func tweetUnreactActionHandler(_ req: Request) throws -> EventLoopFuture<TwarrtData> 
```

### `tweetPostReactionHandler(_:reactionType:)`

``` swift
func tweetPostReactionHandler(_ req: Request, reactionType: String) throws -> EventLoopFuture<TwarrtData> 
```

### `tweetPostDeleteHandler(_:)`

``` swift
func tweetPostDeleteHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

### `tweetCreatePostHandler(_:)`

``` swift
func tweetCreatePostHandler(_ req: Request) throws -> EventLoopFuture<Response> 
```

### `tweetReplyPageHandler(_:)`

``` swift
func tweetReplyPageHandler(_ req: Request) throws -> EventLoopFuture<View> 
```

### `tweetReplyPostHandler(_:)`

``` swift
func tweetReplyPostHandler(_ req: Request) throws -> EventLoopFuture<Response> 
```

### `tweetEditPageHandler(_:)`

``` swift
func tweetEditPageHandler(_ req: Request) throws -> EventLoopFuture<View> 
```

### `tweetEditPostHandler(_:)`

``` swift
func tweetEditPostHandler(_ req: Request) throws -> EventLoopFuture<Response> 
```

### `tweetReportPageHandler(_:)`

``` swift
func tweetReportPageHandler(_ req: Request) throws -> EventLoopFuture<View> 
```

### `tweetReportPostHandler(_:)`

``` swift
func tweetReportPostHandler(_ req: Request) throws -> EventLoopFuture<Response> 
```
