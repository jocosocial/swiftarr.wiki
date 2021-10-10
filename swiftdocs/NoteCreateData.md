# NoteCreateData

Used to create a `UserNote` when viewing a user's profile.

``` swift
public struct NoteCreateData: Content 
```

Required by: `/api/v3/users/ID/note`

See `UsersController.noteCreateHandler(_:data:)`.

## Inheritance

`Content`

## Properties

### `note`

The text of the note.

``` swift
var note: String
```
