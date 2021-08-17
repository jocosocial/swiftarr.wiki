# FezParticipant

A `Pivot` holding a siblings relation between `User` and `FriendlyFez`.

``` swift
final class FezParticipant: Model 
```

## Inheritance

`Model`

## Initializers

### `init()`

``` swift
init() 
```

### `init(_:_:)`

Initializes a new `FezParticipant` pivot.

``` swift
init(_ user: User, _ post: FriendlyFez) throws 
```

#### Parameters

  - user: The left hand `User` model.
  - post: The right hand `FriendlyFez` model.

## Properties

### `schema`

``` swift
static let schema = "fez+participants"
```

### `id`

The ID of the pivot.

``` swift
@ID(key: .id) var id: UUID?
```

### `readCount`

How many posts in this fez that this user has read. Used by the notification lifecycle and
to scroll the post view to show the first unread message.

``` swift
@Field(key: "read_count") var readCount: Int
```

### `hiddenCount`

How many posts in this fez that this user cannot see, due to mutes and blocks.

``` swift
@Field(key: "hidden_count") var hiddenCount: Int
```

### `user`

The associated `User` who likes this.

``` swift
@Parent(key: "user") var user: User
```

### `fez`

The associated `FriendlyFez` the user is a member of.

``` swift
@Parent(key: "friendly_fez") var fez: FriendlyFez
```
