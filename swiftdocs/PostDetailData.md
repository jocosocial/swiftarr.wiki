# PostDetailData

Used to return a `ForumPost`'s data with full user `LikeType` info.

``` swift
public struct PostDetailData: Content 
```

Returned by: `GET /api/v3/forum/post/ID`

See `ForumController.postHandler(_:)`.

## Inheritance

`Content`

## Initializers

### `init(post:author:overrideQuarantine:)`

``` swift
init(post: ForumPost, author: UserHeader, overrideQuarantine: Bool = false) throws 
```

## Properties

### `postID`

The ID of the post.

``` swift
var postID: Int
```

### `forumID`

The ID of the Forum containing the post.

``` swift
var forumID: UUID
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

The text of the forum post.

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

### `laughs`

The seamonkeys with "laugh" reactions on the post.

``` swift
var laughs: [UserHeader]
```

### `likes`

The seamonkeys with "like" reactions on the post.

``` swift
var likes: [UserHeader]
```

### `loves`

The seamonkeys with "love" reactions on the post.

``` swift
var loves: [UserHeader]
```
