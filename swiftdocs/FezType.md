# FezType

The type of `FriendlyFez`.

``` swift
public enum FezType: String, CaseIterable, Codable 
```

## Inheritance

`CaseIterable`, `Codable`, `String`

## Enumeration Cases

### `closed`

A closed chat. Participants are set at creation and can't be changed. No location, start/end time, or capacity.

``` swift
case closed
```

### `activity`

Some type of activity.

``` swift
case activity
```

### `dining`

A dining LFG.

``` swift
case dining
```

### `gaming`

A gaming LFG.

``` swift
case gaming
```

### `meetup`

A general meetup.

``` swift
case meetup
```

### `music`

A music-related LFG.

``` swift
case music
```

### `other`

Some other type of LFG.

``` swift
case other
```

### `shore`

A shore excursion LFG.

``` swift
case shore
```

## Properties

### `label`

`.label` returns consumer-friendly case names.

``` swift
var label: String 
```

## Methods

### `fromAPIString(_:)`

This gives us a bit more control than `init(rawValue:​)`. Since the strings for FezTypes are part of the API (specifically, they're URL query values),
they should be somewhat abstracted from internal representation.
URL Parameters that take a FezType string should use this function to make a `FezType` from the input.

``` swift
static func fromAPIString(_ str: String) -> Self? 
```
