# PostLikes

A `Pivot` holding a siblings relation between `User` and `ForumPost`.

``` swift
final class PostLikes: Model 
```

## Inheritance

`Model`

## Initializers

### `init()`

``` swift
init() 
```

### `init(_:_:)`

Initializes a new PostLikes pivot.

``` swift
init(_ user: User, _ post: ForumPost) throws 
```

#### Parameters

  - user: The left hand `User` model.
  - post: The right hand `ForumPost` model.

### `init(_:_:likeType:)`

Convenience initializer to provide `.likeType` initializaion.

``` swift
convenience init(_ user: User, _ post: ForumPost, likeType: LikeType) throws 
```

#### Parameters

  - user: The left hand `User` model.
  - post: The right hand `ForumPost` model.
  - likeType: The type of like reaction for this pivot.

## Properties

### `schema`

``` swift
static let schema = "post+likes"
```

### `id`

The ID of the pivot.

``` swift
@ID(key: .id) var id: UUID?
```

### `likeType`

The type of like reaction. Needs to be optional to conform to `ModifiablePivot`'s
required `init(_:​_:​)`.

``` swift
@Field(key: "liketype") var likeType: LikeType?
```

### `user`

The associated `User` who likes this.

``` swift
@Parent(key: "user") var user: User
```

### `post`

The associated `ForumPost` that was liked.

``` swift
@Parent(key: "forumPost") var post: ForumPost
```
