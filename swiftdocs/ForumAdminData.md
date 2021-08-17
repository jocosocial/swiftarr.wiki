# ForumAdminData

``` swift
struct ForumAdminData: Content 
```

## Inheritance

`Content`

## Initializers

### `init(_:on:)`

``` swift
init(_ forum: Forum, on req: Request) throws 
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

### `createdAt`

Time forum was created.

``` swift
var createdAt: Date
```

### `moderationStatus`

Whether the forum is in read-only state.

``` swift
var moderationStatus: ContentModerationStatus
```
