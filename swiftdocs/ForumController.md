# ForumController

The collection of `/api/v3/forum/*` route endpoints and handler functions related
to forums.

``` swift
struct ForumController: APIRouteCollection 
```

## Inheritance

`APIRouteCollection`

## Methods

### `registerRoutes(_:)`

Required. Registers routes to the incoming router.

``` swift
func registerRoutes(_ app: Application) throws 
```

### `categoriesHandler(_:)`

`GET /api/v3/forum/categories`

``` swift
func categoriesHandler(_ req: Request) throws -> EventLoopFuture<[CategoryData]> 
```

Retrieve a list of  forum `Category`s, sorted by access level and title. Access to certain categories is restricted to users of an appropriate
access level, which implies those categories won't be shown if you don't provide a login token. Without a token, the 'accessible to anyone' categories
are returned. You'll still need to be logged in to see the contents of the categories, or post, or do much anything else.

**URL Query Parameters:**

  - `?cat=UUID` Only return information about the given category. Will still return an array of `CategoryData`.

#### Returns

An array of [[CategoryData]] containing all category IDs and titles. Or just the one, if you use the ?cat parameter.

### `categoryForumsHandler(_:)`

`GET /api/v3/forum/catgories/ID`

``` swift
func categoryForumsHandler(_ req: Request) throws -> EventLoopFuture<CategoryData> 
```

Retrieve a list of forums in the specifiec `Category`. Will not return forums created by blocked users.

**URL Query Parameters:**

  - `?sort=[create, update, title]` - Sort forums by `create`, `update`, or `title`. Create and update return newest forums first.

  - `?start=INT` - The index into the sorted list of forums to start returning results. 0 for first item, which is the default.

  - `?limit=INT` - The max \# of entries to return. Defaults to 50

beforedate and afterdate set the anchor point for returning threads. By default the anchor is 'newest create date'. When sorting on
update time, these params may be used to ensure a series of calls see (mostly) contiguous resullts. As users keep posting
to threads, the sorting for most recently updated threads is constantly changing. A paged UI, for example, may show N threads
per page and use beforedate/afterdate as the user moves between pages to ensure continuity.
When sorting on update time, afterdate and beforedate operate on the threads' update time. Create and Alpha sort use create time.
These options are mutally exclusive; if both are present, beforeDate will be used.

  - `?afterdate=DATE` -

  - `?beforedate=DATE` -

With no parameters, defaults to `?sort=create&start=0&limit=50`.

If you want to ensure you have all the threads in a category, you can sort by create time and ask for threads newer than
the last time you asked. If you want to update last post times and post counts, you can sort by update time and get the
latest updates.

#### Throws

404 error if the category ID is not valid.

#### Returns

[[CategoryData]] containing category forums.

### `forumHandler(_:)`

`GET /api/v3/forum/ID`

``` swift
func forumHandler(_ req: Request) throws -> EventLoopFuture<ForumData> 
```

Retrieve a `Forum` with all its `ForumPost`s. Content from blocked or muted users,
or containing user's muteWords, is not returned. Posts are always sorted by creation time.

**URL Query Parameters:**

  - `?start=INT` - The index into the array of posts to start returning results. 0 for first post. Not compatible with `startPost`.

  - `?startPost=INT` - PostID of a post in the thread.  Acts as if `start` had been used with the index of this post within the thread.

  - `?limit=INT` - The max \# of entries to return. Defaults to 50. Clamped to a max value set in Settings.

