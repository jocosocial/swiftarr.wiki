# LikeType

The type of "like" reaction that a user can apply to a `ForumPost` or `Twarrt`.
Only positive reactions are provided in `swiftarr`.

``` swift
public enum LikeType: String, Codable 
```

## Inheritance

`Codable`, `String`

## Enumeration Cases

### `laugh`

A 😆.

``` swift
case laugh
```

### `like`

A 👍.

``` swift
case like
```

### `love`

A ❤️.

``` swift
case love
```
