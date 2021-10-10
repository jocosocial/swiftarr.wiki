# ReportModerationData

Used to return data about `Report`s submitted by users. Only Moderators and above have access.

``` swift
public struct ReportModerationData: Content 
```

Required by:

  - `GET /api/v3/mod/reports`

## Inheritance

`Content`

## Initializers

### `init(req:report:)`

``` swift
init(req: Request, report: Report) throws 
```

## Properties

### `id`

The id of the report.

``` swift
var id: UUID
```

### `type`

The type of content being reported

``` swift
var type: ReportType
```

### `reportedID`

The ID of the reported entity. Could resolve to an Int or a UUID, depending on the value of`type`.

``` swift
var reportedID: String
```

### `reportedUser`

The user that authored the content being reported..

``` swift
var reportedUser: UserHeader
```

### `submitterMessage`

Text the report author wrote when submitting the report.

``` swift
var submitterMessage: String?
```

### `author`

The user that submitted the report--NOT the user whose content is being reported.

``` swift
var author: UserHeader
```

### `handledBy`

The mod who handled (or closed) the report.

``` swift
var handledBy: UserHeader?
```

### `isClosed`

TRUE if the report has been closed by moderators.

``` swift
var isClosed: Bool
```

### `creationTime`

The time the submitter filed the report.

``` swift
var creationTime: Date
```

### `updateTime`

The last time the report has been modified.

``` swift
var updateTime: Date
```
