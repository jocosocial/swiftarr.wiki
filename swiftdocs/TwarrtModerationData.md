# TwarrtModerationData

Used to return data a moderator needs to moderate a twarrt.

``` swift
public struct TwarrtModerationData: Content 
```

Returned by:

  - `GET /api/v3/mod/twarrt/id`

See `ModerationController.twarrtModerationHandler(_:)`

## Inheritance

`Content`

## Properties

### `twarrt`

``` swift
var twarrt: TwarrtData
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
var reports: [ReportModerationData]
```
