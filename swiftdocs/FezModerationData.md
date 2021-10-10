# FezModerationData

Used to return data a moderator needs to moderate a fez.

``` swift
public struct FezModerationData: Content 
```

Returned by:

  - `GET /api/v3/mod/fez/id`

See `ModerationController.forumModerationHandler(_:)`

## Inheritance

`Content`

## Properties

### `fez`

``` swift
var fez: FezData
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
var edits: [FezEditLogData]
```

### `reports`

``` swift
var reports: [ReportModerationData]
```
