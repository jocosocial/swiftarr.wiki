# PaginatorContext

Context required for a paginator control. A page may include "paginator.leaf" multiple times to place multiples of the same paginator, but
the context is set up to only allow one paginator per page, at a path of "/paginator" from the context root. I could enforce this with a protocol, but ... meh.

``` swift
struct PaginatorContext: Codable 
```

## Inheritance

`Codable`

## Initializers

### `init(currentPage:totalPages:urlForPage:)`

Works with "paginator.leaf". Builds a paginator control allowing navigation to different pages in a N-page array.

``` swift
init(currentPage: Int, totalPages: Int, urlForPage: (Int) -> String) 
```

Parameters:

  - currentPage: A 0-based index indicating the 'active' page in the paginator control.

  - totalPages: The total number of pages the paginator 'controls'. The UI may not create a button for every page.

  - urlForPage: A closure that takes a page index and returns a relative URL that will load that page.

## Properties

### `prevPageURL`

``` swift
var prevPageURL: String?
```

### `nextPageURL`

``` swift
var nextPageURL: String?
```

### `lastPageURL`

``` swift
var lastPageURL: String?
```

### `pageURLs`

``` swift
var pageURLs: [PageInfo]
```
