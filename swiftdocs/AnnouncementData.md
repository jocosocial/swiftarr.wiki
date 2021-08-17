# AnnouncementData

``` swift
struct AnnouncementData: Content 
```

## Inheritance

`Content`

## Initializers

### `init(from:authorHeader:)`

``` swift
init(from: Announcement, authorHeader: UserHeader) throws 
```

## Properties

### `id`

``` swift
var id: Int
```

### `author`

``` swift
var author: UserHeader
```

### `text`

``` swift
var text: String
```

### `updatedAt`

``` swift
var updatedAt: Date
```

### `displayUntil`

``` swift
var displayUntil: Date
```

### `isDeleted`

``` swift
var isDeleted: Bool
```
