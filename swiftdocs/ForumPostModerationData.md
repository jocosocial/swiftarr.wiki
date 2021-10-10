# ForumPostModerationData

Used to return data a moderator needs to moderate a twarrt.

``` swift
public struct ForumPostModerationData: Content 
```

Returned by:

  - `GET /api/v3/mod/forumPost/id`

See `ModerationController.forumPostModerationHandler(_:)`

## Inheritance

`Content`

## Properties

### `forumPost`

The post in question

``` swift
var forumPost: PostDetailData
```

### `isDeleted`

TRUE if the post has been soft-deleted (A soft-deleted post appears deleted, doesn't appear in its forum or in searches,

``` swift
var isDeleted: Bool
```

### `moderationStatus`

The moderation status of this post. Whether the post has been locked or quarantined.

``` swift
var moderationStatus: ContentModerationStatus
```

### `edits`

Previous edits to the post, along with the editors and timestamps.

``` swift
var edits: [PostEditLogData]
```

### `reports`

User reports against this post.

``` swift
var reports: [ReportModerationData]
```
