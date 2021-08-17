# EventParser

Parser for a sched.com `.ics` file, based on https:​//jococruise2019.sched.com export.

``` swift
final class EventParser 
```

## Properties

### `dateFormatter`

A `DateFormatter` for converting sched.com's non-standard date strings to a `Date`.

``` swift
let dateFormatter: DateFormatter 
```

## Methods

### `parse(_:)`

Parses an array of raw sched.com `.ics` strings to an `Event` array.

``` swift
func parse(_ dataString: String) -> [Event] 
```

#### Parameters

  - icsArray: Array of strings from a sched.com `.ics` export.
  - connection: The connection to a database.

#### Returns

`[Event]` containing the events.

### `makeEvent(from:)`

Creates an `Event` from an array of the raw lines appearing between `BEGIN:​VEVENT` and
`END:​VEVENT` lines in a sched.com `.ics` file. Escape characters that may appear in
"SUMMARY", "DESCRIPTION" and "LOCATION" values are stripped.

``` swift
func makeEvent(from components: [String]) -> Event? 
```

#### Parameters

  - components: `[String]` containing the lines to be processed.

#### Returns

`Event` if the date strings could be parsed, else `nil`.
