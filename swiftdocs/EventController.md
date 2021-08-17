# EventController

The collection of `/api/v3/events/*` route endpoints and handler functions related
to the event schedule.

``` swift
struct EventController: APIRouteCollection 
```

## Inheritance

[`APIRouteCollection`](/swiftdocs/APIRouteCollection)

## Methods

### `registerRoutes(_:)`

Required. Registers routes to the incoming router.

``` swift
func registerRoutes(_ app: Application) throws 
```

### `eventsHandler(_:)`

`GET /api/v3/events`

``` swift
func eventsHandler(_ req: Request) throws -> EventLoopFuture<[EventData]> 
```

Retrieve a list of scheduled events. By default, this retrieves the entire event schedule.

Query Parameters:

  - cruiseday=INT&#9;&#9;Embarkation day is day 1, value should be  less than or equal to `Settings.shared.cruiseLengthInDays`, which will be 8 for the 2022 cruise.

  - day=STRING&#9;&#9;&#9;3 letter day of week abbreviation e.g. "TUE" .Returns events for that day *of the cruise in 2022* "SAT" returns events for embarkation day while
    the current date is earlier than embarkation day, then it returns events for disembarkation day.

  - ?date=DATE&#9;&#9;&#9;Returns events occurring on the given day. Empty list if there are no cruise events on that day.

  - ?time=DATE&#9;&#9;&#9;Returns events whose startTime is earlier (or equal) to DATE and endTime is later than DATE. Note that this will often include 'all day' events.

  - ?type=\[official, shadow\]&#9;Only returns events matching the selected type.

  - ?match=STRING&#9;&#9;Returns events whose title or description contain the given string.

The `?day=STRING` query parameter is intended to make it easy to get schedule events returned even when the cruise is not occurring, for ease of testing..
The day and date parameters actually return events from 3AM on the given day until 3AM the next day--some events start after midnight and tend to get lost by those
looking at daily schedules.

All the above parameters filter the set of `EventData` objects that get returned. Onlly one of \[day, date, time\] may be used.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Returns

`[EventData]` containing all events.

### `singleEventHandler(_:)`

`GET /api/v3/events/ID`

``` swift
func singleEventHandler(_ req: Request) throws -> EventLoopFuture<EventData> 
```

Retrieve a single event from its ID.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Returns

`EventData` containing  event info.

### `eventsUpdateHandler(_:)`

`POST /api/v3/events/update`

``` swift
func eventsUpdateHandler(_ req: Request) throws -> EventLoopFuture<[EventData]> 
```

Updates the `Event` database from an `.ics` file.

> 

#### Parameters

  - req: The incoming `Request`, provided automatically.
  - data: `EventUpdateData` containing an updated event schedule.

#### Throws

403 Forbidden if the user is not an admin.

#### Returns

`[EventData]` containing the events that were updated or added.

### `favoriteAddHandler(_:)`

`POST /api/v3/events/ID/favorite`

``` swift
func favoriteAddHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Add the specified `Event` to the user's tagged events list.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Returns

201 Created on success.

### `favoriteRemoveHandler(_:)`

`POST /api/v3/events/ID/favorite/remove`
`DELETE /api/v3/events/ID/favorite`

``` swift
func favoriteRemoveHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Remove the specified `Event` from the user's tagged events list.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

400 error if the event was not favorited.

#### Returns

204 No Content on success.

### `favoritesHandler(_:)`

`GET /api/v3/events/favorites`

``` swift
func favoritesHandler(_ req: Request) throws -> EventLoopFuture<[EventData]> 
```

Retrieve the `Event`s in the user's taggedEvent barrel, sorted by `.startTime`.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Returns

`[EventData]` containing the user's favorited events.
