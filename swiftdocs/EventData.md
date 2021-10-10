# EventData

Used to obtain an event's details.

``` swift
public struct EventData: Content 
```

Returned by:

  - `GET /api/v3/events`

  - `GET /api/v3/events/favorites`

See `EventController.eventsHandler(_:)`, `EventController.favoritesHandler(_:)`.

## Inheritance

`Content`

## Initializers

### `init(_:isFavorite:)`

``` swift
init(_ event: Event, isFavorite: Bool = false) throws 
```

## Properties

### `eventID`

The event's ID. This is the Swiftarr database record for this event.

``` swift
var eventID: UUID
```

### `uid`

The event's UID. This is the VCALENDAR/ICS File/sched.com identifier for this event--what calendar software uses to correllate whether 2 events are the same event.

``` swift
var uid: String
```

### `title`

The event's title.

``` swift
var title: String
```

### `description`

A description of the event.

``` swift
var description: String
```

### `startTime`

Starting time of the event

``` swift
var startTime: Date
```

### `endTime`

Ending time of the event.

``` swift
var endTime: Date
```

### `location`

The location of the event.

``` swift
var location: String
```

### `eventType`

The event category.

``` swift
var eventType: String
```

### `forum`

The event's associated `Forum`.

``` swift
var forum: UUID?
```

### `isFavorite`

Whether user has favorited event.

``` swift
var isFavorite: Bool
```
