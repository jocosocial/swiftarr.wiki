# ModeratorActionLogData

Returns data about an instance of a moderator using their mod powers to edit/delete a user's content, edit a user's profile fields, or change a user's privledges.

``` swift
public struct ModeratorActionLogData: Content 
```

## Inheritance

`Content`

## Initializers

### `init(action:on:)`

``` swift
init(action: ModeratorAction, on req: Request) throws 
```

## Properties

### `id`

The ID of this log entry

``` swift
var id: UUID
```

### `actionType`

What action the moderator took.

``` swift
var actionType: ModeratorActionType
```

### `contentType`

The type of content that got moderated:​ Twarrt, forum, forum post, fez, fez post, or user profile.

``` swift
var contentType: ReportType
```

### `contentID`

The ID of the content. Could be an Int or a UUID, dpeeneding on `contentType`

``` swift
var contentID: String
```

### `timestamp`

When the moderation actdion happened.

``` swift
var timestamp: Date
```

### `moderator`

The user that did the action

``` swift
var moderator: UserHeader
```

### `targetUser`

The original author of the content that was moderated.

``` swift
var targetUser: UserHeader
```
