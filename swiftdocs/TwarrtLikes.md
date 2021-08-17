# TwarrtLikes

A `Pivot` holding a sibllings relation between `User` and `Twarrt`.

``` swift
final class TwarrtLikes: Model 
```

## Inheritance

`Model`

## Initializers

### `init()`

``` swift
init() 
```

### `init(_:_:)`

Initializes a new TwarrtLikes pivot.

``` swift
init(_ user: User, _ twarrt: Twarrt) throws
```

#### Parameters

  - user: The left hand `User` model.
  - twarrt: The right hand `Twarrt` model.

### `init(_:_:likeType:)`

Convenience initializer to provide `.likeType` initialization.

``` swift
convenience init(_ user: User, _ twarrt: Twarrt, likeType: LikeType) throws 
```

#### Parameters

  - user: The left hand `User` model.
  - twarrt: The right hand `Twarrt` model.
  - likeType: The type of like reaction for this pivot.

## Properties

### `schema`

``` swift
static let schema = "twarrt+likes"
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

### `twarrt`

The associated `Twarrt` that was liked.

``` swift
@Parent(key: "twarrt") var twarrt: Twarrt
```
