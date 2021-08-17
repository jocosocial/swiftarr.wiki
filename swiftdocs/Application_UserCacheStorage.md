# Application.UserCacheStorage

This is the datatype that gets stored in UserCacheStorage. Vapor's Services API uses this.

``` swift
struct UserCacheStorage 
```

## Properties

### `usersByID`

``` swift
var usersByID: [UUID : UserCacheData] = [:]
```

### `usersByName`

``` swift
var usersByName: [String : UserCacheData] = [:]
```

## Methods

### `cacheUser(_:)`

``` swift
mutating func cacheUser(_ data: UserCacheData) 
```
