# DailyThemeData

Used to return the day's theme.

``` swift
public struct DailyThemeData: Content 
```

Returned by: `GET /api/v3/notifications/dailythemes`

## Inheritance

`Content`

## Initializers

### `init(_:)`

``` swift
init(_ theme: DailyTheme) throws 
```

## Properties

### `themeID`

The theme's ID Probably only useful for admins in order to edit or delete themes.

``` swift
var themeID: UUID
```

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

An image that relates to the theme.

``` swift
var image: String?
```

### `cruiseDay`

Day of cruise, counted from `Settings.shared.cruiseStartDate`. 0 is embarkation day. Values could be negative (e.g. Day -1 is "Anticipation Day")

``` swift
var cruiseDay: Int32				
```
