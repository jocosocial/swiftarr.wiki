# FezData.MembersOnlyData

FezData.MembersOnlyData returns data only available to participants in a Fez.

``` swift
public struct MembersOnlyData: Content, ResponseEncodable 
```

## Inheritance

`Content`, `ResponseEncodable`

## Properties

### `participants`

The users participating in the fez.

``` swift
var participants: [UserHeader]
```

### `waitingList`

The users on a waiting list for the fez.

``` swift
var waitingList: [UserHeader]
```

### `postCount`

How many posts the user can see in the fez. The count is returned even for calls that don't return the actual posts, but is not returned for
fezzes where the user is not a member. PostCount does not include posts from blocked/muted users.

``` swift
var postCount: Int
```

### `readCount`

How many posts the user has read. If postCount \> readCount, there's posts to be read. UI can also use readCount to set the initial view
to the first unread message.ReadCount does not include posts from blocked/muted users.

``` swift
var readCount: Int
```

### `paginator`

Paginates the array in posts--gives the start and limit of the returned posts array relative to all the posts in the thread.

``` swift
var paginator: Paginator?
```

### `posts`

The FezPosts in the fez discussion. Methods that return arrays of Fezzes, or that add or remove users, do not populate this field (it will be nil).

``` swift
var posts: [FezPostData]?
```
