# CreateEvents

A `Migration` that imports the event schedule from a `schedule.ics` file
located in the `seeds/` subdirectory of the project.

``` swift
struct CreateEvents: Migration 
```

## Inheritance

`Migration`

## Methods

### `prepare(on:)`

Required by `Migration` protocol. Reads either a test or production `.ics` file in the
`seeds/` subdirectory, converts the lines into elements of an array, hands that off to
a parser and populates the `Event` database with the `[Event]` array returned.

``` swift
func prepare(on database: Database) -> EventLoopFuture<Void> 
```

> 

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
