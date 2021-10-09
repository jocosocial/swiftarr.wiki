# DailyThemeUploadData

For admins to upload new daily themes, or edit existing ones.

``` swift
public struct DailyThemeUploadData: Content 
```

## Inheritance

`Content`

## Properties

### `title`

A short string describing the day's theme. e.g. "Cosplay Day", or "Pajamas Day", or "Science Day".

``` swift
var title: String
```

### `info`

A longer string describing the theme, possibly with a call to action for users to participate.

``` swift
var info: String
```

### `image`

An optional image that relates to the theme.

``` swift
var image: ImageUploadData?
```

### `cruiseDay`

Day of cruise, counted from `Settings.shared.cruiseStartDate`. 0 is embarkation day. Values could be negative (e.g. Day -1 is "Anticipation Day")

``` swift
var cruiseDay: Int32				
```
