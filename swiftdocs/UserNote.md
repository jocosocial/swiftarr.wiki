# UserNote

A `UserNote` is intended as a free-form test field that will appear on a `UserProfile`,
in which the viewing `User` can make notes about the profile's user.

``` swift
final class UserNote: Model 
```

It is not visible to the profile's owner nor to any other user; it is for the viewing
user's use only. In other words, different users viewing the same profile will each see
their own viewer-specific `UserNote` text.

## Inheritance

`Model`

## Initializers

### `init()`

``` swift
init() 
```

### `init(author:subject:note:)`

Creates a new UserNote.

``` swift
init(author: User, subject: User, note: String = "") throws 
```

#### Parameters

  - author: The note's author.
  - profile: The associated `UserProfile`.
  - note: The text of the note.

## Properties

### `schema`

``` swift
static let schema = "usernotes"
```

### `id`

The note's ID, provisioned automatically.

``` swift
@ID(key: .id) var id: UUID?
```

### `note`

The text of the note.

``` swift
@Field(key: "note") var note: String
```

### `createdAt`

Timestamp of the model's creation, set automatically.

``` swift
@Timestamp(key: "created_at", on: .create) var createdAt: Date?
```

### `updatedAt`

Timestamp of the model's last update, set automatically.

``` swift
@Timestamp(key: "updated_at", on: .update) var updatedAt: Date?
```

### `author`

The `User` owning the note.

``` swift
@Parent(key: "author") var author: User
```

### `noteSubject`

The `User`being written about. Don't confure these two fields\! Users do not get access to what others have written about them.

``` swift
@Parent(key: "note_subject") var noteSubject: User
```
