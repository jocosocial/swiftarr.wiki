# AddJocomojiTag

Runs the element sanitizer on the given string, and then converts Jocomoji (specific string tags with the form :​tag:​)
into inline images. Generally, use this tag for user text that isn't posts.

``` swift
struct AddJocomojiTag: LeafTag 
```

Usage: \#addJocomoji(String) -\> String

## Inheritance

`LeafTag`

## Properties

### `jocomoji`

``` swift
static let jocomoji = [ "buffet", "die-ship", "die", "fez", "hottub", "joco", "pirate", "ship-front",
			"ship", "towel-monkey", "tropical-drink", "zombie" ]
```

## Methods

### `process(_:)`

``` swift
static func process(_ str: String) -> String 
```

### `render(_:)`

``` swift
func render(_ ctx: LeafContext) throws -> LeafData 
```
