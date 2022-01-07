# FezPostModerationData

Used to return data a moderator needs to moderate a fez post.

``` swift
public struct FezPostModerationData: Content 
```

Returned by:

  - `GET /api/v3/mod/fezpost/:post_id`

See `ModerationController.fezPostModerationHandler(_:)`

## Inheritance

`Content`

## Properties

### `fezPost`

``` swift
var fezPost: FezPostData
```

### `fezID`

``` swift
var fezID: UUID
```

### `isDeleted`

``` swift
var isDeleted: Bool
```

### `moderationStatus`

``` swift
var moderationStatus: ContentModerationStatus
```

### `reports`

``` swift
var reports: [ReportModerationData]
```
