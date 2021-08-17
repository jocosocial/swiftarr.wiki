# UserNotificationCountData

``` swift
struct UserNotificationCountData: Content 
```

## Inheritance

`Content`

## Initializers

### `init(user:newFezCount:newSeamailCount:newAnnouncementCount:activeAnnouncementCount:nextEvent:)`

``` swift
init(user: User, newFezCount: Int, newSeamailCount: Int, newAnnouncementCount: Int, activeAnnouncementCount: Int, nextEvent: Date?) 
```

### `init()`

``` swift
init() 
```

## Properties

### `newAnnouncementCount`

Count of announcements the user has not yet seen.

``` swift
var newAnnouncementCount: Int
```

### `activeAnnouncementCount`

Count of all active announcements.

``` swift
var activeAnnouncementCount: Int
```

### `twarrtMentionCount`

Number of twarrts that @mention the user.

``` swift
var twarrtMentionCount: Int
```

### `newTwarrtMentionCount`

Number of twarrt @mentions that the user has not read (by visiting the twarrt mentions endpoint; reading twarrts in the regular feed doesn't count).

``` swift
var newTwarrtMentionCount: Int
```

### `forumMentionCount`

Number of forum posts that @mention the user.

``` swift
var forumMentionCount: Int
```

### `newForumMentionCount`

Number of forum post @mentions the user has not read.

``` swift
var newForumMentionCount: Int
```

### `newSeamailMessageCount`

Count of \# of Seamail threads with new messages. NOT total \# of new messages-a single seamail thread with 10 new messages counts as 1.

``` swift
var newSeamailMessageCount: Int
```

### `newFezMessageCount`

Count of \# of Fezzes with new messages

``` swift
var newFezMessageCount: Int
```

### `nextFollowedEventTime`

The start time of the earliest event that the user has followed with a start time \> now.

``` swift
var nextFollowedEventTime: Date?
```
