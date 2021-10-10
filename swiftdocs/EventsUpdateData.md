# EventsUpdateData

Used to update the `Event` database.

``` swift
public struct EventsUpdateData: Content 
```

Required by: `POST /api/v3/events/update`

See `EventController.eventsUpdateHandler(_:data:)`.

## Inheritance

`Content`

## Properties

### `schedule`

The `.ics` event schedule file.

``` swift
var schedule: String
```
