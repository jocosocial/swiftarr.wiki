# AnnouncementData

An announcement to display to all users.

``` swift
public struct AnnouncementData: Content 
```

> 

Returned by:

  - `GET /api/v3/notification/announcements`

  - `GET /api/v3/notification/announcement/ID` for admins/THO only.

## Inheritance

`Content`

## Initializers

### `init(from:authorHeader:)`

``` swift
init(from: Announcement, authorHeader: UserHeader) throws 
```

## Properties

### `id`

Only THO and admins need to send Announcement IDs back to the API (to modify or delete announcements, for example), but caching clients can still use the ID
to correlate announcements returned by the API with cached ones.

``` swift
var id: Int
```

### `author`

The author of the announcement.

``` swift
var author: UserHeader
```

### `text`

The contents of the announcement.

``` swift
var text: String
```

### `updatedAt`

When the announcement was last modified.

``` swift
var updatedAt: Date
```

### `displayUntil`

Announcements are considered 'active' until this time. After this time, `GET /api/v3/notification/announcements` will no longer return the announcement,
and caching clients should stop showing it to users.

``` swift
var displayUntil: Date
```

### `isDeleted`

TRUE if the announcement has been deleted. Only THO/admins can fetch deleted announcements; will always be FALSE for other users.

``` swift
var isDeleted: Bool
```
