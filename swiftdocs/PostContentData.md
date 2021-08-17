# PostContentData

Used to create or update a `ForumPost` or `Twarrt`.

``` swift
struct PostContentData: Content 
```

Required by:

  - `POST /api/v3/forum/ID/create`

  - `POST /api/v3/forum/post/ID`

  - `POST /api/v3/forum/post/ID/update`

  - `POST /api/v3/twitarr/create`

  - `POST /api/v3/twitarr/ID/reply`

  - `POST /api/v3/twitarr/ID/update`

  - `POST /api/v3/fez/ID/post`

See `ForumController.postUpdateHandler(_:data:)`.

## Inheritance

`Content`, [`RCFValidatable`](/swiftdocs/RCFValidatable)

## Properties

### `text`

The new text of the forum post.

``` swift
var text: String
```

### `images`

An array of up to 4 images (1 when used in a Fez post). Each image can specify either new image data or an existing image filename.
For new posts, images will generally contain all new image data. When editing existing posts, images may contain a mix of new and existing images.
Reorder ImageUploadDatas to change presentation order. Set images to \[\] to remove images attached to post when editing.

``` swift
var images: [ImageUploadData]
```

## Methods

### `runValidations(using:)`

``` swift
func runValidations(using decoder: ValidatingDecoder) throws 
```
