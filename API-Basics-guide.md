# API Basics Guide

The API is a bunch of HTTP endpoints, all of which start with the `/api/v3` prefix. There are a couple of optional Websocket endpoints for specific purposes. All requests and response bodies are JSON, as are all the Websocket messages. Some endpoints return files or images; those endpoints will have the proper HTTP Media type and will be a simple byte stream.

Most endpoints are REST-like, in that they act like there's a resource there and you use `GET .../resource` to get the resource, `POST .../resource/update` to modify it, and `DELETE .../resource` to delete it. Endpoints that fetch a list of things tend to have a fair number of URL query parameters that filter the list of things are returned. This is to facilitate filter combinations. For example:

`GET /api/v3/twitarr`

returns an array of tweets. With no query params, it returns the 50 most recent tweets from any poster. You may add query parameters to filter the results, like this:

`GET /api/v3/twitarr?hashtag=wangwang&byUsername=thepope&start=50&limit=10`

This request will select only tweets made by user `thepope` that include the hashtag `#wangwang`, put them in an array where item 0 in the array is the most recently posted matching tweet, and then return items 50 through 59 in that array.

If you also add `&before=<tweet_ID>` in the request query, you will get a (mostly) stable result set. Set the before value to the largest tweetID you're aware of (their IDs are numbered sequentially), then make multiple requests with different start and limit values, (but the same value for `before`) and you'll get results that don't drift as new matching tweets are posted.

## Errors

All endpoints return valid HTTPStatus values. Endpoints that create a thing will generally return `201 Created` on success. Deletes usually return `204 No Content`. Most other endpoints return `200 OK` on success. When returning errors, calls will return the appropriate 400/500 level error; except we never return `404 Not Found` when the endpoint itself was valid. That is, if `POST /api/v3/tweet/1003/edit` is a valid endpoint (in Vapor terms, one that resolves to a route handler) but tweet #1003 does not exist, we'll return another 400 level error (usually `401 Bad Request`). This way, a `404 Not Found` error can be assured to mean, "There's no handler registered to respond to that URL path" and never "A handler was found and it ran but the database lookup returned 0 records".

A 400-500 error response may not have any content, but if it does, the content will be a JSON-encoded [ErrorResponse](ErrorResponse). The `reason` field of this response will contain a user-facing description of the error(s) that occurred, and in some cases the fieldErrors field will contain individual errors linked to fields in the JSON request payload. The `reason` field will always contain all errors in one big string, so you only need to parse fieldErrors if you want to attach errors to specific UI elements.

In practice I think it may be only `404 Not Found` errors that have no content; once a response handler runs it should always either produce success or an ErrorResponse failure.

## IDs 

IDs, IDs everywhere. Most objects in Swiftarr are referenced by their ID. IDs are always either a UUID or an Integer. When they're an Integer the'll be monotonically increasing. However, even though Forum Posts use Integer IDs, there's a single number pool for **all** posts in **any** forum. This means that the second post in a forum will have an ID that's greater than the first post, but it may not be the next higher number. You can sort Forum Posts by their ID, and it should be the same as sorting by original post date.

Users are generally referred to by their ID, which is a UUID. A user may change their username, so don't rely on that.

When a route requires an ID as part of the route path, the docs will indicate this as `/api/v3/twitter/:twarrt_id` where `:twarrt_id` is the ID of a twarrt, e.g. `1003`.

## Controllers

A Controller is a group of HTTP endpoints that are related in function. For instance, here's the [Summary](TwitarrControllerSummary) page for the Twitarr Controller. The links from the Summary page go to generated doc pages for each endpoint; unfortunately the auto-generated docs think they're describing the handler *function* instead of the URL endpoint where the function is registered.

## Controller Structs (DTOs)

The docs for each endpoint should provide links to any structured data types they use for either their request or response. You can also browse the structs [here](ControllerStructs). However, the documentation for the structs is really their Swift documentation. For those more used to how Javascript or Python deal with JSON, Swift is one of the languages that let you build structured data types and then serialize the whole structure into JSON. Generally, a Swift struct will become a JSON dictionary where each JSON key matches the field name in the struct.

Many fields in controller structs have types that directly map to JSON elementary value types: String, Bool, Int, Array, Dictionary. For some field types it's pretty clear how the field would get serialized to JSON: UUID-valued fields, for example, get converted into UUID strings and dropped into the JSON that way.

Swift has this whole thing with Optionals, unless you're a Swift coder you don't really care. But, an Optional value could be nil, whereas a non-Optional cannot be nil. Unlike C-style nil **pointers**, any type could be an optional--Swift has optional Booleans (NOT pointers to Booleans) that could be true, false, or nil. Optional values will not be emitted in the JSON if their value is nil. For example, in the UserHeader struct:

```var displayName: String?```

The `?` indicates displayName is an optional. If a user's displayName is nil, the JSON returned in a Response will not contain a key for `displayName`.

This also means that for any JSON you're sending in a Request, you must provide values for any field that isn't marked optional. On the one hand this makes easy to see what fields are required, on the other it tends to make JSON decoding fragile, as a non-optional field the server doesn't even use *must* still be there or else the JSON decoding fails.

Finally you may be aware that Swift has a whole bunch of ways to modify how structs get mapped into JSON and back. Swiftarr's Controller Structs don't use any of these mechanisms in order to keep things clear. I don't want client developers having to check CodingKeys to see what the actual JSON key is for a field name.