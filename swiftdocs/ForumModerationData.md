# ForumModerationData

Used to return data a moderator needs to moderate a forum.

``` swift
public struct ForumModerationData: Content 
```

Returned by:

  - `GET /api/v3/mod/forum/id`

See `ModerationController.forumModerationHandler(_:)`

## Inheritance

`Content`

## Initializers

### `init(_:edits:reports:on:)`

``` swift
init(_ forum: Forum, edits: [ForumEditLogData], reports: [ReportModerationData], on req: Request) throws 
```

## Properties

### `forumID`

The forum's ID.

``` swift
var forumID: UUID
```

### `categoryID`

the forum's category.

``` swift
var categoryID: UUID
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

Whether the forum is in read-only state, or is quarantined.

``` swift
var moderationStatus: ContentModerationStatus
```

### `isDeleted`

TRUE if the forum has been soft-deleted

``` swift
var isDeleted: Bool
```

### `edits`

Previous edits to the forum title

``` swift
var edits: [ForumEditLogData]
```

### `reports`

User reports against this forum

``` swift
var reports: [ReportModerationData]
```
