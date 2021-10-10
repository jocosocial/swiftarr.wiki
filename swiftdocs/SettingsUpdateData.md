# SettingsUpdateData

Used to update the `Settings` values. Doesn't update everything--some values aren't meant to be updated live. The updated values are saved so
that they'll persist through app launches. Any optional values set to nil are not used to update Settings values.

``` swift
public struct SettingsUpdateData: Content 
```

Required by: `POST /api/v3/events/update`

See `EventController.eventsUpdateHandler(_:data:)`.

## Inheritance

`Content`

## Properties

### `maxAlternateAccounts`

``` swift
var maxAlternateAccounts: Int?
```

### `maximumTwarrts`

``` swift
var maximumTwarrts: Int?
```

### `maximumForums`

``` swift
var maximumForums: Int?
```

### `maximumForumPosts`

``` swift
var maximumForumPosts: Int?
```

### `maxImageSize`

``` swift
var maxImageSize: Int?
```

### `forumAutoQuarantineThreshold`

``` swift
var forumAutoQuarantineThreshold: Int?
```

### `postAutoQuarantineThreshold`

``` swift
var postAutoQuarantineThreshold: Int?
```

### `userAutoQuarantineThreshold`

``` swift
var userAutoQuarantineThreshold: Int?
```

### `allowAnimatedImages`

``` swift
var allowAnimatedImages: Bool?
```

### `enableFeatures`

Currently disabled app:​feature pairs to enable. Note that `all` is treated as just another value here; you can't disable `all:​forums` and then
enable `swiftarr:​forums` to disable forums everywhere but swiftarr. Only list deltas here; don't add every possible app:​feature pair to this array.

``` swift
var enableFeatures: [SettingsAppFeaturePair]
```

### `disableFeatures`

App:​feature pairs to disable. Only list deltas here; no need to re-list currently disabled app:​feature pairs..

``` swift
var disableFeatures: [SettingsAppFeaturePair]
```
