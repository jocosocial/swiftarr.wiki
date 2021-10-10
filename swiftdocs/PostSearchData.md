# PostSearchData

Used to return info about a search for `ForumPost`s. Like forums, this returns an array of `PostData.`
However, this gives the results of a search for posts across all the forums.

``` swift
public struct PostSearchData: Content 
```

Returned by: `GET /api/v3/forum/post/search`

## Inheritance

`Content`

## Properties

### `queryString`

The search query used to create these results.

``` swift
var queryString: String
```

### `totalPosts`

The total number of posts in the result set.

``` swift
var totalPosts: Int
```

### `start`

The index number of the first post in the `posts` array. 0 is the index of the first post in the forum. This number is usually  a multiple of `limit` and indicates the page of results.

``` swift
var start: Int
```

### `limit`

The number of posts the server attempted to gather. posts.count may be less than this number if posts were filtered out by blocks/mutes, or if start + limit \> totalPosts.

``` swift
var limit: Int
```

### `posts`

The posts in the forum.

``` swift
var posts: [PostData]
```
