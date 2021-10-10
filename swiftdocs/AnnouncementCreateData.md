# AnnouncementCreateData

structs in this file should only be used by Admin APIs, that is:​ API calls that require administrator access.
For admins to create and edit Annoucements.

``` swift
public struct AnnouncementCreateData: Content 
```

## Inheritance

`Content`, `RCFValidatable`

## Properties

### `text`

The text of the announcement

``` swift
var text: String
```

### `displayUntil`

How long to display the announcement to users. User-level API route methods will only return this Announcement until this time.

``` swift
var displayUntil: Date
```

## Methods

### `runValidations(using:)`

``` swift
func runValidations(using decoder: ValidatingDecoder) throws 
```
