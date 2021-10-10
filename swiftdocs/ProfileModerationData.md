# ProfileModerationData

Used to return data moderators need to evaluate a user's profile. Shows the user's current profile values, past edits, reports made against
the profile, and the user's profile moderationStatus.

``` swift
public struct ProfileModerationData: Content 
```

## Inheritance

`Content`

## Properties

### `profile`

``` swift
var profile: UserProfileUploadData
```

### `moderationStatus`

``` swift
var moderationStatus: ContentModerationStatus
```

### `edits`

``` swift
var edits: [ProfileEditLogData]
```

### `reports`

``` swift
var reports: [ReportModerationData]
```
