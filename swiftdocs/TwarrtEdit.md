# TwarrtEdit

When a `Twarrt` is edited, a `TwarrtEdit` is created and associated with the
twarrt.

``` swift
final class TwarrtEdit: Model 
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

### `init(twarrt:editor:)`

Initializes a new TwarrtEdit with the current contents of a twarrt.. Call on the twarrt BEFORE editing it
to save previous contents.

``` swift
init(twarrt: Twarrt, editor: User) throws
```

#### Parameters

  - twarrt: The Twarrt that will be edited.

## Properties

### `schema`

``` swift
static let schema = "twarrtedits"
```

### `id`

The edit's ID.

``` swift
@ID(key: .id) var id: UUID?
```

### `text`

The previous contents of the post.
The previous text of the post.

``` swift
@Field(key: "text") var text: String
```

### `images`

The previous images, if any.

``` swift
@Field(key: "images") var images: [String]?
```

### `createdAt`

Timestamp of the model's creation, set automatically.

``` swift
@Timestamp(key: "created_at", on: .create) var createdAt: Date?
```

### `twarrt`

The ID of the twarrt that was edited.

``` swift
@Parent(key: "twarrt") var twarrt: Twarrt
```

### `editor`

The `User` that performed the edit.

``` swift
@Parent(key: "editor") var editor: User
```
