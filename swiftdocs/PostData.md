# PostData

Used to return a `ForumPost`'s data.

``` swift
public struct PostData: Content 
```

Returned by:

  - `POST /api/v3/forum/ID/create`

  - `POST /api/v3/forum/post/ID/update`

  - `POST /api/v3/forum/post/ID/image`

  - `POST /api/v3/forum/post/ID/image/remove`

  - `GET /api/v3/forum/ID/search/STRING`

  - `GET /api/v3/forum/post/search/STRING`

  - `POST /api/v3/forum/post/ID/laugh`

  - `POST /api/v3/forum/post/ID/like`

  - `POST /api/v3/forum/post/ID/love`

  - `POST /api/v3/forum/post/ID/unreact`

  - `GET /api/v3/forum/bookmarks`

  - `GET /api/v3/forum/likes`

  - `GET /api/v3/forum/mentions`

  - `GET /api/v3/forum/posts`

  - `GET /api/v3/forum/post/hashtag/#STRING`

See `ForumController.postCreateHandler(_:data:)`, `ForumController.postUpdateHandler(_:data:)`,
`ForumController.imageHandler(_:data:)`, `ForumController.imageRemoveHandler(_:)`,
`ForumController.forumSearchHandler(_:)`, `ForumController.postSearchHandler(_:)`
`ForumController.postLaughHandler(_:)`, `ForumController.postLikeHandler(_:)`
`ForumController.postLoveHandler(_:)`, `ForumController.postUnreactHandler(_:)`,
`ForumController.bookmarksHandler(_:)`, `ForumCOntroller.likesHandler(_:)`,
`ForumController.mentionsHandler(_:)`, `ForumController.postsHandler(_:)`,
`ForumController.postHashtagHandler(_:)`.

## Inheritance

`Content`

## Initializers

### `init(post:author:bookmarked:userLike:likeCount:overrideQuarantine:)`

``` swift
init(post: ForumPost, author: UserHeader, bookmarked: Bool, userLike: LikeType?, likeCount: Int, overrideQuarantine: Bool = false) throws 
```

### `init(post:author:)`

``` swift
init(post: ForumPost, author: UserHeader) throws 
```

## Properties

### `postID`

The ID of the post.

``` swift
var postID: Int
```

### `createdAt`

The timestamp of the post.

``` swift
var createdAt: Date
```

### `author`

The post's author.

``` swift
var author: UserHeader
```

### `text`

The text of the post.

``` swift
var text: String
```

### `images`

The filenames of the post's optional images.

``` swift
var images: [String]?
```

### `isBookmarked`

Whether the current user has bookmarked the post.

``` swift
var isBookmarked: Bool
```

### `userLike`

The current user's `LikeType` reaction on the post.

``` swift
var userLike: LikeType?
```

### `likeCount`

The total number of `LikeType` reactions on the post.

``` swift
var likeCount: Int
```
