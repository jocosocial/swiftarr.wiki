# Forum

A collection of `ForumPost`s on a single topic. Only the `.creatorID` user
or one with .accessLevel of `.moderator` or above can edit a forum's title
or place it into a locked state.

``` swift
final class Forum: Model 
```

> 

## Inheritance

`Model`, [`Reportable`](/swiftdocs/Reportable), [`UserBookmarkable`](/swiftdocs/UserBookmarkable)

## Initializers

### `init()`

``` swift
init() 
```

### `init(title:category:creator:isLocked:)`

Initializes a new Forum.

``` swift
init(
        title: String,
        category: Category,
        creator: User,
        isLocked: Bool = false
    ) throws 
```

#### Parameters

  - title: The title for the forum.
  - categoryID: The category to which the forum belongs.
  - creatorID: The ID of the creator of the forum.
  - isLocked: Whether the forum is administratively locked.

## Properties

### `bookmarkBarrelType`

The barrel type for `Twarrt` bookmarking.

``` swift
var bookmarkBarrelType: BarrelType 
```

### `reportType`

The report type for `Forum` reports.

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
static let schema = "forums"
```

### `id`

The forum's ID.

``` swift
@ID(key: .id) var id: UUID?
```

### `title`

The title of the forum.

``` swift
@Field(key: "title") var title: String
```

### `moderationStatus`

Moderators can set several statuses on forums that modify editability and visibility.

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

### `category`

The parent `Category` of the forum.

``` swift
@Parent(key: "category_id") var category: Category
```

### `creator`

The parent `User` who created the forum.

``` swift
@Parent(key: "creator_id") var creator: User
```

### `posts`

The child `ForumPost`s within the forum.

``` swift
@Children(for: \.$forum) var posts: [ForumPost]
```

### `readers`

The `ForumReaders` pivots contain read counts for each user who has read this forum thread.

``` swift
@Siblings(through: ForumReaders.self, from: \.$forum, to: \.$user) var readers: [User]
```

### `edits`

The child `ForumEdit` accountability records of the forum.

``` swift
@Children(for: \.$forum) var edits: [ForumEdit]
```

## Methods

### `bookmarkIDString()`

``` swift
func bookmarkIDString() throws -> String 
```
