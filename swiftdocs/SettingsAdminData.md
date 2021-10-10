# SettingsAdminData

Used to return the current `Settings` values. Doesn't update everything--some values aren't meant to be updated live, and others are

``` swift
public struct SettingsAdminData: Content 
```

Required by: `POST /api/v3/events/update`

See `EventController.eventsUpdateHandler(_:data:)`.

## Inheritance

`Content`

## Initializers

### `init(_:)`

``` swift
init(_ settings: Settings) 
```

## Properties

### `maxAlternateAccounts`

``` swift
var maxAlternateAccounts: Int
```

### `maximumTwarrts`

``` swift
var maximumTwarrts: Int
```

### `maximumForums`

``` swift
var maximumForums: Int
```

### `maximumForumPosts`

``` swift
var maximumForumPosts: Int
```

### `maxImageSize`

Max Image size in bytes. Images larger than this are rejected. The server separately enforces maximum x and y image dimensions, downsizing the
image if possible. Mostly this option is designed to reject very large gif images.

``` swift
var maxImageSize: Int
```

### `forumAutoQuarantineThreshold`

``` swift
var forumAutoQuarantineThreshold: Int
```

### `postAutoQuarantineThreshold`

``` swift
var postAutoQuarantineThreshold: Int
```

### `userAutoQuarantineThreshold`

``` swift
var userAutoQuarantineThreshold: Int
```

### `allowAnimatedImages`

``` swift
var allowAnimatedImages: Bool
```

### `disabledFeatures`

Currently disabled app:​feature pairs.

``` swift
var disabledFeatures: [SettingsAppFeaturePair]
```
