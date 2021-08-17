# Announcement

Admins can create Announcements, which are text strings intended to be shown to all users. All announcements have a 'display until' time,
and are considered 'active' until their display until time expires.

``` swift
final class Announcement: Model 
```

Announcement IDs are ints, and increase with each announcement created. The `User` model stores the highest Announcement ID the user
has seen.

Announcements are global, and are retrieveable while logged out. However, endpoints returning announcement data will only return all active
announcements for logged-out users. Logged-in users will additionally get data indicating which announcements are unread. Clients may implement
local solutions for determining which announcements are unread for logged-out users.

## Inheritance

`Model`

## Initializers

### `init()`

``` swift
init() 
```

### `init(author:text:displayUntil:)`

Initializes a new Announcement.

``` swift
init(author: User, text: String, displayUntil: Date) throws 
```

#### Parameters

  - author: The author of the Announcement.
  - text: The text content of the Announcement.

## Properties

### `schema`

``` swift
static let schema = "announcements"
```

### `id`

The announcement's ID.

``` swift
@ID(custom: "id") var id: Int?
```

### `text`

The text content of the announcement.

``` swift
@Field(key: "text") var text: String
```

### `displayUntil`

The announcement is considered 'active' until this time. Most API endpoints only return info on active announcements.

``` swift
@Field(key: "display_until") var displayUntil: Date
```

### `createdAt`

Timestamp of the model's creation, set automatically.

``` swift
@Timestamp(key: "created_at", on: .create) var createdAt: Date?
```

### `updatedAt`

Timestamp of the model's last update, set automatically.

``` swift
@Timestamp(key: "updated_at", on: .update) var updatedAt: Date?
```

### `deletedAt`

Timestamp of the model's soft-deletion, set automatically.

``` swift
@Timestamp(key: "deleted_at", on: .delete) var deletedAt: Date?
```

### `author`

The parent `User`  who authored the announcement.

``` swift
@Parent(key: "author") var author: User
```
