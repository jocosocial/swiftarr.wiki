# Extensions on Model

## Methods

### `findFromParameter(_:on:)`

Returns an `EventLoopFuture<Model>` that will match the ID given in a named request parameter.
For a route that has a  parameter named `userIDParam.paramString`,  `User.findFromParameter(userIDParam, req)`
will get the value of the parameter and use that to fetch the user with that ID from the User table.
Returns a failed future with an Abort error if:​ the parameter doesn't exist, the parameter's value can't be made into an IDValue
for the Model type, or no Model type with that ID was found in the database.

``` swift
static func findFromParameter(_ param: PathComponent, on req: Request) -> EventLoopFuture<Self> 
```

#### Parameters

  - param: A PathComponent describing a path component of type .parameter
  - req: The incoming request `Container`, which provides the `EventLoop` on which the query must be run.

#### Returns

`[UUID]` containing all the user's associated IDs.

### `findFromParameter(_:on:)`

Returns an `EventLoopFuture<Model>` that will match the ID given in a named request parameter.
For a route that has a ":​userid" parameter,  `User.findFromParameter("userid", req)` will return that user from the User table.
Returns a failed future with an Abort error if:​ the parameter doesn't exist, the parameter's value can't be made into an IDValue
for the Model type, or no Model type with that ID was found in the database.

``` swift
static func findFromParameter(_ param: String, on req: Request) -> EventLoopFuture<Self> 
```

#### Parameters

  - param: The name of a request parameter e.g. "user\_id"
  - req: The incoming request `Container`, which provides the `EventLoop` on which the query must be run.

#### Returns

`[UUID]` containing all the user's associated IDs.
