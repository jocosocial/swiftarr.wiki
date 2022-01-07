# ForumEditLogData

Used to return `ForumEdit` data for moderators. ForumEdit only stores the title and category the forum had before the edit.

``` swift
public struct ForumEditLogData: Content 
```

Included in:

  - `ForumModerationData`

Returned by:

  - `GET /api/v3/mod/forum/id`

## Inheritance

`Content`

## Initializers

### `init(_:on:)`

``` swift
init(_ edit: ForumEdit, on req: Request) throws 
```

## Properties

### `forumID`

The ID of the forum.

``` swift
var forumID: UUID
```

### `editID`

The ID of the edit.

``` swift
var editID: UUID
```

### `createdAt`

The timestamp of the edit.

``` swift
var createdAt: Date
```

### `author`

Who initiated the edit. Usually the forum author, but could be a moderator. Note that the saved edit shows the state BEFORE the edit,
therefore the 'author' here changed the contents to those of the NEXT edit (or to the current state).

``` swift
var author: UserHeader
```

### `title`

The title of the forum just BEFORE `author` edited it.

``` swift
var title: String
```

### `categoryID`

The category the forum was in just BEFORE `author` edited it.

``` swift
var categoryID: UUID?
```
