# TwarrtQueryOptions

``` swift
public struct TwarrtQueryOptions: Content 
```

## Inheritance

`Content`

## Properties

### `search`

``` swift
var search: String?
```

### `hashtag`

``` swift
var hashtag: String?
```

### `mentions`

``` swift
var mentions: String?
```

### `mentionSelf`

``` swift
var mentionSelf: Bool?
```

### `byUser`

``` swift
var byUser: UUID?
```

### `byUsername`

``` swift
var byUsername: String?
```

### `bookmarked`

``` swift
var bookmarked: Bool?
```

### `inBarrel`

``` swift
var inBarrel: UUID?
```

### `replyGroup`

``` swift
var replyGroup: Int?
```

### `likeType`

``` swift
var likeType: String?
```

### `after`

``` swift
var after: Int?
```

### `before`

``` swift
var before: Int?
```

### `afterDate`

``` swift
var afterDate: String?
```

### `beforeDate`

``` swift
var beforeDate: String?
```

### `from`

``` swift
var from: String?
```

### `start`

``` swift
var start: Int?
```

### `limit`

``` swift
var limit: Int?
```

### `mentionself`

``` swift
private var mentionself: Bool?
```

### `byuser`

``` swift
private var byuser: UUID?
```

### `byusername`

``` swift
private var byusername: String?
```

### `inbarrel`

``` swift
private var inbarrel: UUID?
```

### `replygroup`

``` swift
private var replygroup: Int?
```

### `liketype`

``` swift
private var liketype: String?
```

### `afterdate`

``` swift
private var afterdate: String?
```

### `beforedate`

``` swift
private var beforedate: String?
```

## Methods

### `afterDecode()`

``` swift
public mutating func afterDecode() throws 
```

### `directionIsNewer()`

``` swift
func directionIsNewer() -> Bool 
```

### `computedLimit()`

``` swift
func computedLimit() -> Int 
```

### `buildQuery(baseURL:startOffset:)`

``` swift
func buildQuery(baseURL: String, startOffset: Int) -> String? 
```
