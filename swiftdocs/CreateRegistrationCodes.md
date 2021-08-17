# CreateRegistrationCodes

A `Migration` that populates the `RegistrationCode` database from a `registration-codes.txt`
file located in the `seeds/` subdirectory of the project.

``` swift
struct CreateRegistrationCodes: Migration 
```

## Inheritance

`Migration`

## Methods

### `prepare(on:)`

Required by `Migration` protocol. Reads either a test or production text file in the
`seeds/` subdirectory, converts the lines into elements of an array, then iterates over
them to create new `RegistrationCode` models.

``` swift
func prepare(on database: Database) -> EventLoopFuture<Void> 
```

> 

#### Parameters

  - database: A connection to the database, provided automatically.

#### Returns

Void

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
