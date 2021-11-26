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

### `init(forum:creator:isFavorite:posts:pager:)`

``` swift
init(forum: Forum, creator: UserHeader, isFavorite: Bool, posts: [PostData], pager: Paginator) throws 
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

### `paginator`

The paginator contains the total number of posts in the forum, and the start and limit of the requested subset in `posts`.

``` swift
var paginator: Paginator
```

### `posts`

Posts in the forum.

``` swift
var posts: [PostData]
```