The first post in the result `posts` array (assuming it isn't blocked/muted) will be, in priority order:

1.  The `start`-th post in the thread (first post has index 0).
2.  The post with id of `startPost`
3.  The page of thread posts (with `limit` as pagesize) that contains the last post read by the user.
4.  The first post in the thread.

Start and Limit do not take blocks and mutes into account, matching the behavior of the totalPosts values. Instead, when asking for e.g. the first 50 posts in a thread,
you may only receive 46 posts, as 4 posts in that batch were blocked/muted. To continue reading the thread, ask to start with post 50 (not post 47)--you'll receive however
many posts are viewable by the user in the range 50...99 . Doing it this way makes Forum read counts invariant to blocks--if a user reads a forum, then blocks a user, then
comes back to the forum, they should come back to the same place they were in previously.

#### Parameters

  - forumID: in URL path

#### Throws

404 error if the forum is not available.

#### Returns

[[ForumData]] containing the forum's metadata and posts.

### `forumMatchHandler(_:)`

`GET /api/v3/forum/match/STRING`

``` swift
func forumMatchHandler(_ req: Request) throws -> EventLoopFuture<ForumSearchData> 
```

Retrieve all `Forum`s in all categories whose title contains the specified string. Results will be sorted in decending order of creation time.
Does not return results from categories for which the user does not have access.

**URL Query Parameters**:

  - `?start=INT` - The index into the array of forums to start returning results. 0 for first forum.

  - `?limit=INT` - The max \# of entries to return. Defaults to 50. Clamped to a max value set in Settings.

#### Parameters

  - searchString: In the URL path.

#### Returns

An array of [[ForumListData]] containing all matching forums.

### `postForumHandler(_:)`

`GET /api/v3/forum/post/ID/forum`

``` swift
func postForumHandler(_ req: Request) throws -> EventLoopFuture<ForumData> 
```

Retrieve the `ForumData` of the specified `ForumPost`'s parent `Forum`.

**URL Query Parameters**:

  - `?start=INT` - The index into the array of posts to start returning results. 0 for first post.

  - `?limit=INT` - The max \# of entries to return. Defaults to 50. Clamped to a max value set in Settings.

The first post in the result `posts` array (assuming it isn't blocked/muted) will be, in priority order:
\- The `start`-th post in the thread (first post has index 0).
\- The post with ID given by the `ID` path parameter

Start and Limit do not take blocks and mutes into account, matching the behavior of the totalPosts values. Instead, when asking for e.g. the first 50 posts in a thread,
you may only receive 46 posts, as 4 posts in that batch were blocked/muted. To continue reading the thread, ask to start with post 50 (not post 47)--you'll receive however
many posts are viewable by the user in the range 50...99 . Doing it this way makes Forum read counts invariant to blocks--if a user reads a forum, then blocks a user, then
comes back to the forum, they should come back to the same place they were in previously.

#### Parameters

  - postID: In the URL path.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

[[ForumData]] containing the post's parent forum.

### `eventForumHandler(_:)`

`GET /api/v3/forum/forevent/ID`

``` swift
func eventForumHandler(_ req: Request) throws -> EventLoopFuture<ForumData> 
```

Retrieve the `Forum` associated with an `Event`, with its `ForumPost`s. Content from
blocked or muted users, or containing user's muteWords, is not returned.

**URL Query Parameters**:

  - `?start=INT` - The index into the array of posts to start returning results. 0 for first post. Default is the last post the user read, rounded down to a multiple of `limit`.

  - `?limit=INT` - The max \# of entries to return. Defaults to 50. Clamped to a max value set in Settings.

#### Parameters

  - eventID: In the URL path.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

[[ForumData]] containing the forum's metadata and all posts.

### `postHandler(_:)`

`GET /api/v3/forum/post/ID`

``` swift
func postHandler(_ req: Request) throws -> EventLoopFuture<PostDetailData> 
```

Retrieve the specified `ForumPost` with full user `LikeType` data.

#### Parameters

  - postID: In the URL path.

#### Throws

404 error if the post is not available.

#### Returns

[[PostDetailData]] containing the specified post.

### `postSearchHandler(_:)`

`GET /api/v3/forum/post/search`

``` swift
func postSearchHandler(_ req: Request) throws -> EventLoopFuture<PostSearchData> 
```

Search all `ForumPost`s that match the filters given in the URL query parameters:

**URL Query Parameters**:

  - `?search=STRING` - Matches posts whose text contains the given search string.

  - `?hashtag=STRING` - Matches posts whose text contains the given \#hashtag. The leading \# is optional in the query parameter.

  - `?mentionname=STRING` - Matches posts whose text contains a @mention of the given username. The leading @ is optional in the query parameter.

  - `?mentionid=UUID` - Matches posts whose text contains a @mention of the user with the given userID. Do not prefix userID with @.

  - `?mentionself=true` - Matches posts whose text contains a @mention of the current user.

  - `?ownreacts=true` - Matches posts the current user has reacted to.

  - `?byself=true` - Matches posts the current user authored.

  - `?bookmarked=true` - Matches posts the user has bookmarked.

Additionally, you can constrain results to either posts in a specific category, or a specific forum. If both are specified, forum is ignored.

  - `?forum=UUID` - Confines the search to posts in the given forum thread.

  - `?category=UUID` - Confines the search to posts in the given forum category.

While `mentionname` does not test whether the @mention matches any user's username, `mentionid` does. Also `mentionname`, `mentionid`
and `mentionself` are mutually exclusive parameters.

  - `?start=INT` - The index into the sorted list of forums to start returning results. 0 for first item, which is the default.

  - `?limit=INT` - The max \# of entries to return. Defaults to 50

#### Returns

[[PostSearchData]] containing the search results..

### `bookmarkAddHandler(_:)`

`POST /api/v3/forum/post/ID/bookmark`

``` swift
func bookmarkAddHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Add a bookmark of the specified `ForumPost`.

#### Parameters

  - postID: In the URL path.

#### Throws

400 error if the post is already bookmarked.

#### Returns

201 Created on success.

### `bookmarkRemoveHandler(_:)`

`POST /api/v3/forum/post/ID/bookmark/remove`
`DELETE /api/v3/forum/post/ID/bookmark`

``` swift
func bookmarkRemoveHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Remove a bookmark of the specified `ForumPost`.

#### Parameters

  - postID: In the URL path.

#### Throws

400 error if the user has not bookmarked any posts.

#### Returns

204 NoContent on success.

### `favoriteAddHandler(_:)`

`POST /api/v3/forum/ID/favorite`

``` swift
func favoriteAddHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Add the specified `Forum` to the user's tagged forums list.

#### Parameters

  - forumID: In the URL path.

#### Returns

201 Created on success.

### `favoriteRemoveHandler(_:)`

`POST /api/v3/forum/ID/favorite/remove`
`DELETE /api/v3/forum/ID/favorite`

``` swift
func favoriteRemoveHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Remove the specified `Forum` from the user's tagged forums list.

#### Parameters

  - forumID: In the URL path.

#### Throws

400 error if the forum was not favorited.

#### Returns

204 No Content on success.

### `favoritesHandler(_:)`

`GET /api/v3/forum/favorites`

``` swift
func favoritesHandler(_ req: Request) throws -> EventLoopFuture<ForumSearchData> 
```

Retrieve the `Forum`s in the user's taggedForum barrel, sorted by title.

**URL Query Parameters**:

  - `?sort=STRING` - Sort forums by `create`, `update`, or `title`. Create and update return newest forums first.

  - `?start=INT` - The index into the sorted list of forums to start returning results. 0 for first item, which is the default.

  - `?limit=INT` - The max \# of entries to return. Defaults to 50

#### Returns

An array of  [[ForumListData]] containing the user's favorited forums.

### `forumCreateHandler(_:)`

`POST /api/v3/forum/categories/ID/create`

``` swift
func forumCreateHandler(_ req: Request) throws -> EventLoopFuture<ForumData> 
```

Creates a new `Forum` in the specified `Category`, and the first `ForumPost` within
the newly created forum. Creating a forum in a category requires a `userAccessLevel` \>= the category's `accessLevelToCreate`.

> 

#### Parameters

  - categoryID: in URL path
  - requestBody: [[ForumCreateData]] payload in the HTTP body.

#### Throws

403 error if the user is not authorized to create a forum.

#### Returns

[[ForumData]] containing the new forum's contents.

### `forumRenameHandler(_:)`

`POST /api/v3/forum/ID/rename/:new_name`

``` swift
func forumRenameHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Rename the specified `Forum` to the specified title string.

  - Parameter new\_name: in URL path; URL-path encoded.

#### Parameters

  - forumID: in URL path

#### Throws

403 error if the user does not have credentials to modify the forum. 404 error if the forum ID is not valid.

#### Returns

201 Created on success.

### `forumReportHandler(_:)`

`POST /api/v3/forum/ID/report`

``` swift
func forumReportHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Creates a `Report` regarding the specified `Forum`. The 'correct' use of this method is to report issues with the forum title. However,
no amount of guidance is going to get users to not use this method to report on individual posts in the thread, even though there's a
separate reporting API for reporting posts.

> 

#### Parameters

  - forumID: in URL path
  - requestBody: [[ReportData]] payload in the HTTP body.

#### Returns

201 Created on success.

### `forumDeleteHandler(_:)`

`POST /api/v3/forum/ID/delete`
`DELETE /api/v3/forum/ID`

``` swift
func forumDeleteHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Delete the specified `Forum`. This soft-deletes the forum itself and all the forum's posts. The posts have to be deleted so they
won't be returned by search methods.

To delete, the user must have an access level allowing them to delete the forum. Currently this means moderators and above.

#### Parameters

  - forumID: in URL path

#### Throws

403 error if the user is not permitted to delete.

#### Returns

204 No Content on success.

### `ownerHandler(_:)`

`GET /api/v3/forum/owner`

``` swift
func ownerHandler(_ req: Request) throws-> EventLoopFuture<ForumSearchData> 
```

Retrieve a list of all `Forum`s created by the user, sorted by title.

**URL Query Parameters**:

  - `?start=INT` - The index into the array of forums to start returning results. 0 for first forum.

  - `?limit=INT` - The max \# of entries to return. Defaults to 50. Clamped to a max value set in Settings.

#### Returns

An array of [[ForumListData]] containing all forums created by the user.

### `postCreateHandler(_:)`

`POST /api/v3/forum/ID/create`

``` swift
func postCreateHandler(_ req: Request) throws -> EventLoopFuture<Response> 
```

Create a new `ForumPost` in the specified `Forum`.

#### Parameters

  - forumID: in URL path
  - requestBody: [[PostContentData]]

#### Throws

403 error if the forum is locked or user is blocked.

#### Returns

[[PostData]] containing the post's contents and metadata.

### `postDeleteHandler(_:)`

`POST /api/v3/forum/post/ID/delete`
`DELETE /api/v3/forum/post/ID`

``` swift
func postDeleteHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Delete the specified `ForumPost`.

To delete, the user must have an access level allowing them to delete the post, and the forum itself must not be locked or in quarantine.

#### Parameters

  - postID: in URL path

#### Throws

403 error if the user is not permitted to delete.

#### Returns

204 No Content on success.

### `postReportHandler(_:)`

`POST /api/v3/forum/post/ID/report`

``` swift
func postReportHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Create a `Report` regarding the specified `ForumPost`.

> 

#### Parameters

  - requestBody: [[ReportData`]]

