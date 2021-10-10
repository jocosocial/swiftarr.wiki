# PostEditLogData

Used to return a `TwarrtEdit` or `ForumPost`'s data for moderators. The two models use the same data structure, as all the fields happen to be the same.

``` swift
public struct PostEditLogData: Content 
```

Included in:

  - `ForumPostModerationData`

  - `TwarrtModerationData`

Returned by:

  - `GET /api/v3/mod/twarrt/id`

## Inheritance

`Content`

## Initializers

### `init(edit:editor:)`

``` swift
init(edit: TwarrtEdit, editor: UserHeader) throws 
```

### `init(edit:editor:)`

``` swift
init(edit: ForumPostEdit, editor: UserHeader) throws 
```

## Properties

### `postID`

The ID of the post. Depending on context, could be a twarrtID or a forumPostID.

``` swift
var postID: Int
```

### `editID`

The ID of the edit.

``` swift
var editID: UUID
```

### `createdAt`

The timestamp of the post.

``` swift
var createdAt: Date
```

### `author`

Who initiated the edit. Usually the post author, but could be a moderator. Note that the saved edit shows the state BEFORE the edit,
therefore the 'author' here changed the contents to those of the NEXT edit (or to the current state).

``` swift
var author: UserHeader
```

### `text`

The text of the forum post.

``` swift
var text: String
```

### `images`

The filenames of the twarrt's optional images.

``` swift
var images: [String]?
```
