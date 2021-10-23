# UserNotificationAlertwordData

Returns status about a single Alertword, for either Twarrts of ForumPost hits on that word.
Used inside UserNotificationData.

``` swift
public struct UserNotificationAlertwordData: Content 
```

## Inheritance

`Content`

## Initializers

### `init(_:)`

``` swift
init(_ word: String) 
```

## Properties

### `alertword`

Will be one of the user's current alert keywords.

``` swift
var alertword: String
```

### `twarrtMentionCount`

The total number of twarrts that include this word since the first time anyone added this alertword. We record alert word hits in
a single global list that unions all users' alert word lists. A search for this alertword may return more hits than this number indicates.

``` swift
var twarrtMentionCount: Int
```

### `newTwarrtMentionCount`

The number of twarrts that include this alertword that the user has not yet seen. Calls to view twarrts with a "?search=" parameter that matches the
alertword will mark all twarrts containing this alertword as viewed.

``` swift
var newTwarrtMentionCount: Int
```

### `forumMentionCount`

The total number of forum posts that include this word since the first time anyone added this alertword.

``` swift
var forumMentionCount: Int
```

### `newForumMentionCount`

The number of forum posts that include this alertword that the user has not yet seen.

``` swift
var newForumMentionCount: Int
```
