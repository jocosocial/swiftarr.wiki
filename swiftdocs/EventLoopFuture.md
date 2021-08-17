# Extensions on EventLoopFuture

## Methods

### `addModelID(or:)`

Converts an `EventLoopFuture<Model>` into a `EventLoopFuture<((Model, id)>`, where id is the Model's id value.
The tuple values may then be retrieved with something similar to `.map { (model, modelID) in ...`
This method is designed to be chained, often after a query, like so:​ `Model.query(...).first().addModelID().map ...`

``` swift
public func addModelID(or error: @autoclosure @escaping () -> Error = FluentError.idRequired) 
    		-> EventLoopFuture<(Value, Value.IDValue)> 
```

### `throwingFlatMap(file:line:_:)`

SwiftNIO has a map() variant that can throw exceptions (oddly named flatMapThrowing()), but does not have a flatMap() that can throw.
There's a whole discussion about it here:​ https:​//forums.swift.org/t/rename-flatmapthrowing-introduce-a-real-throwing-flatmap/40905

``` swift
@inlinable public func throwingFlatMap<NewValue>(file: StaticString = #file, line: UInt = #line,
    		 _ callback: @escaping (Value) throws -> EventLoopFuture<NewValue>) -> EventLoopFuture<NewValue> 
```

I personally feel the arguments against a throwing FlatMap are misguided, as exceptions that unwind the stack are a different error mechanism from
failed futures meant to forward errors to async callbacks. Specifically, since an exception can't be caught by a future async callback, it has to be
caught and handled, caught and converted to a error future, or allowed to unwind (In Vapor, this probably means it'll abort()).

Now, a better argument for not having a throwing flatMap() in NIO may be that the calling code can't control how the exception gets turned into a failed future.
makeFailedFuture(error) happens to be all we need at the moment, but that may change.

Anyway, this fn uses callback wrapping to wrap its callback inside a callback that catches errors, making it a real throwing flatMap().
