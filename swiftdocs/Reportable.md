# Reportable

``` swift
protocol Reportable: Model 
```

## Inheritance

`Model`

## Default Implementations

### `isQuarantined`

``` swift
var isQuarantined: Bool 
```

### `fileReport(submitter:submitterMessage:on:)`

Creates and saves a Report. Reports are always submitted by the parent account of any sub-account.
A user may only file one report against a piece of content.
If enough reports are filed against the same piece of content, this function will mark the content auto-quarantined.

``` swift
func fileReport(submitter: User, submitterMessage: String, on req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

### `logIfModeratorAction(_:user:on:)`

If the change being made to the receiver is a mod exercising their mod powers, record the change in the ModeratorAction log.
If the change isn't the result of mod powers, do nothing. Most calls don't need to wait for completion, and can ignore the result.
Only call this function after you're sure the action is actually going to occur.

``` swift
@discardableResult func logIfModeratorAction(_ action: ModeratorActionType, user: User, on req: Request) -> EventLoopFuture<Void> 
```

### `reportableContentID()`

``` swift
func reportableContentID() throws -> String 
```

### `reportableContentID()`

``` swift
func reportableContentID() throws -> String 
```

## Requirements

### reportType

The type of report to use when reportong on this object type.

``` swift
var reportType: ReportType 
```

### authorUUID

The UUID of the content's author.

``` swift
var authorUUID: UUID 
```

### autoQuarantineThreshold

How many reports on this type of content must accrue before triggering auto-quarantine.

``` swift
var autoQuarantineThreshold: Int 
```

### moderationStatus

Things that can get reported can get moderated by the mod team. This shows the moderation status of the reportable item.

``` swift
var moderationStatus: ContentModerationStatus 
```

### isQuarantined

``` swift
var isQuarantined: Bool 
```

### reportableContentID()

The database ID of the content. Depending on `reportType`, this could encode either a UUID or an Int. Don't use this for concrete types
where the actual @id type is available.

``` swift
func reportableContentID() throws -> String
```

### fileReport(submitter:​submitterMessage:​on:​)

Creates a `Report` in the database, where the receiver is the reported content.

``` swift
func fileReport(submitter: User, submitterMessage: String, on req: Request) throws -> EventLoopFuture<HTTPStatus>
```

### logIfModeratorAction(\_:​user:​on:​)

``` swift
@discardableResult func logIfModeratorAction(_ action: ModeratorActionType, user: User, on req: Request) -> EventLoopFuture<Void>
```
