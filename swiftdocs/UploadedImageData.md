# UploadedImageData

Used to return a filename for an uploaded image.

``` swift
struct UploadedImageData: Content 
```

Returned by: `POST /api/v3/user/image`

See `UserController.imageHandler(_:data:)`

## Inheritance

`Content`

## Properties

### `filename`

The generated name of the uploaded image.

``` swift
var filename: String
```
