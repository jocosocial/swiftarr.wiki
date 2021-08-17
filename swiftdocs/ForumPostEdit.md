# ForumPostEdit

When a `ForumPost` is edited, a `ForumPostEdit` is created and associated with the profile.

``` swift
final class ForumPostEdit: Model 
```

This is done for accountability purposes and the data collected is intended to be viewable
only by users with an access level of `.moderator` or above.

## Inheritance

`Model`

## Initializers

### `init()`

``` swift
init() 
```

### `init(post:)`

Initializes a new ForumEdit with the current contents of a post.. Call on the post BEFORE editing it
to save previous contents.

``` swift
init(post: ForumPost) throws
```

#### Parameters

  - post: The ForumPost that will be edited.

## Properties

### `schema`

``` swift
static let schema = "forum_post_edits"
```

### `id`

The edit's ID.

``` swift
@ID(key: .id) var id: UUID?
```

### `postText`

The previous text of the post.

``` swift
@Field(key: "post_text") var postText: String
```

### `images`

The previous images, if any.

``` swift
@Field(key: "images") var images: [String]?
```

### `createdAt`

Timestamp of the model's creation, set automatically.

``` swift
@Timestamp(key: "created_at", on: .create) var createdAt: Date?
```

### `post`

The parent `ForumPost` of the edit.

``` swift
@Parent(key: "post") var post: ForumPost
```

### `editor`

The `User` that performed the edit.

``` swift
@Parent(key: "editor") var editor: User
```
