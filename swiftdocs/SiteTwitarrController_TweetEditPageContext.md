# SiteTwitarrController.TweetEditPageContext

``` swift
struct TweetEditPageContext : Encodable 
```

## Inheritance

`Encodable`

## Initializers

### `init(_:editTweet:)`

``` swift
init(_ req: Request, editTweet: TwarrtDetailData) throws 
```

### `init(_:replyToTweet:)`

``` swift
init(_ req: Request, replyToTweet: TwarrtDetailData) 
```

## Properties

### `trunk`

``` swift
var trunk: TrunkContext
```

### `replyToTweet`

``` swift
var replyToTweet: TwarrtDetailData?
```

### `post`

``` swift
var post: MessagePostContext
```
