# FriendlyFezEdit

When the TEXT FIELDS of a `FriendlyFez` are edited, a `FriendlyFezEdit` is created to save the previous values of its text fields.
Edits that only modify other fields of a fez--start/end time, type of fez, min/max number of participants--do not cause a FriendlyFezEdit to be created.

``` swift
final class FriendlyFezEdit: Model 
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

### `init(fez:editor:)`

Initializes a new ForumEdit with the current title of a `Forum`. Call on the post BEFORE editing it
to save previous contents.

``` swift
init(fez: FriendlyFez, editor: User) throws
```

#### Parameters

  - forum: The Forum that will be edited.
  - editor: The User making the change.

## Properties

### `schema`

``` swift
static let schema = "fez_edits"
```

### `id`

The edit's ID.

``` swift
@ID(key: .id) var id: UUID?
```

### `title`

The previous title of the fez.

``` swift
@Field(key: "title") var title: String
```

### `info`

The previous info string for the fez.

``` swift
@Field(key: "info") var info: String
```

### `location`

The previous location string for the fez.

``` swift
@Field(key: "location") var location: String
```

### `createdAt`

Timestamp of the model's creation, set automatically.

``` swift
@Timestamp(key: "created_at", on: .create) var createdAt: Date?
```

### `fez`

The parent `FriendlyFez` that was edited..

``` swift
@Parent(key: "fez") var fez: FriendlyFez
```

### `editor`

The `User` that performed the edit.

``` swift
@Parent(key: "editor") var editor: User
```
