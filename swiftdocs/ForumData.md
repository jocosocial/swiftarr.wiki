# ForumData

Used to return the contents of a `Forum`.

``` swift
public struct ForumData: Content 
```

Returned by:

  - `POST /api/v3/forum/categories/ID/create`

  - `GET /api/v3/forum/ID`

  - `GET /api/v3/events/ID/forum`

See `ForumController.forumCreateHandler(_:data:)`, `ForumController.forumHandler(_:)`,
`EventController.eventForumHandler(_:)`.

## Inheritance

`Content`

## Initializers

### `init(forum:creator:isFavorite:posts:)`

``` swift
init(forum: Forum, creator: UserHeader, isFavorite: Bool, posts: [PostData]) throws 
```

## Properties

### `forumID`

The forum's ID.

``` swift
var forumID: UUID
```

### `categoryID`

The ID of the forum's containing Category..

``` swift
var categoryID: UUID
```

### `title`

The forum's title

``` swift
var title: String
```

### `creator`

The forum's creator.

``` swift
var creator: UserHeader
```

### `isLocked`

Whether the forum is in read-only state.

``` swift
var isLocked: Bool
```

### `isFavorite`

Whether the user has favorited forum.

``` swift
var isFavorite: Bool
```

### `totalPosts`

The total number of posts in the thread. Could be \> posts.count even if all the viewable posts are being returned. If start + limit \>= totalPosts this response has the last post in the thread.

``` swift
var totalPosts: Int
```

### `start`

The index number of the first post in the `posts` array. 0 is the index of the first post in the forum. This number is usually  a multiple of `limit` and indicates the page of results.

``` swift
var start: Int
```

### `limit`

The number of posts the server attempted to gather. posts.count may be less than this number if posts were filtered out by blocks/mutes, or if start + limit \> totalPosts.

``` swift
var limit: Int
```

### `posts`

The posts in the forum.

``` swift
var posts: [PostData]
```
