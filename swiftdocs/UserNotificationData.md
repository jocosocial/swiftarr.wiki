# UserNotificationData

Provides updates about server global state and the logged in user's notifications.
`userNotificationHandler()` is intended to be called frequently by clients (I mean, don't call it once a second).

``` swift
public struct UserNotificationData: Content 
```

Returned by AlertController.userNotificationHandler()

## Inheritance

`Content`

## Initializers

### `init(user:newFezCount:newSeamailCount:newAnnouncementCount:activeAnnouncementCount:nextEvent:disabledFeatures:)`

``` swift
init(user: User, newFezCount: Int, newSeamailCount: Int, newAnnouncementCount: Int, activeAnnouncementCount: Int, 
			nextEvent: Date?, disabledFeatures: [DisabledFeature]) 
```

### `init()`

``` swift
init() 
```

## Properties

### `serverTime`

Always an ISO 8601 date in UTC, like "2020-03-07T12:00:00Z"

``` swift
var serverTime: String
```

### `serverTimeOffset`

Server Time Zone offset, in seconds from UTC. One hour before UTC is -3600. EST  timezone is -18000.

``` swift
var serverTimeOffset: Int
```

### `serverTimeZone`

Human-readable time zone name, like "EDT"

``` swift
var serverTimeZone: String
```

### `disabledFeatures`

Features that are turned off by the server. If the `appName` for a feature is `all`, the feature is disabled at the API layer.
For all other appName values, the disable is just a notification that the client should not show the feature to users.
If the list is empty, no features have been deisabled.

``` swift
var disabledFeatures: [DisabledFeature]
```

### `activeAnnouncementCount`

Count of all active announcements

``` swift
var activeAnnouncementCount: Int
```

### `newAnnouncementCount`

All fields below this line will be 0 or null if called when not logged in.
Count of announcements the user has not yet seen. 0 if not logged in.

``` swift
var newAnnouncementCount: Int
```

### `twarrtMentionCount`

Number of twarrts that @mention the user. 0 if not logged in.

``` swift
var twarrtMentionCount: Int
```

### `newTwarrtMentionCount`

Number of twarrt @mentions that the user has not read (by visiting the twarrt mentions endpoint; reading twarrts in the regular feed doesn't count). 0 if not logged in.

``` swift
var newTwarrtMentionCount: Int
```

### `forumMentionCount`

Number of forum posts that @mention the user. 0 if not logged in.

``` swift
var forumMentionCount: Int
```

### `newForumMentionCount`

Number of forum post @mentions the user has not read. 0 if not logged in.

``` swift
var newForumMentionCount: Int
```

### `newSeamailMessageCount`

Count of \# of Seamail threads with new messages. NOT total \# of new messages-a single seamail thread with 10 new messages counts as 1. 0 if not logged in.

``` swift
var newSeamailMessageCount: Int
```

### `newFezMessageCount`

Count of \# of Fezzes with new messages. 0 if not logged in.

``` swift
var newFezMessageCount: Int
```

### `nextFollowedEventTime`

The start time of the earliest event that the user has followed with a start time \> now. nil if not logged in.

``` swift
var nextFollowedEventTime: Date?
```

### `alertWords`

For each alertword the user has, this returns data on hit counts for that word.

``` swift
var alertWords: [UserNotificationAlertwordData]
```
