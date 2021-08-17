# ContentFilterable

A `Protocol` used to provide convenience functions for Models that return content that is filterable.
Adopting the protocol requires implmenting `contentTextStrings()` which returns an array of 'content'
strings that should be scanned in a filter operation.

``` swift
protocol ContentFilterable 
```

## Default Implementations

### `containsMutewords(using:)`

Checks if a `ContentFilterable` contains any of the provided array of muting strings, returning true if it does

``` swift
func containsMutewords(using mutewords: [String]) -> Bool 
```

#### Parameters

  - mutewords: The list of strings on which to filter the post.

#### Returns

TRUE if the post contains a muting string.

### `filterOutStrings(using:)`

Checks if a `ContentFilterable` contains any of the provided array of strings, returning
`nil` if it does, else returning `self`. Returns `self` if the array of search strings is empty or `nil`.

``` swift
func filterOutStrings(using words: [String]?) -> Self? 
```

#### Parameters

  - words: The list of strings on which to filter the post.

#### Returns

The provided object, or `nil` if the object's text fields contain a string.

### `getMentionsDiffs(editedString:isCreate:)`

Returns (removes, adds) which are (importantly\!) disjoint sets of usernames @mentioned in the
reciever or in the editedString. Used to update mention counts for mentioned users.
A user @mentioned multiple times in the same ContentFilterable only counts once.

``` swift
func getMentionsDiffs(editedString: String?, isCreate: Bool) -> (Set<String>, Set<String>) 
```

### `getMentionsSet(for:)`

Returns a set of possible usernames found as @mentions in the given string. Does not check whether the @mentions are valid users.
The algorithm could probably reduced to a somewhat complicated regex, but here's what it looks for:​

``` swift
static func getMentionsSet(for string: String) -> Set<String> 
```

  - Start-of-string or whitespace,

  - '@'

  - 2...50 characters that are in the set of valid Username chars
    
      - The last char in the above string cannot be in the set of username separator chars

  - A non-Username char or end-of-string.

### `filterForMention(of:)`

Fluent queries can filter for strings in text fields, but @mentions require more specific filtering.
This fn tests that the given username is @mentioned in the reciever's content.

``` swift
func filterForMention(of username: String) -> Self? 
```

## Requirements

### contentTextStrings()

``` swift
func contentTextStrings() -> [String]
```
