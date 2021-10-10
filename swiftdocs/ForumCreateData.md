# ForumCreateData

Used to create a new `Forum`.

``` swift
public struct ForumCreateData: Content 
```

Required by: `POST /api/v3/forum/categories/ID/create`

See `ForumController.forumCreateHandler(_:data:)`.

## Inheritance

`Content`, `RCFValidatable`

## Properties

### `title`

The forum's title.

``` swift
var title: String
```

### `firstPost`

The first post in the forum.

``` swift
var firstPost: PostContentData
```

## Methods

### `runValidations(using:)`

``` swift
func runValidations(using decoder: ValidatingDecoder) throws 
```
