# UserBookmarkable

A `Protocol` for model objects that can be bookmarked.
Return content that can be bookmarked by the user on a per-model basis.

``` swift
protocol UserBookmarkable 
```

## Requirements

### bookmarkBarrelType

The barrel type to be used for bookmarked model ID storage.

``` swift
var bookmarkBarrelType: BarrelType 
```

### bookmarkIDString()

``` swift
func bookmarkIDString() throws -> String
```
