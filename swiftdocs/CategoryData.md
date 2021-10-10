# CategoryData

Used to return the ID and title of a `Category`.

``` swift
public struct CategoryData: Content 
```

Returned by:

  - `GET /api/v3/forum/categories`

  - `GET /api/v3/forum/catgories/ID`

See `ForumController.categoriesHandler(_:)`

## Inheritance

`Content`

## Initializers

### `init(_:restricted:forumThreads:)`

``` swift
init(_ cat: Category, restricted: Bool, forumThreads: [ForumListData]? = nil) throws 
```

## Properties

### `categoryID`

The ID of the category.

``` swift
var categoryID: UUID
```

### `title`

The title of the category.

``` swift
var title: String
```

### `isRestricted`

If TRUE, the user cannot create/modify threads in this forum. Should be sorted to top of category list.

``` swift
var isRestricted: Bool
```

### `numThreads`

The number of threads in this category

``` swift
var numThreads: Int32
```

### `forumThreads`

The threads in the category. Only populated for /categories/ID.

``` swift
var forumThreads: [ForumListData]?
```
