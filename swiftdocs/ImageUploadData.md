# ImageUploadData

Used to upload an image file or refer to an already-uploaded image. Either `filename` or `image` should always be set.
If both are set, `filename` is ignored and `image` is processed and saved with a new name. A more Swift-y way to do this
would be an Enum with associated values, except Codable support becomes a pain and makes it difficult to understand
what the equivalent JSON struct will look like.

``` swift
public struct ImageUploadData: Content 
```

Required by: `POST /api/v3/user/image`
Incorporated into `PostContentData`, which is in turn required by several routes.

See `UserController.imageHandler(_:data)`.

## Inheritance

`Content`

## Initializers

### `init?(_:_:)`

Failable initializer; either filename or image must be non-nil and non-empty.

``` swift
init?(_ filename: String?, _ image: Data?) 
```

## Properties

### `filename`

The filename of an existing image previously uploaded to the server. Ignored if image is set.

``` swift
var filename: String?
```

### `image`

The image in `Data` format.

``` swift
var image: Data?
```