#### Throws

409 error if user has already reported the post.

#### Returns

201 Created on success.

### `postLaughHandler(_:)`

`POST /api/v3/forum/post/ID/laugh`

``` swift
func postLaughHandler(_ req: Request) throws -> EventLoopFuture<PostData> 
```

Add a "laugh" reaction to the specified `ForumPost`. If there is an existing `LikeType`
reaction by the user, it is replaced.

#### Parameters

  - postID: in URL path

#### Throws

403 error if user is the post's creator.

#### Returns

[[PostData]] containing the updated like info.

### `postLikeHandler(_:)`

`POST /api/v3/forum/post/ID/like`

``` swift
func postLikeHandler(_ req: Request) throws -> EventLoopFuture<PostData> 
```

Add a "like" reaction to the specified `ForumPost`. If there is an existing `LikeType`
reaction by the user, it is replaced.

#### Parameters

  - postID: in URL path

#### Throws

403 error if user is the post's creator.

#### Returns

[[PostData]] containing the updated like info.

### `postLoveHandler(_:)`

`POST /api/v3/forum/post/ID/love`

``` swift
func postLoveHandler(_ req: Request) throws -> EventLoopFuture<PostData> 
```

Add a "love" reaction to the specified `ForumPost`. If there is an existing `LikeType`
reaction by the user, it is replaced.

