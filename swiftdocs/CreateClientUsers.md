# CreateClientUsers

A `Migration` that creates a set of registered client users during startup, from a
`registered-clients.txt` file located in the `seeds/` subdirectory of the project. The file
must be of the format:​

``` swift
struct CreateClientUsers: Migration 
```

``` 
clientUsername1:password1:recoveryKey1
clientUsername2:password2:recoveryKey2
...
```

> 

## Inheritance

`Migration`

## Methods

### `prepare(on:)`

Required by `Migration` protocol. Reads either a test or production text file in the
`seeds/` subdirectory, converts the lines into elements of an array, then iterates over
them to create new `User` models with `UserAccessLevel` of `.client`.

``` swift
func prepare(on database: Database) -> EventLoopFuture<Void> 
```

> 

#### Parameters

  - conn: A connection to the database, provided automatically.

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
