# ErrorResponse

All errors returned in HTTP responses use this structure.

``` swift
public struct ErrorResponse: Codable, Error 
```

Some server errors (such as 404s) may not have any payload in the response body, but for any HTTP error response that has a payload, the
payload will have this strcture.

`error` is always true, `reason` concatenates all errors into a single string, and `fieldErrors` breaks errors up by field name
of the request's body content, if available. Only content validation errors actaully use `fieldErrors`.
Field-specific validation errors are keyed by the path to the field that caused the error. Validation errors that aren't specific to an input field
(e.g. an error indicating that one of two fields may be empty, but not both) are all concatenated and placed into a `general` key in `fieldErrors`.
This means that all field errors are both in `error` (concatenated into a single string), and also in `fieldErrors` (split into fields).

> 

## Inheritance

`Codable`, `Error`

## Properties

### `error`

Always `true` to indicate this is a non-typical JSON response.

``` swift
var error: Bool
```

### `status`

The HTTP status code.

``` swift
var status: UInt
```

### `reason`

The reason for the error. Displayable to the user.

``` swift
var reason: String
```

### `fieldErrors`

Optional dictionary of field errors; mostly used for input JSON validation failures. A request with JSON content that fails validation may have field-level errors here,
keyed by the keypath to the fields that failed validation.

``` swift
var fieldErrors: [String : String]?
```
