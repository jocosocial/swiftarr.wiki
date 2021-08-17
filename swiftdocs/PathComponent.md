# Extensions on PathComponent

## Properties

### `paramString`

This lets us use PathComponents when registering route parameters, and then get the string that req.parameters.get() wants
from inside the route handler. Vapor uses ":​parameter" when registering the route parameter, but uses "parameter" when
retrieving it.

``` swift
var paramString: String 
```
