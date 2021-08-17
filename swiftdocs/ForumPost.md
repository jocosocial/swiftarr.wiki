# ForumPost

An individual post within a `Forum`. A ForumPost must contain either text
content or image content, or both.

``` swift
final class ForumPost: Model 
```

## Inheritance

[`ContentFilterable`](/swiftdocs/ContentFilterable), `Model`, [`Reportable`](/swiftdocs/Reportable), [`UserBookmarkable`](/swiftdocs/UserBookmarkable)

## Initializers

### `init()`

``` swift
init() 
```

### `init(forum:author:text:images:)`

Initializes a new ForumPost.

``` swift
init(
        forum: Forum,
        author: User,
        text: String,
        images: [String]? = nil
    ) throws 
```

#### Parameters

  - forum: The post's forum.
  - author: The author of the post.
  - text: The text content of the post.
  - image: The filename of any image content of the post.

## Properties

### `bookmarkBarrelType`

The barrel type for `ForumPost` bookmarking.

``` swift
var bookmarkBarrelType: BarrelType 
```

### `reportType`

The barrel type for `ForumPost` bookmarking.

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
static let schema = "forumposts"
```

### `id`

The post's ID. Sorting posts in a thread by ID should produce the correct ordering, but
post IDs are unique through all forums, and won't be sequential in any forum.

``` swift
@ID(custom: "id") var id: Int?
```

### `text`

The text content of the post.

``` swift
@Field(key: "text") var text: String
```

### `images`

The filenames of any images for the post.

``` swift
@Field(key: "images") var images: [String]?
```

### `moderationStatus`

Moderators can set several statuses on forumPosts that modify editability and visibility.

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

### `forum`

The parent `Forum` of the post.

``` swift
@Parent(key: "forum") var forum: Forum
```

### `author`

The parent `User`  who authored the post.

``` swift
@Parent(key: "author") var author: User
```

### `edits`

The child `ForumPostEdit` accountability records of the post.

``` swift
@Children(for: \.$post) var edits: [ForumPostEdit]
```

### `likes`

The sibling `User`s who have "liked" the post.

``` swift
@Siblings(through: PostLikes.self, from: \.$post, to: \.$user) var likes
```

## Methods

### `bookmarkIDString()`

``` swift
func bookmarkIDString() throws -> String 
```

### `contentTextStrings()`

``` swift
func contentTextStrings() -> [String] 
```
