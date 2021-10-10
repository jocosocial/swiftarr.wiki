# EventType

The type of `Event`.

``` swift
public enum EventType: String, Codable 
```

## Inheritance

`Codable`, `String`

## Enumeration Cases

### `gaming`

A gaming event.

``` swift
case gaming
```

### `general`

An official but uncategorized event.

``` swift
case general
```

### `livePodcast`

A live podcast event.

``` swift
case livePodcast
```

### `mainConcert`

A main concert event.

``` swift
case mainConcert
```

### `officeHours`

An office hours event.

``` swift
case officeHours
```

### `party`

A party event.

``` swift
case party
```

### `qaPanel`

A q\&a/panel event.

``` swift
case qaPanel
```

### `readingPerformance`

A reading/performance event.

``` swift
case readingPerformance
```

### `shadow`

A shadow cruise event.

``` swift
case shadow
```

### `signing`

A signing event.

``` swift
case signing
```

### `workshop`

A workshop event.

``` swift
case workshop
```

## Properties

### `label`

`.label` returns consumer-friendly case names.

``` swift
var label: String 
```
