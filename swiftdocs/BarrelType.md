# BarrelType

The type of `Barrel`.

``` swift
public enum BarrelType: String, Codable, Comparable 
```

## Inheritance

`Codable`, `Comparable`, `String`

## Enumeration Cases

### `bookmarkedPost`

A user's barrel of bookmarked posts.

``` swift
case bookmarkedPost
```

### `bookmarkedTwarrt`

A user's barrel of bookmarked twarrts.

``` swift
case bookmarkedTwarrt
```

### `friendlyFez`

A `FriendlyFez` event barrel.

``` swift
case friendlyFez
```

### `keywordAlert`

A user's barrel of alert keywords.

``` swift
case keywordAlert
```

### `keywordMute`

A user's barrel of muting keywords.

``` swift
case keywordMute
```

### `seamonkey`

A generic barrel of seamonkeys.

``` swift
case seamonkey
```

### `taggedEvent`

A user's barrel of tagged events.

``` swift
case taggedEvent
```

### `taggedForum`

A user's barrel of tagged forums.

``` swift
case taggedForum
```

### `userBlock`

A user's barrel of blocked seamonkeys.

``` swift
case userBlock
```

### `userMute`

A user's barrel of muted seamonkeys.

``` swift
case userMute
```

### `userWords`

A generic barrel of strings.

``` swift
case userWords
```

## Properties

### `sortOrder`

Provide case values for the sorting order.

``` swift
private var sortOrder: Int 
```

## Operators

### `==`

Required `Equatable`.

``` swift
public static func ==(lhs: BarrelType, rhs: BarrelType) -> Bool 
```

### `<`

Required `Comparable`.

``` swift
public static func <(lhs: BarrelType, rhs: BarrelType) -> Bool 
```
