# CreateCategories

A `Migration` that creates an initial set of categories for `Forum`s.

``` swift
struct CreateCategories: Migration 
```

## Inheritance

`Migration`

## Methods

### `prepare(on:)`

Required by `Migration` protocol. Creates an initial set of categories for forums.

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

  - conn: The database connection.

#### Returns

Void.
