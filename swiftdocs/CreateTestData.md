# CreateTestData

A `Migration` that seeds the db with test data. Once we have clients that can post data, we can get rid of this file.

``` swift
struct CreateTestData: Migration 
```

## Inheritance

`Migration`

## Properties

### `longPost`

``` swift
let longPost = """
		This is a long post with lots of text. Hi everyone. I'm the Admin. I'm posting here to test out how \
		the server works. Does it handle longer posts well? I guess we'll find out soon enough, won't we?
		"""
```

## Methods

### `prepare(on:)`

``` swift
func prepare(on database: Database) -> EventLoopFuture<Void> 
```

### `revert(on:)`

``` swift
func revert(on database: Database) -> EventLoopFuture<Void> 
```

### `createTestTwarrts(on:)`

``` swift
func createTestTwarrts(on database: Database) -> EventLoopFuture<Void> 
```

### `createTestForumPosts(on:)`

``` swift
func createTestForumPosts(on database: Database) -> EventLoopFuture<Void> 
```

### `createTestLargeForumPosts(on:)`

``` swift
func createTestLargeForumPosts(on database: Database) -> EventLoopFuture<Void> 
```
