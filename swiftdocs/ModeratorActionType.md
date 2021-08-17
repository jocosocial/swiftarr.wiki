# ModeratorActionType

``` swift
enum ModeratorActionType: String, Codable 
```

## Inheritance

`Codable`, `String`

## Enumeration Cases

### `edit`

``` swift
case edit
```

### `delete`

``` swift
case delete
```

### `quarantine`

``` swift
case quarantine
```

### `markReviewed`

``` swift
case markReviewed
```

### `lock`

``` swift
case lock
```

### `unlock`

``` swift
case unlock
```

### `editProfile`

``` swift
case editProfile
```

### `changeAccessLevel`

``` swift
case changeAccessLevel
```

## Methods

### `setFromModerationStatus(_:)`

``` swift
static func setFromModerationStatus(_ status: ContentModerationStatus) -> Self 
```
