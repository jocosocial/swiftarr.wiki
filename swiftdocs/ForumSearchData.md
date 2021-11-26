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

### `paginator`

Paginates the list of forum threads. `paginator.total` is the total number of forums that match the request parameters.
`limit` and `start` define a slice of the total results set being returned in `forumThreads`.

``` swift
var paginator: Paginator
```

### `forumThreads`

A slice of the set of forum threads that match the request parameters.

``` swift
var forumThreads: [ForumListData]
```
