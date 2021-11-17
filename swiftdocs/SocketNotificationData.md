# SocketNotificationData

Informs Notification WebSocket clients of a new notification.

``` swift
struct SocketNotificationData: Content 
```

Each notification is delivered as a JSON string, containing a type of announcement and a string appropriate for displaying to the user.
The string will be of the form, "User @authorName wrote a forum post that mentioned you."

## Inheritance

`Content`

## Initializers

### `init(_:info:)`

``` swift
init(_ type: NotificationType, info: String) 
```

## Properties

### `type`

The type of event that happened. See [[SocketNotificationData.NotificationTypeData]] for values.

``` swift
var type: NotificationTypeData
```

### `info`

A string describing what happened, suitable for adding to a notification alert.

``` swift
var info: String 
```
