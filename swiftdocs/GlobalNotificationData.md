# GlobalNotificationData

``` swift
struct GlobalNotificationData: Content 
```

## Inheritance

`Content`

## Properties

### `serverTime`

Always UTC with milliseconds, like "2020-03-07T12:​00:​00.001Z"

``` swift
let serverTime: Date
```

### `serverTimeOffset`

ISO 8601 time zone offset, like "-05:​00"

``` swift
let serverTimeOffset: String
```

### `serverTimeZone`

Human-readable time zone name, like "EDT"

``` swift
let serverTimeZone: String
```

### `latestAnnouncementIndex`

All active announcements

``` swift
let latestAnnouncementIndex: Int
```
