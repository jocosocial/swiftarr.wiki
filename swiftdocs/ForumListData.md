# ForumListData

Used to return the ID, title and status of a `Forum`.

``` swift
public struct ForumListData: Content 
```

Returned by:

  - `GET /api/v3/forum/categories/ID`

  - `GET /api/v3/forum/owner`

  - `GET /api/v3/user/forums`

  - `GET /api/v3/forum/match/STRING`

  - `GET /api/v3/forum/favorites`

See `ForumController.categoryForumsHandler(_:)`, `ForumController.ownerHandler(_:)`,
`ForumController.forumMatchHandler(_:)`, \`ForumController.favoritesHandler(\_:).

## Inheritance

`Content`

## Initializers

### `init(forum:creator:postCount:readCount:lastPostAt:lastPoster:isFavorite:)`

``` swift
init(forum: Forum, creator: UserHeader, postCount: Int, readCount: Int, lastPostAt: Date?, lastPoster: UserHeader?, isFavorite: Bool) throws 
```

## Properties

### `forumID`

The forum's ID.

``` swift
var forumID: UUID
```

### `creator`

The forum's creator.

``` swift
var creator: UserHeader
```

### `title`

The forum's title.

``` swift
var title: String
```

### `postCount`

The number of posts in the forum.

``` swift
var postCount: Int
```

### `readCount`

The number of posts the user has read.  Specifically, this will be the number of posts the forum contained the last time the user called a fn that returned a `ForumData`.
Blocked and muted posts are included in this number, but not returned in the array of posts.

``` swift
var readCount: Int
```

### `createdAt`

Time forum was created.

``` swift
var createdAt: Date
```

### `lastPoster`

The last user to post to the forum. Nil if there are no posts in the forum.

``` swift
var lastPoster: UserHeader?
```

### `lastPostAt`

Timestamp of most recent post. Needs to be optional because admin forums may be empty.

``` swift
var lastPostAt: Date?
```

### `isLocked`

Whether the forum is in read-only state.

``` swift
var isLocked: Bool
```

### `isFavorite`

Whether user has favorited forum.

``` swift
var isFavorite: Bool
```
