# FormatPostTextTag

Runs the element sanitizer on the given string, converts Jocomoji (specific string tags with the form :​tag:​)
into inline images, and then converts substrings of the forum "@username"  and "\#hashtag" into links.

``` swift
struct FormatPostTextTag: LeafTag 
```

Usage: \#formatPostText(String) -\> String

## Inheritance

`LeafTag`

## Properties

### `nameRefStartCharacterSet`

``` swift
static var nameRefStartCharacterSet: CharacterSet 
```

## Methods

### `render(_:)`

``` swift
func render(_ ctx: LeafContext) throws -> LeafData 
```
