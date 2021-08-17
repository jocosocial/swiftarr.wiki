# CreateTestUsers

A `Migration` that creates a set of test users during startup, so that there exists one
at each `.accessLevel`. This migration should only be run in non-production environments.

``` swift
struct CreateTestUsers: Migration 
```

## Inheritance

`Migration`

## Methods

### `prepare(on:)`

Required by `Migration` protocol. Creates a set of test users at each `.accessLevel`.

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
