# ModeratorAction

Each time a moderator performs a moderation action--editing, locking, or deleting a post, forum, or fez, changing a user's access level, issuing a temp quarantine,
or other moderation-only activities, we log the action by creating one of these records in the database..

``` swift
final class ModeratorAction: Model 
```

This is done for accountability purposes and the data collected is intended to be viewable
only by users with an access level of `.moderator` or above.

## Inheritance

`Model`

## Initializers

### `init()`

``` swift
init() 
```

### `init(content:action:moderator:)`

Initializes a new ModeratorAction.

``` swift
init<T: Reportable>(content: T, action: ModeratorActionType, moderator: User) throws
```

#### Parameters

  - post: The Twarrt that will be edited.

## Properties

### `schema`

``` swift
static let schema = "moderator_actions"
```

### `id`

The edit's ID.

``` swift
@ID(key: .id) var id: UUID?
```

### `actionType`

The action taken.

``` swift
@Field(key: "action_type") var actionType: ModeratorActionType
```

### `contentType`

The type of content that got changed..

``` swift
@Field(key: "content_type") var contentType: ReportType
```

### `contentID`

The ID of the content that was affected, converted into a string. The actuial @id could be an Int or a UUID, depending on the value of `contentType`.

``` swift
@Field(key: "content_id") var contentID: String
```

### `actionGroup`

If the mod is in the process of handling reports when taking this action, this gets set to the reports' actionGroup, making it easier to correllate user reports amd mod actions.

``` swift
@Field(key: "action_group") var actionGroup: UUID?
```

### `createdAt`

Timestamp of the model's creation, set automatically.

``` swift
@Timestamp(key: "created_at", on: .create) var createdAt: Date?
```

### `actor`

The moderator that took the action.

``` swift
@Parent(key: "actor") var actor: User
```

### `target`

The user whose content got moderated

``` swift
@Parent(key: "target_user") var target: User
```
