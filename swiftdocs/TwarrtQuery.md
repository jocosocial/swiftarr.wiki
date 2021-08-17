# TwarrtQuery

``` swift
struct TwarrtQuery: Content 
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

### `byuser`

``` swift
var byuser: String?
```

### `inbarrel`

``` swift
var inbarrel: String?
```

### `after`

``` swift
var after: String?
```

### `before`

``` swift
var before: String?
```

### `afterdate`

``` swift
var afterdate: String?
```

### `beforedate`

``` swift
var beforedate: String?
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

## Methods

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
