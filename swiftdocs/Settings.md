# Settings

A (hopefully) thread-safe singleton that provides modifiable global settings.

``` swift
final class Settings 
```

## Properties

### `shared`

The shared instance for this singleton.

``` swift
static let shared 
```

### `blockedUserID`

The ID of the blocked user placeholder.

``` swift
@SettingsValue var blockedUserID: UUID 
```

### `friendlyFezID`

The ID of the FriendlyFez user placeholder.

``` swift
@SettingsValue var friendlyFezID: UUID 
```

### `maximumTwarrts`

The maximum number of twartts allowed per request.

``` swift
@SettingsValue var maximumTwarrts: Int = 200
```

### `maximumForumPosts`

The maximum number of twartts allowed per request.

``` swift
@SettingsValue var maximumForumPosts: Int = 200
```

### `maxImageSize`

Largest image we allow to be uploaded, in bytes.

``` swift
@SettingsValue var maxImageSize: Int = 20 * 1024 * 1024
```

### `forumAutoQuarantineThreshold`

The number of reports to trigger forum auto-quarantine.

``` swift
@SettingsValue var forumAutoQuarantineThreshold: Int = 3
```

### `postAutoQuarantineThreshold`

The number of reports to trigger post/twarrt auto-quarantine.

``` swift
@SettingsValue var postAutoQuarantineThreshold: Int = 3
```

### `userAutoQuarantineThreshold`

The number of reports to trigger user auto-quarantine.

``` swift
@SettingsValue var userAutoQuarantineThreshold: Int = 5
```

### `cruiseStartDate`

A Date set to midnight on the day the cruise ship leaves port, in the timezone the ship leaves from. Used by the Events Controller for date arithimetic.

``` swift
@SettingsValue var cruiseStartDate: Date = Calendar.autoupdatingCurrent.date(from: DateComponents(calendar: Calendar.current, 
			timeZone: TimeZone(abbreviation: "EST")!, year: 2020, month: 3, day: 7))!
```

### `cruiseStartDayOfWeek`

The day of week when the cruise embarks, expressed as number as Calendar's .weekday uses them:​ Range 1...7, Sunday == 1.

``` swift
@SettingsValue var cruiseStartDayOfWeek: Int = 7
```

### `cruiseLengthInDays`

The length in days of the cruise, includes partial days. A cruise that embarks on Saturday and returns the next Saturday should have a value of 8.

``` swift
@SettingsValue var cruiseLengthInDays: Int = 8
```
