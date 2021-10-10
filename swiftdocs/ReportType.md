# ReportType

The type of entity being reported in a `Report`.

``` swift
public enum ReportType: String, Codable 
```

## Inheritance

`Codable`, `String`

## Enumeration Cases

### `forum`

An entire `Forum`.

``` swift
case forum
```

### `forumPost`

An individual `ForumPost`.

``` swift
case forumPost
```

### `twarrt`

An individual `Twarrt`.

``` swift
case twarrt
```

### `userProfile`

A `User`, although it specifically refers to the user's profile fields.

``` swift
case userProfile
```

### `fez`

a `FriendlyFez`

``` swift
case fez
```

### `fezPost`

a `FezPost`

``` swift
case fezPost
```
