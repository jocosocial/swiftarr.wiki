# CreateEventForums

A `Migration` that creates `Forum`s for each `Event` in the schedule.

``` swift
struct CreateEventForums: Migration 
```

## Inheritance

`Migration`

## Methods

### `prepare(on:)`

Required by `Migration` protocol. Creates a set of forums for the schedule events.

``` swift
func prepare(on database: Database) -> EventLoopFuture<Void> 
```

#### Parameters

  - database: A connection to the database, provided automatically.

#### Returns

Void.

### `revert(on:)`

Required by `Migration` protocol, but this isn't a model update, so just return a
pre-completed `Future`.

``` swift
func revert(on database: Database) -> EventLoopFuture<Void> 
```

#### Parameters

  - database: A connection to the database, provided automatically.

#### Returns

Void.

### `buildEventPostText(_:)`

Builds a text string for posting to the Events forum thread for an Event. This post is created by `admin`.
On initial Events migration, each Event gets a thread in the Events category associated with it, and each thread
gets an initial post.

``` swift
func buildEventPostText(_ event: Event) -> String 
```

When Schedule Updating is added, schedule updates will need to modify the initial post for
events whose data get modified. The post modifications should include e.g. "UPDATED TIME" or
"UPDATED LOCATION".

#### Parameters

  - event: The event for which to produce a blurb.

#### Returns

A string suitable for adding to a ForumPost, describing the event.
