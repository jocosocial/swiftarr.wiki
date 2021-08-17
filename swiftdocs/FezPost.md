# FezPost

An individual post within a `FriendlyFez` discussion. A FezPost must contain
either text content or image content, or both.

``` swift
final class FezPost: Model 
```

## Inheritance

[`ContentFilterable`](/swiftdocs/ContentFilterable), `Model`, [`Reportable`](/swiftdocs/Reportable)

## Initializers

### `init()`

``` swift
init() 
```

### `init(fez:author:text:image:)`

Initializes a new FezPost.

``` swift
init(
        fez: FriendlyFez,
        author: User,
        text: String,
        image: String?
    ) throws 
```

#### Parameters

  - fezID: The ID of the post's FriendlyFez.
  - authorID: The ID of the author of the post.
  - text: The text content of the post.
  - image: The filename of any image content of the post.

## Properties

### `reportType`

The report type for `FezPost` reports.

``` swift
var reportType: ReportType 
```

### `authorUUID`

Standardizes how to get the author ID of a Reportable object.

``` swift
var authorUUID: UUID 
```

### `autoQuarantineThreshold`

No auto quarantine for fez posts.

``` swift
var autoQuarantineThreshold: Int 
```

### `schema`

``` swift
static let schema = "fezposts"
```

### `id`

The post's ID.

``` swift
@ID(custom: "id") var id: Int?
```

### `text`

The text content of the post.

``` swift
@Field(key: "text") var text: String
```

### `image`

The filename of any image content of the post. FezPosts are limited to one image, and "closed" Fez types cannot have any.

``` swift
@Field(key: "image") var image: String?
```

### `moderationStatus`

Moderators can set several statuses on fezPosts that modify editability and visibility.

``` swift
@Enum(key: "mod_status") var moderationStatus: ContentModerationStatus
```

### `createdAt`

Timestamp of the model's creation, set automatically.

``` swift
@Timestamp(key: "created_at", on: .create) var createdAt: Date?
```

### `updatedAt`

Timestamp of the model's last update, set automatically.

``` swift
@Timestamp(key: "updated_at", on: .update) var updatedAt: Date?
```

### `deletedAt`

Timestamp of the model's soft-deletion, set automatically.

``` swift
@Timestamp(key: "deleted_at", on: .delete) var deletedAt: Date?
```

### `fez`

The `FriendlyFez` to which the post belongs.

``` swift
@Parent(key: "friendly_fez") var fez: FriendlyFez
```

### `author`

The post's author.

``` swift
@Parent(key: "author") var author: User
```

## Methods

### `contentTextStrings()`

``` swift
func contentTextStrings() -> [String] 
```
