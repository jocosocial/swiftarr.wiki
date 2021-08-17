# ForumModerationData

Used to return data a moderator needs to moderate a twarrt.

``` swift
struct ForumModerationData: Content 
```

Returned by:

  - `GET /api/v3/mod/forum/id`

See `ModerationController.forumModerationHandler(_:)`

## Inheritance

`Content`

## Properties

### `forum`

``` swift
var forum: ForumAdminData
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
var edits: [ForumEditLogData]
```

### `reports`

``` swift
var reports: [ReportAdminData]
```
