# Twarrt

An individual post within the Twit-arr stream. A Twarrt must contain either text
content or image content, or both.

``` swift
final class Twarrt: Model 
```

## Inheritance

[`ContentFilterable`](/swiftdocs/ContentFilterable), `Model`, [`Reportable`](/swiftdocs/Reportable), [`UserBookmarkable`](/swiftdocs/UserBookmarkable)

## Initializers

### `init()`

``` swift
init() 
```

### `init(author:text:images:replyTo:)`

Initialized a new Twarrt.

``` swift
init(
        author: User,
        text: String,
        images: [String]? = nil,
        replyTo: Twarrt? = nil
    ) throws 
```

#### Parameters

  - author: The author of the twarrt.
  - text: The text content of the twarrt.
  - image: The filename of any image content of the twarrt.
  - replyTo: The twarrt being replied to, if any.

## Properties

### `bookmarkBarrelType`

The barrel type for `Twarrt` bookmarking.

``` swift
var bookmarkBarrelType: BarrelType 
```

### `reportType`

The type for `Twarrt` reports.

``` swift
var reportType: ReportType 
```

### `authorUUID`

``` swift
var authorUUID: UUID 
```

### `autoQuarantineThreshold`

``` swift
var autoQuarantineThreshold: Int 
```

### `schema`

``` swift
static let schema = "twarrts"
```

### `id`

The twarrt's ID.

``` swift
@ID(custom: "id") var id: Int?
```

### `text`

The text content of the twarrt.

``` swift
@Field(key: "text") var text: String
```

### `images`

The filenames of any images for the post.

``` swift
@Field(key: "images") var images: [String]?
```

### `moderationStatus`

Moderators can set several statuses on twarrts that modify editability and visibility.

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

### `author`

The twarrt's author.

``` swift
@Parent(key: "author") var author: User
```

### `replyTo`

The twarrt being replied to, if any.

``` swift
@OptionalParent(key: "reply_to") var replyTo: Twarrt?
```

### `edits`

The child `TwarrtEdit` accountability records of the twarrt.

``` swift
@Children(for: \.$twarrt) var edits: [TwarrtEdit]
```

### `likes`

The sibling `User`s who have "liked" the twarrt.

``` swift
@Siblings(through: TwarrtLikes.self, from: \.$twarrt, to: \.$user) var likes: [User]
```

## Methods

### `contentTextStrings()`

``` swift
func contentTextStrings() -> [String] 
```

### `bookmarkIDString()`

``` swift
func bookmarkIDString() throws -> String 
```
