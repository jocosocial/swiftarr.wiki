# ForumSearchData

Used to return a (partial) list of forums along with the number of forums in the found set. Similar to CategoryData, but the
forums need not be from the same category. Instead, this returns forums that match a common attribute acoss all categores.

``` swift
public struct ForumSearchData: Content 
```

Returned by:

  - `GET /api/v3/forum/match/STRING`

  - `GET /api/v3/forum/favorites`

  - `GET /api/v3/forum/owner`

See `ForumController.categoriesHandler(_:)`

## Inheritance

`Content`

## Properties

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

### `numThreads`

The number of threads in this category

``` swift
var numThreads: Int
```

### `forumThreads`

The threads in the category. Only populated for /categories/ID.

``` swift
var forumThreads: [ForumListData]
```
