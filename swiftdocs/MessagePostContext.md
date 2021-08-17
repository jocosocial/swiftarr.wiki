# MessagePostContext

``` swift
struct MessagePostContext: Encodable 
```

## Inheritance

`Encodable`

## Initializers

### `init(forType:)`

``` swift
init(forType: InitType) 
```

## Properties

### `forumTitle`

``` swift
var forumTitle: String = ""
```

### `forumTitlePlaceholder`

``` swift
var forumTitlePlaceholder: String = "Forum Title"
```

### `messageText`

``` swift
var messageText: String = ""
```

### `messageTextPlaceholder`

``` swift
var messageTextPlaceholder: String = "Post Text"
```

### `photoFilenames`

``` swift
var photoFilenames: [String] = ["", "", "", ""]	
```

### `displayUntil`

``` swift
var displayUntil: String = ""					
```

### `formAction`

``` swift
var formAction: String
```

### `postSuccessURL`

``` swift
var postSuccessURL: String
```

### `authorName`

``` swift
var authorName: String?							
```

### `showForumTitle`

``` swift
var showForumTitle: Bool = false
```

### `onlyShowForumTitle`

``` swift
var onlyShowForumTitle: Bool = false
```

### `showModPostOptions`

``` swift
var showModPostOptions: Bool = false
```

### `showCruiseDaySelector`

``` swift
var showCruiseDaySelector: Bool = false
```

### `isEdit`

``` swift
var isEdit: Bool = false
```
