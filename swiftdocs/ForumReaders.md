# ForumReaders

A `Pivot` holding a siblings relation between a `User` and a `Forum`. The pivot tracks how many posts the user has read in the forum.

``` swift
final class ForumReaders: Model 
```

## Inheritance

`Model`

## Initializers

### `init()`

``` swift
init() 
```

### `init(_:_:)`

Initializes a new `ForumReaders` pivot. The pivot's readCount gets initialized to 0.

``` swift
init(_ user: User, _ forum: Forum) throws 
```

#### Parameters

  - user: The associated `User` model.
  - forum: The associated `Forum` model.

## Properties

### `schema`

``` swift
static let schema = "forum+readers"
```

### `id`

The ID of the pivot.

``` swift
@ID(key: .id) var id: UUID?
```

### `readCount`

How many posts in this forum that this user has read.

``` swift
@Field(key: "read_count") var readCount: Int
```

### `user`

The associated `User` who has read the forum..

``` swift
@Parent(key: "user") var user: User
```

### `forum`

The `Forum` the user has read.

``` swift
@Parent(key: "forum") var forum: Forum
```
