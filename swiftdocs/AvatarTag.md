# AvatarTag

Inserts an <img> tag for the given user's avatar image. Presents a default image if the user doesn't have an image.
Note:​ If we implement identicons at the API level, users will always have images, and the 'generic user' image here is just a fallback.

``` swift
struct AvatarTag: LeafTag 
```

First parameter is the file name of the image, second optional parameter is the size of the <img> to produce. This tag will select the best size image to reference
based on the size of  the image tag it is being placed in. Only produces square image views.

Useage: \#avatar(imageFilename), \#avatar(imageFilename, 800)

## Inheritance

`LeafTag`

## Methods

### `render(_:)`

``` swift
func render(_ ctx: LeafContext) throws -> LeafData 
```
