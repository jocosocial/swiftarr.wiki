# SetInitialCategoryForumCounts

A `Migration` that initializes the ForumCount field in each category. This migration should run after
all the migrations that generate forum threads.

``` swift
struct SetInitialCategoryForumCounts: Migration 
```

## Inheritance

`Migration`

## Methods

### `prepare(on:)`

Required by `Migration` protocol.

``` swift
func prepare(on database: Database) -> EventLoopFuture<Void> 
```

#### Parameters

  - database: A connection to the database, provided automatically.

#### Returns

Void.

### `revert(on:)`

``` swift
func revert(on database: Database) -> EventLoopFuture<Void> 
```
