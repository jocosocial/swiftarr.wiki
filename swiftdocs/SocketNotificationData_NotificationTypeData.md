# SocketNotificationData.NotificationTypeData

``` swift
enum NotificationTypeData: Content 
```

## Inheritance

`Content`

## Enumeration Cases

### `announcement`

A server-wide announcement has just been added.

``` swift
case announcement
```

### `fezUnreadMsg`

A participant in a Fez the user is a member of has posted a new message.

``` swift
case fezUnreadMsg
```

### `seamailUnreadMsg`

A participant in a Seamail thread the user is a member of has posted a new message.

``` swift
case seamailUnreadMsg
```

### `alertwordTwarrt`

A user has posted a Twarrt that contains a word this user has set as an alertword.

``` swift
case alertwordTwarrt
```

### `alertwordPost`

A user has posted a Forum Post that contains a word this user has set as an alertword.

``` swift
case alertwordPost
```

### `twarrtMention`

A user has posted a Twarrt that @mentions this user.

``` swift
case twarrtMention
```

### `forumMention`

A user has posted a Forum Post that @mentions this user.

``` swift
case forumMention
```

### `followedEventStarting`

An event the user is following is about to start. NOT CURRENTLY IMPLEMENTED. Plan is to add support for this as a bulk process that runs every 30 mins
at :25 and :55, giving all users following an event about to start a notification 5 mins before the event start time.

``` swift
case followedEventStarting
```
