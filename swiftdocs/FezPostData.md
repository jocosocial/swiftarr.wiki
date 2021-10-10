# FezPostData

Used to return a `FezPost`'s data.

``` swift
public struct FezPostData: Content 
```

Returned by:

  - `GET /api/v3/fez/ID`

  - `POST /api/v3/fez/ID/post`

  - `POST /api/v3/fez/ID/post/ID/delete`

See: `FezController.fezHandler(_:)`, `FezController.postAddHandler(_:data:)`,
`FezController.postDeleteHandler(_:)`.

## Inheritance

`Content`

## Initializers

### `init(post:)`

``` swift
init(post: FezPost) throws 
```

## Properties

### `postID`

The ID of the fez post.

``` swift
var postID: Int
```

### `authorID`

The ID of the fez post's author.

``` swift
var authorID: UUID
```

### `text`

The text content of the fez post.

``` swift
var text: String
```

### `timestamp`

The time the post was submitted.

``` swift
var timestamp: Date
```

### `image`

The image content of the fez post.

``` swift
var image: String?
```
