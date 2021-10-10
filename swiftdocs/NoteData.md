# NoteData

Used to obtain the contents of a `UserNote` for display in a non-profile-viewing context.

``` swift
public struct NoteData: Content 
```

Returned by:

  - `GET /api/v3/user/notes`

  - `GET /api/v3/users/ID/note`

  - `POST /api/v3/user/note`

See `UserController.notesHandler(_:)`, `UserController.noteHandler(_:data:)`.

## Inheritance

`Content`

## Initializers

### `init(note:targetUser:)`

``` swift
init(note: UserNote, targetUser: User) throws 
```

## Properties

### `createdAt`

Timestamp of the note's creation.

``` swift
let createdAt: Date
```

### `updatedAt`

Timestamp of the note's last update.

``` swift
let updatedAt: Date
```

### `targetUser`

The user the note is written about. The target user does not get to see notes written about them.

``` swift
let targetUser: UserHeader
```

### `note`

The text of the note.

``` swift
var note: String
```
