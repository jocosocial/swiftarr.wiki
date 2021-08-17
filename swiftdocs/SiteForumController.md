# SiteForumController

``` swift
struct SiteForumController: SiteControllerUtils 
```

## Inheritance

[`SiteControllerUtils`](/swiftdocs/SiteControllerUtils)

## Methods

### `registerRoutes(_:)`

``` swift
func registerRoutes(_ app: Application) throws 
```

### `forumCategoriesPageHandler(_:)`

``` swift
func forumCategoriesPageHandler(_ req: Request) throws -> EventLoopFuture<View> 
```

### `forumPageHandler(_:)`

``` swift
func forumPageHandler(_ req: Request) throws -> EventLoopFuture<View> 
```

### `forumCreateViewHandler(_:)`

``` swift
func forumCreateViewHandler(_ req: Request) throws -> EventLoopFuture<View> 
```

### `forumCreateForumPostHandler(_:)`

``` swift
func forumCreateForumPostHandler(_ req: Request) throws -> EventLoopFuture<Response> 
```

### `forumThreadPageHandler(_:)`

``` swift
func forumThreadPageHandler(_ req: Request) throws -> EventLoopFuture<View> 
```

### `forumEditViewHandler(_:)`

Returns a view with a form for editing a forum's title.

``` swift
func forumEditViewHandler(_ req: Request) throws -> EventLoopFuture<View> 
```

### `forumEditTitlePostHandler(_:)`

Handles the POST that edits a forum's title.

``` swift
func forumEditTitlePostHandler(_ req: Request) throws -> EventLoopFuture<Response> 
```

### `forumDeleteHandler(_:)`

Handles the POST of a delete request for a forum.

``` swift
func forumDeleteHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

### `forumPostPostHandler(_:)`

``` swift
func forumPostPostHandler(_ req: Request) throws -> EventLoopFuture<Response> 
```

### `forumReportPageHandler(_:)`

Shows a page that lets a user file a report against a Forum (NOT a forum's posts, the forum itself, which should mean the forum's title,
but users will likely assume means 'the whole forum is bad'.

``` swift
func forumReportPageHandler(_ req: Request) throws -> EventLoopFuture<View> 
```

### `forumReportPostHandler(_:)`

Handles the POST of a report on a forum

``` swift
func forumReportPostHandler(_ req: Request) throws -> EventLoopFuture<Response> 
```

### `forumPostLikeActionHandler(_:)`

``` swift
func forumPostLikeActionHandler(_ req: Request) throws -> EventLoopFuture<PostData> 
```

### `forumPostLaughActionHandler(_:)`

``` swift
func forumPostLaughActionHandler(_ req: Request) throws -> EventLoopFuture<PostData> 
```

### `forumPostLoveActionHandler(_:)`

``` swift
func forumPostLoveActionHandler(_ req: Request) throws -> EventLoopFuture<PostData> 
```

### `forumPostUnreactActionHandler(_:)`

``` swift
func forumPostUnreactActionHandler(_ req: Request) throws -> EventLoopFuture<PostData> 
```

### `forumPostPostReactionHandler(_:reactionType:)`

``` swift
func forumPostPostReactionHandler(_ req: Request, reactionType: String) throws -> EventLoopFuture<PostData> 
```

### `forumPostEditPageHandler(_:)`

``` swift
func forumPostEditPageHandler(_ req: Request) throws -> EventLoopFuture<View> 
```

### `forumPostEditPostHandler(_:)`

``` swift
func forumPostEditPostHandler(_ req: Request) throws -> EventLoopFuture<Response> 
```

### `forumPostDeleteHandler(_:)`

Handles the POST of a delete request for a forum post.

``` swift
func forumPostDeleteHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

### `forumPostReportPageHandler(_:)`

Shows a page that lets a user file a report against a forum post.

``` swift
func forumPostReportPageHandler(_ req: Request) throws -> EventLoopFuture<View> 
```

### `forumPostReportPostHandler(_:)`

Handles the POST of a report on a forum post.

``` swift
func forumPostReportPostHandler(_ req: Request) throws -> EventLoopFuture<Response> 
```

### `forumGetPostDetails(_:)`

Returns a `PostDetailData` on a specific post. This struct gives more detail on like counts.

``` swift
func forumGetPostDetails(_ req: Request) throws -> EventLoopFuture<PostDetailData> 
```

### `forumGetUserMentions(_:)`

``` swift
func forumGetUserMentions(_ req: Request) throws -> EventLoopFuture<View> 
```
