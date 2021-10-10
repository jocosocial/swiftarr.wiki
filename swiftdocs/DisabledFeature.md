# DisabledFeature

A feature that has been turned off by the server. If the `appName` is `all`, the indicated `featureName` is disabled at the API level for
this feature and all relevant endpoints will return errors. For any other value of appName, the API still works, but the indicated client apps should
not allow the feature to be accessed. The goal is to be able to disable code that is impacting server stability or performance without shutting down
the server entirely or disallowing specific clients entirely.

``` swift
public struct DisabledFeature: Content 
```

Used in `UserNotificationData`.

## Inheritance

`Content`

## Properties

### `appName`

AppName and featureName act as a grid, allowing a specific feature to be disabled only in a specific app. If the appName is `all`, the server
code for the feature may be causing the issue, requiring the feature be disabled for all clients.

``` swift
var appName: SwiftarrClientApp
```

### `featureName`

The feature to disable. Features roughly match API controller groups.

``` swift
var featureName: SwiftarrFeature
```
