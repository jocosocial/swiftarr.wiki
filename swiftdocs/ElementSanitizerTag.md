# ElementSanitizerTag

This tag should output-sanitize all string values in self, replacing existing values.
For each string, it should encode the chars &\<\>"'/ into their HTML entities, preventing them from being interpreted as HTML
commands when Leaf inserts them into HTML Element contexts. For inserting into other contexts, other sanitizing should be done.
See https:​//cheatsheetseries.owasp.org/cheatsheets/Cross\_Site\_Scripting\_Prevention\_Cheat\_Sheet.html

``` swift
struct ElementSanitizerTag: LeafTag 
```

Usage: \#elem(String) -\> String

## Inheritance

`LeafTag`

## Methods

### `sanitize(_:)`

``` swift
static func sanitize(_ str: String) -> String 
```

### `render(_:)`

``` swift
func render(_ ctx: LeafContext) throws -> LeafData 
```
