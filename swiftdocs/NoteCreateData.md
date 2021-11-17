# NoteCreateData

Used to create a `UserNote` when viewing a user's profile. Also used to create a Karaoke song log entry.

``` swift
public struct NoteCreateData: Content 
```

Required by:

  - `/api/v3/users/:userID/note`

  - `/api/v3/karaoke/:songID/logperformance`

See `UsersController.noteCreateHandler(_:data:)`.

## Inheritance

`Content`, `RCFValidatable`

## Properties

### `note`

The text of the note.

``` swift
var note: String
```

## Methods

### `runValidations(using:)`

``` swift
func runValidations(using decoder: ValidatingDecoder) throws 
```
