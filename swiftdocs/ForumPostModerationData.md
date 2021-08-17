# ForumPostModerationData

Used to return data a moderator needs to moderate a twarrt.

``` swift
struct ForumPostModerationData: Content 
```

Returned by:

  - `GET /api/v3/mod/forumPost/id`

See `ModerationController.forumPostModerationHandler(_:)`

## Inheritance

`Content`

## Properties

### `forumPost`

``` swift
var forumPost: PostDetailData
```

### `isDeleted`

``` swift
var isDeleted: Bool
```

### `moderationStatus`

``` swift
var moderationStatus: ContentModerationStatus
```

### `edits`

``` swift
var edits: [PostEditLogData]
```

### `reports`

``` swift
var reports: [ReportAdminData]
```
