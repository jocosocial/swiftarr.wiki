# SiteEventsController

``` swift
struct SiteEventsController: SiteControllerUtils 
```

## Inheritance

[`SiteControllerUtils`](/swiftdocs/SiteControllerUtils)

## Methods

### `registerRoutes(_:)`

``` swift
func registerRoutes(_ app: Application) throws 
```

### `eventsPageHandler(_:)`

Shows a day's worth events. Always attempts to show events from a day on the actual cruise. Uses `Settings.shared.cruiseStartDate`
for cruise dates; the ingested schedule should have events for that day and the next 7 days.

``` swift
func eventsPageHandler(_ req: Request) throws -> EventLoopFuture<View> 
```

Use the 'day' or 'cruiseday' query parameter to request which day to show. If no parameter given, uses the current day of week.

Query Parameters:

  - day=STRING&#9;&#9;&#9;One of: "sun" ... "sat". Can also use "1sat" for first Saturday (embarkation day), or "2sat" for the next Saturday.

  - cruiseday=INT&#9;&#9;Generally 1...8, where 1 is embarkation day.

### `eventsDownloadICSHandler(_:)`

``` swift
func eventsDownloadICSHandler(_ req: Request) throws -> EventLoopFuture<Response> 
```

### `eventsAddRemoveFavoriteHandler(_:)`

``` swift
func eventsAddRemoveFavoriteHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

### `buildEventICS(event:)`

Creates a iCalendar data file describing the given event. iCalendar is also known as VCALENDAR or an .ics file.
It's the thing most calendar event importers have standardized on for data interchange.

``` swift
func buildEventICS(event: EventData) -> String 
```

### `icsEscapeString(_:)`

``` swift
func icsEscapeString(_ str: String) -> String 
```
