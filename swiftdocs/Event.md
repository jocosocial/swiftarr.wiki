# Event

An `Event` on the official schedule, imported from sched.com's `.ics` format.

``` swift
final class Event: Model 
```

## Inheritance

[`ContentFilterable`](/swiftdocs/ContentFilterable), `Model`, [`UserBookmarkable`](/swiftdocs/UserBookmarkable)

## Initializers

### `init()`

``` swift
init() 
```

### `init(startTime:endTime:title:description:location:eventType:uid:)`

Initializes a new Event.

``` swift
init(
        startTime: Date,
        endTime: Date,
        title: String,
        description: String,
        location: String,
        eventType: EventType,
        uid: String
    ) 
```

#### Parameters

  - startTime: The start time of the event.
  - endTime: The end time of the event.
  - title: The title of the event.
  - description: A description of the event.
  - location: The location of the event.
  - eventType: The designated type of event.
  - uid: The event's sched.com identifier.

## Properties

### `bookmarkBarrelType`

The barrel type for `Event` bookmarking.

``` swift
var bookmarkBarrelType: BarrelType 
```

### `schema`

``` swift
static let schema = "events"
```

### `id`

The event's ID.

``` swift
@ID(key: .id) var id: UUID?
```

### `uid`

The event's official identifier. (sched.com "UID")

``` swift
@Field(key: "uid") var uid: String
```

### `startTime`

The start time of the event. (sched.com "DTSTART")

``` swift
@Field(key: "startTime") var startTime: Date
```

### `endTime`

The end time of the event. (sched.com "DTEND")

``` swift
@Field(key: "endTime") var endTime: Date
```

### `title`

The title of the event. (sched.com "SUMMARY")

``` swift
@Field(key: "title") var title: String
```

### `info`

A description of the event. (sched.com "DESCRIPTION")

``` swift
@Field(key: "info") var info: String
```

### `location`

The location of the event. (sched.com "LOCATION")

``` swift
@Field(key: "location") var location: String
```

### `eventType`

The type of event. (sched.com "CATEGORIES")

``` swift
@Field(key: "eventType") var eventType: EventType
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

### `forum`

The ID of a forum associated with the event. I believe we want the forum to be the parent of the event
so the forum can keep existing even if the event is deleted.

``` swift
@OptionalParent(key: "forum_id") var forum: Forum?
```

## Methods

### `bookmarkIDString()`

``` swift
func bookmarkIDString() throws -> String 
```

### `contentTextStrings()`

``` swift
func contentTextStrings() -> [String] 
```
