# ForumEdit

When a `Forum` is edited, a `ForumEdit` is created to save the previous title text.

``` swift
final class ForumEdit: Model 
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

### `init(forum:editor:)`

Initializes a new ForumEdit with the current title of a `Forum`. Call on the post BEFORE editing it
to save previous contents.

``` swift
init(forum: Forum, editor: User) throws
```

#### Parameters

  - forum: The Forum that will be edited.
  - editor: The User making the change.

## Properties

### `schema`

``` swift
static let schema = "forum_edits"
```

### `id`

The edit's ID.

``` swift
@ID(key: .id) var id: UUID?
```

### `title`

The previous title of the forum.

``` swift
@Field(key: "title") var title: String
```

### `createdAt`

Timestamp of the model's creation, set automatically.

``` swift
@Timestamp(key: "created_at", on: .create) var createdAt: Date?
```

### `forum`

The parent `Forum` of the edit.

``` swift
@Parent(key: "forum") var forum: Forum
```

### `editor`

The `User` that performed the edit.

``` swift
@Parent(key: "editor") var editor: User
```