#### Parameters

  - postID: in URL path

#### Throws

403 error if user is the post's creator.

#### Returns

[[PostData]] containing the updated like info.

### `postReactHandler(_:likeType:)`

``` swift
func postReactHandler(_ req: Request, likeType: LikeType) throws -> EventLoopFuture<PostData> 
```

### `postUnreactHandler(_:)`

`POST /api/v3/forum/post/ID/unreact`
`DELETE /api/v3/forum/post/ID/like`
`DELETE /api/v3/forum/post/ID/laugh`
`DELETE /api/v3/forum/post/ID/love`

``` swift
func postUnreactHandler(_ req: Request) throws -> EventLoopFuture<PostData> 
```

Remove a `LikeType` reaction from the specified `ForumPost`.

#### Parameters

  - postID: in URL path

#### Throws

400 error if there was no existing reaction. 403 error if user is the post's creator.

#### Returns

[[PostData]] containing the updated like info.

### `postUpateHandler(_:)`

`POST /api/v3/forum/post/ID/update`

``` swift
func postUpateHandler(_ req: Request) throws -> EventLoopFuture<Response> 
```

Update the specified `ForumPost`.

#### Parameters

  - postID: in URL path
  - requestBody: [[PostContentData]]

#### Throws

403 error if user is not post owner or has read-only access.

