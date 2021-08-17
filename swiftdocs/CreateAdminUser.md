# CreateAdminUser

A `Migration` that creates the admin user upon startup. The password and recovery key are
read from environment variables `ADMIN_PASSWORD` and `RECOVERY_KEY` if present, otherwise
defaults are used.

``` swift
struct CreateAdminUser: Migration 
```

The defaults are intended and fine for development and testing, but should **never** be
used in production. If not set to proper values in `docker-compose.yml` (or whatever
other environment of your choice), reminders are printed to console during startup.

## Inheritance

`Migration`

## Methods

### `prepare(on:)`

Required by `Migration` protocol. Creates the admin user after a bit of sanity
check caution.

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
