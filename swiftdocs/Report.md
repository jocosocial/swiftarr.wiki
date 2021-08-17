# Report

Twit-arr moderation relies in part on user-submitted reports of content and/or behavior
which does not conform to community standards. A `Report` can be submitted for Moderator
review on any of:​ an individual `Twarrt` or `ForumPost`, an entire `Forum`, a `FezPost`,
or a `User` (such as for general behavioral pattern, or their profile contents).

``` swift
final class Report: Model 
```

The `.submitterID` is always the user's primary user ID. An individual post can only be
reported once per primary user. There is no per user restriction on the number of reports
of a particular `Forum` or `User`.

The `.reportedID` field is a string value, because the entity being reported may have
either a UUID or an integer based ID, which is determined via the `.reportType`.

The lifecycle flow of `Report`s is:

  - Created by submitter

  - Viewed by a moderator in a list of open reports

  - Moderator takes the report (handledBy is set to the moderator's UUID). Other mods should be able to see the report is being handled.

  - Moderator modifies content, quarantines content, warns user, bans user, or takes some other action.

  - Moderator fills in actionTaken field and closes the report.

## Inheritance

`Model`

## Initializers

### `init()`

``` swift
init() 
```

### `init(reportedContent:submitter:submitterMessage:)`

Initializes a new Report.

``` swift
init<T: Reportable>(reportedContent: T, submitter: User, submitterMessage: String = "") throws 
```

#### Parameters

  - reportType: The type of entity reported.
  - reportedID: The ID of the entity reported.
  - submitter: The user submitting the report.
  - submitterMessage: An optional message from the submitter.

## Properties

### `schema`

``` swift
static let schema = "reports"
```

### `id`

The report's ID.

``` swift
@ID(key: .id) var id: UUID?
```

### `reportType`

The type of entity reported.

``` swift
@Field(key: "reportType") var reportType: ReportType
```

### `reportedID`

The ID of the entity reported. Could resolve to an Int or a UUID, depending on the value of`reportType`.

``` swift
@Field(key: "reportedID") var reportedID: String
```

### `submitterMessage`

An optional message from the submitter.

``` swift
@Field(key: "submitterMessage") var submitterMessage: String
```

### `actionGroup`

Set to a new UUID() when a Moderator starts handling one or more reports. Any mod actions the mod takes until these reports are closed
get tagged with this UUID. Reports may be closed without ever setting an action group.

``` swift
@Field(key: "action_group") var actionGroup: UUID?
```

### `isClosed`

The status of the report.

``` swift
@Field(key: "isClosed") var isClosed: Bool
```

### `createdAt`

Timestamp of the model's creation, set automatically.

``` swift
@Timestamp(key: "created_at", on: .create) var createdAt: Date?
```

### `updatedAt`

Timestamp of the model's last update, set automatically.

``` swift
@Timestamp(key: "updated_at", on: .update) var updatedAt: Date?
```

### `submitter`

The `User` submitting the report.

``` swift
@Parent(key: "author") var submitter: User
```

### `reportedUser`

The `User` whose content is being reported.

``` swift
@Parent(key: "reportedUser") var reportedUser: User
```

### `handledBy`

The  moderator-level`User`handling the report. Nil until a moderator starts handling the report.

``` swift
@OptionalParent(key: "handled_by") var handledBy: User?
```
