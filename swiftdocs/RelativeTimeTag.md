# RelativeTimeTag

Turns a Date string into a relative date string. Argument is a ISO8601 formatted Date, or what JSON encoding
does to Date values. Output is a string giving a relative time in the past (from now) indicating the approximate time of the Date.

``` swift
struct RelativeTimeTag: LeafTag 
```

Output is constrained to a single element. e.g: "3 hours ago", "1 day ago", "5 minutes ago"

Usage in Leaf templates: \#relativeTime(dateValue) -\> String

## Inheritance

`LeafTag`

## Methods

### `render(_:)`

``` swift
func render(_ ctx: LeafContext) throws -> LeafData 
```
