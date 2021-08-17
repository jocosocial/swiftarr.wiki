# UserNotificationData

``` swift
struct UserNotificationData: Content 
```

## Inheritance

`Content`

## Properties

### `globalNotifications`

Include all the global notification data

``` swift
var globalNotifications: GlobalNotificationData
```

### `highestReadAnnouncementID`

Any announcements whose `id` is greater than this number are new announcements that haven't been seen by this user.

``` swift
var highestReadAnnouncementID: Int
```

### `twarrtMentions`

Twarrts that @mention the active user.

``` swift
let twarrtMentions: [UUID]
```

### `forumPostMentions`

Forum posts that @mention the active user

``` swift
let forumPostMentions: [Int]
```

### `newFezMessageCount`

Count of unseen Fez messages. --or perhaps this should be \# of Fezzes with new messages?

``` swift
let newFezMessageCount: Int
```
