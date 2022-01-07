# TwarrtDetailData

Used to return a `Twarrt`'s data with full user `LikeType` info.

``` swift
public struct TwarrtDetailData: Content 
```

Returned by: `GET /api/v3/twitarr/ID`

See `TwitarrController.twarrtHandler(_:)`.

## Inheritance

`Content`

## Properties

### `postID`

The ID of the post/twarrt.

``` swift
var postID: Int
```

### `createdAt`

The timestamp of the post/twarrt.

``` swift
var createdAt: Date
```

### `author`

The twarrt's author.

``` swift
var author: UserHeader
```

### `text`

The text of the forum post or twarrt.

``` swift
var text: String
```

### `images`

The filenames of the post/twarrt's optional images.

``` swift
var images: [String]?
```

### `replyGroupID`

The ID of the twarrt to which this twarrt is a reply.

``` swift
var replyGroupID: Int?
```

### `isBookmarked`

Whether the current user has bookmarked the post.

``` swift
var isBookmarked: Bool
```

### `userLike`

The current user's `LikeType` reaction on the twarrt.

``` swift
var userLike: LikeType?
```

### `laughs`

The seamonkeys with "laugh" reactions on the post/twarrt.

``` swift
var laughs: [UserHeader]
```

### `likes`

The seamonkeys with "like" reactions on the post/twarrt.

``` swift
var likes: [UserHeader]
```

### `loves`

The seamonkeys with "love" reactions on the post/twarrt.

``` swift
var loves: [UserHeader]
```