#### Returns

[[PostData]] containing the post's contents and metadata.

### `guardUserCanPostInForum(_:in:editingPost:)`

Ensures the given user has appropriate access to create or edit posts in the given forum. If editing a post, you must pass the post in the `editingPost` parameter.

``` swift
func guardUserCanPostInForum(_ user: User, in forum: Forum, editingPost: ForumPost? = nil) throws 
```

### `guardUserCanPostInForum(_:in:editingPost:)`

Ensures the given user has appropriate access to create or edit posts in the given forum. If editing a post, you must pass the post in the `editingPost` parameter.

``` swift
func guardUserCanPostInForum(_ user: UserCacheData, in forum: Forum, editingPost: ForumPost? = nil) throws 
```

### `forumListGetLastPosts(_:on:user:)`

Returns a dictionary mapping ForumIDs to ForumPosts, where each ForumPost is the last post made in its Forum by a user who isn't blocked or muted.
The code in the guard works by running a query for each Forum in the array; for 50 forums it takes ~82ms to resolve. The code in the bottom half of the fn
uses SQLKit to make a more complicated query, returning answers for all forums in one result set. Takes ~9ms.

``` swift
func forumListGetLastPosts(_ forums: [Forum], on req: Request, user: UserCacheData) throws -> EventLoopFuture<[UUID : ForumPost]> 
```

### `buildForumListData(_:on:user:favoritesBarrel:forceIsFavorite:)`

Builds an array of `ForumListData` from the given `Forums`. `ForumListData` does not return post content, but does return post counts.

``` swift
func buildForumListData(_ forums: [Forum], on req: Request, user: UserCacheData,
			favoritesBarrel: Barrel? = nil, forceIsFavorite: Bool? = nil) throws -> EventLoopFuture<[ForumListData]> 
```

### `buildForumData(_:on:startPostID:)`

Builds a `ForumData` with the contents of the given `Forum`. Uses the requests' "limit" and "start" query parameters
to return only a subset of the forums' posts (for forums where postCount \> limit).

``` swift
func buildForumData(_ forum: Forum, on req: Request, startPostID: Int? = nil) throws -> EventLoopFuture<ForumData> 
```

### `buildPostData(_:userID:on:mutewords:assumeBookmarked:assumeLikeType:matchHashtag:)`

``` swift
func buildPostData(_ posts: [ForumPost], userID: UUID, on req: Request, mutewords: [String]? = nil, 
			assumeBookmarked: Bool? = nil, assumeLikeType: LikeType? = nil, matchHashtag: String? = nil) throws -> EventLoopFuture<[PostData]> 
```

### `processForumMentions(forum:post:editedText:isCreate:on:)`

``` swift
@discardableResult func processForumMentions(forum: Forum, post: ForumPost, editedText: String?, 
			isCreate: Bool = false, on req: Request) -> EventLoopFuture<Void> 
```

### `processThreadDeleteMentions(posts:on:)`

``` swift
@discardableResult func processThreadDeleteMentions(posts: [ForumPost], on req: Request) -> EventLoopFuture<Void> 
```
