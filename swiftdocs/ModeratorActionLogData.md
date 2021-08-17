# ModeratorActionLogData

Returns data about an instance of a moderator using their mod powers to edit/delete a user's content, edit a user's profile fields, or change a user's privledges.

``` swift
struct ModeratorActionLogData: Content 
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

``` swift
var id: UUID
```

### `actionType`

``` swift
var actionType: ModeratorActionType
```

### `contentType`

``` swift
var contentType: ReportType
```

### `contentID`

``` swift
var contentID: String
```

### `timestamp`

``` swift
var timestamp: Date
```

### `moderator`

``` swift
var moderator: UserHeader
```

### `targetUser`

``` swift
var targetUser: UserHeader
```
