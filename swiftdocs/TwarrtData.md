# TwarrtData

Used to return a `Twarrt`'s data.

``` swift
public struct TwarrtData: Content 
```

Returned by:

  - `POST /api/v3/twitarr/create`

  - `POST /api/v3/twitarr/ID/update`

  - `POST /api/v3/twitarr/ID/image`

  - `POST /api/v3/twitarr/ID/image/remove`

  - `POST /api/v3/twitarr/ID/laugh`

  - `POST /api/v3/twitarr/ID/like`

  - `POST /api/v3/twitarr/ID/love`

  - `POST /api/v3/twitarr/ID/unreact`

  - `POST /api/v3/twitarr/ID/reply`

  - `GET /api/v3/twitarr/bookmarks`

  - `GET /api/v3/twitarr/likes`

  - `GET /api/v3/twitarr/mentions`

  - `GET /api/v3/twitarr/`

  - `GET /api/v3/twitarr/barrel/ID`

  - `GET /api/v3/twitarr/hashtag/#STRING`

  - `GET /api/v3/twitarr/search/STRING`

  - `GET /api/v3/twitarr/user`

  - `GET /api/v3/twitarr/user/ID`

See `TwitarrController.twarrtCreateHandler(_:data:)`, `TwitarrController.twarrtUpdateHandler(_:data:)`
`TwitarrController. imageHandler(_:data:)`, `TwitarrController.imageRemoveHandler(_:)`
`TwitarrController.twarrtLaughHandler(_:)`, `TwitarrController.twarrtLikeHandler(_:)`,
`TwitarrController.twarrtLoveHandler(_:)`, `TwitarrController.twarrtUnreactHandler(_:)`,
`TwitarrController.replyHandler(_:data:)`, `TwitarrController.bookmarksHandler(_:)`,
`TwitarrController.likesHandler(_:)`, `TwitarrController.mentionsHandler(_:)`,
`TwitarrController.twarrtsHandler(_:)`, `TwitarrController.twarrtsBarrelHandler(_:)`,
`TwitarrController.twarrtsHashtagHandler(_:)`, `TwitarrController.twarrtsSearchHandler(_:)`,
`TwitarrController.twarrtsUserHandler(_:)`, `TwitarrController.userHandler(_:)`.

## Inheritance

`Content`

## Initializers

### `init(twarrt:creator:isBookmarked:userLike:likeCount:overrideQuarantine:)`

``` swift
init(twarrt: Twarrt, creator: UserHeader, isBookmarked: Bool, userLike: LikeType?, likeCount: Int, overrideQuarantine: Bool = false) throws 
```

## Properties

### `twarrtID`

The ID of the twarrt.

``` swift
var twarrtID: Int
```

### `createdAt`

The timestamp of the twarrt.

``` swift
var createdAt: Date
```

### `author`

The twarrt's author.

``` swift
var author: UserHeader
```

### `text`

The text of the twarrt.

``` swift
var text: String
```

### `images`

The filenames of the twarrt's optional images.

``` swift
var images: [String]?
```

### `replyGroupID`

If this twarrt is part of a Reply Group, the ID of the group. If replyGroupID == twarrtID, this twarrt is the start of a Reply Group. If nil, there are no replies to this twarrt.

``` swift
var replyGroupID: Int?
```

### `isBookmarked`

Whether the current user has bookmarked the twarrt.

``` swift
var isBookmarked: Bool
```

### `userLike`

The current user's `LikeType` reaction on the twarrt.

``` swift
var userLike: LikeType?
```

### `likeCount`

The total number of `LikeType` reactions on the twarrt.

``` swift
var likeCount: Int
```
