# DailyTheme

Every day during the cruise, there's a theme. This model lets us store the themes for each day, with a bit of text explaining the theme
and an image related to the theme somehow.

``` swift
final class DailyTheme: Model 
```

For an 8 day cruise, there shouldn't be more than ~10 of these records. Each day of the cruise tends to have an 'officall' theme day,
and it might be appropriate to add unofficial themes for a day or two before embarkation?

## Inheritance

`Model`

## Initializers

### `init()`

``` swift
init() 
```

### `init(title:info:image:day:)`

Initializes a new DailyTheme.

``` swift
init(title: String, info: String, image: String?, day: Int32) 
```

#### Parameters

  - title: The title for the the theme day.
  - info: Extra info about the daily theme.
  - image: An image relating to the theme somehow..
  - day: Which day of the cruise this DailyTheme pertains to. Day 0 is embarkation day; days are midnight to midnight in the ship's time zone.

## Properties

### `schema`

``` swift
static let schema = "daily_theme"
```

### `id`

The theme's ID.

``` swift
@ID(key: .id) var id: UUID?
```

### `title`

The title of the theme.

``` swift
@Field(key: "title") var title: String
```

### `info`

A paragraph-length description of the theme, including info on how to participate.

``` swift
@Field(key: "info") var info: String
```

### `image`

An image that relates to the theme.

``` swift
@Field(key: "image") var image: String?
```

### `cruiseDay`

Day of cruise, counted from `Settings.shared.cruiseStartDate`. 0 is embarkation day. Values could be negative (e.g. Day -1 is "Anticipation Day")
Values for this field are uniqued in the database, meaning switching two theme days requires extra steps.

``` swift
@Field(key: "cruise_day") var cruiseDay: Int32
```
