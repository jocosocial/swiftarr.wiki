# EventTimeTag

Returns a string descibing when an event is taking place. Shows both the start and end time.
Usage in Leaf templates:​:​ \#eventTime(startTime, endTime) -\> String

``` swift
struct EventTimeTag: LeafTag 
```

## Inheritance

`LeafTag`

## Methods

### `render(_:)`

``` swift
func render(_ ctx: LeafContext) throws -> LeafData 
```
