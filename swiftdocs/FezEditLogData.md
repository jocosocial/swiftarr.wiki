# FezEditLogData

Used to return `FriendlyFezEdit` data for moderators. The only primary data an edit stores is the title, info, and location text fields.

``` swift
public struct FezEditLogData: Content 
```

Included in:

  - `FezModerationData`

Returned by:

  - `GET /api/v3/mod/fez/ID`

## Inheritance

`Content`

## Initializers

### `init(_:on:)`

``` swift
init(_ edit: FriendlyFezEdit, on req: Request) throws 
```

## Properties

### `fezID`

The ID of the fez.

``` swift
var fezID: UUID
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

Who initiated the edit. Usually the fez creator, but could be a moderator. Note that the saved edit shows the state BEFORE the edit,
therefore the 'author' here changed the contents to those of the NEXT edit (or to the current state).

``` swift
var author: UserHeader
```

### `title`

The title of the fez just before `author` edited it.

``` swift
var title: String
```

### `info`

The info field just before `author` edited it.

``` swift
var info: String
```

### `location`

The location field just before `author` edited it.

``` swift
var location: String
```
